# isowords SQLite3 使用分析

> 分析对象：`/Users/issuser/Documents/Repo11/isowords`
>
> 重点范围：客户端本地 SQLite 封装 `Sources/Sqlite`、本地游戏库 `Sources/LocalDatabaseClient`、词典库 `Sources/DictionarySqliteClient`。
>
> 服务端 `Sources/DatabaseClient` + `Sources/DatabaseLive` 使用的是 PostgresKit，不属于本文的 SQLite3 范围。

## 1. 结论摘要

isowords 对 SQLite3 的使用可以概括为：

> **一个很薄的 SQLite3 C API 封装 + 两个不同用途的使用方**：本地游戏记录库（读写）和词典库（只读查询）。

优点：

- 封装非常小，直接基于 `sqlite3_*` C API，没有 FMDB / CoreData 依赖；
- `run(_:_:)` 统一处理 prepare / bind / step / finalize，调用方只写 SQL 和参数；
- `SQLITE_TRANSIENT` 使用正确，绑定字符串 / blob 时不会出现指针生命周期问题；
- 词典库用只读 bundle 中的 `.db`，查询使用唯一索引做范围查找。

主要问题：

- 本地游戏库只有一个 `Sqlite` 实例，通过 `UncheckedSendable(Box<Sqlite?>)` 共享，**没有串行化，也没有读连接 / 写连接分离**；
- `saveGame` 写 `games` 后再循环写 `moves`，**没有事务**，中途失败会留下半局数据；
- 没有开启 WAL、`busy_timeout`、`foreign_keys`；
- `Datatype.integer` 是 `Int32`，而 SQLite `rowid` 是 `Int64`；`lastInsertRowid` 转 `Int32` 有溢出风险；
- blob 读取用 `.load(as: [UInt8].self)`，**没有使用 `sqlite3_column_bytes`**，实现不安全；
- 错误只取 `sqlite3_errstr(code)`，没取 `sqlite3_errmsg(db)`，丢失具体约束失败等信息；
- 词典 `Sqlite` 是 lazy `var`，同样没有同步；构造失败用 `try?` 吞掉，查询失败回落为 `.prefix`。

## 2. 模块划分

| 模块 | 文件 | 角色 |
|---|---|---|
| `Sqlite` | `Sources/Sqlite/Sqlite.swift` | 通用 SQLite3 C API 薄封装 |
| `LocalDatabaseClient` | `Sources/LocalDatabaseClient/Live.swift`、`Interface.swift` | App 本地游戏记录：建表、保存对局、统计、词表 |
| `DictionarySqliteClient` | `Sources/DictionarySqliteClient/LiveKey.swift` | 词典查询：判断单词 / 前缀 |
| `DatabaseClient` / `DatabaseLive` | `Sources/DatabaseClient`、`Sources/DatabaseLive` | 服务端 Postgres，非 SQLite |

平台差异在 `Sqlite.swift` 顶部处理：

```swift
#if os(Linux)
  import Csqlite3
#else
  import SQLite3
#endif
```

Linux 用系统包 `Csqlite3`，Apple 平台用 `SQLite3.framework`。

## 3. `Sqlite` 封装分析

### 3.1 打开连接

```swift
public init(path: String) throws {
  try self.validate(
    sqlite3_open_v2(
      path,
      &self.handle,
      SQLITE_OPEN_CREATE | SQLITE_OPEN_READWRITE,
      nil
    )
  )
}
```

- 使用 `sqlite3_open_v2`，支持创建与读写；
- `deinit` 用 `sqlite3_close_v2` 关闭；
- 没有显式设置 threading mode，也没有 SQLITE_OPEN_FULLMUTEX；
- 同一个 `Sqlite` 实例可能被多个异步 effect 并发使用。

### 3.2 `execute(_:)`

```swift
public func execute(_ sql: String) throws {
  try self.validate(sqlite3_exec(self.handle, sql, nil, nil, nil))
}
```

用于执行多语句 SQL，当前主要用于建表：

```swift
CREATE TABLE IF NOT EXISTS "games" (...);
CREATE TABLE IF NOT EXISTS "moves" (...);
```

### 3.3 `run(_:_:)`

```swift
@discardableResult
public func run(_ sql: String, _ bindings: Datatype...) throws -> [[Datatype]]
```

统一流程：

1. `sqlite3_prepare_v2`
2. `sqlite3_bind_*`
3. 循环 `sqlite3_step`
4. 按 `sqlite3_column_type` 读取每一列
5. `defer { sqlite3_finalize(stmt) }` 保证 statement 释放

支持五种类型：

```swift
public enum Datatype: Equatable {
  case blob([UInt8])
  case integer(Int32)
  case null
  case real(Double)
  case text(String)
}
```

其中：

```swift
let SQLITE_TRANSIENT = unsafeBitCast(-1, to: sqlite3_destructor_type.self)
```

这是 SQLite C API 的标准写法，表示让 SQLite 复制传入的 text / blob 数据，避免 Swift 临时 buffer 失效。这一点是正确的。

### 3.4 错误模型

当前错误：

```swift
public struct Error: Swift.Error, Equatable {
  public var code: Int32?
  public var description: String
}

init(code: Int32, db: OpaquePointer?) {
  self.code = code
  self.description = String(cString: sqlite3_errstr(code))
}
```

`sqlite3_errstr` 返回的是错误码的通用描述，例如 `constraint failed`，但不会告诉你是哪个 UNIQUE / NOT NULL / FOREIGN KEY 约束失败。排查问题时应同时取：

```swift
String(cString: sqlite3_errmsg(db))
```

## 4. LocalDatabaseClient：本地游戏库

### 4.1 依赖注入与初始化

`LocalDatabaseClient.live(path:)`：

```swift
let _db = UncheckedSendable(Box<Sqlite?>(wrappedValue: nil))

@Sendable func db() throws -> Sqlite {
  if _db.value.wrappedValue == nil {
    try! FileManager.default.createDirectory(...)
    _db.value.wrappedValue = try Sqlite(path: path.absoluteString)
  }
  return _db.value.wrappedValue!
}
```

App 在 `App/iOS/App.swift` 中注入真实路径：

```swift
$0.database = .live(
  path: FileManager.default
    .urls(for: .documentDirectory, in: .userDomainMask)
    .first!
    .appendingPathComponent("co.pointfree.Isowords")
    .appendingPathComponent("Isowords.sqlite3")
)
```

启动时会触发迁移：

```swift
async let migrate: Void = self.migrate()
...
_ = try await migrate
```

`autoMigratingLive` 也提供了 fire-and-forget 版本：

```swift
Task { try await client.migrate() }
```

### 4.2 表结构

```sql
CREATE TABLE IF NOT EXISTS "games" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL UNIQUE,
  "completedGame" TEXT NOT NULL,
  "gameContext" TEXT NOT NULL,
  "gameMode" TEXT NOT NULL,
  "secondsPlayed" INTEGER NOT NULL,
  "startedAt" TIMESTAMP NOT NULL
);

CREATE TABLE IF NOT EXISTS "moves" (
  "id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL UNIQUE,
  "gameId" INTEGER NOT NULL,
  "playedAt" TIMESTAMP NOT NULL,
  "playedWord" TEXT,
  "removedCube" TEXT,
  "score" INTEGER NOT NULL,
  "type" TEXT NOT NULL,
  FOREIGN KEY ("gameId") REFERENCES "games" ("id")
);
```

特点：

- `games` 存整局 JSON（`completedGame TEXT`）+ 元数据；
- `moves` 存每个动作，`gameId` 关联到 `games`；
- `playedWord` 用于统计词表和最长单词；
- 声明了外键，但**没有 `PRAGMA foreign_keys = ON`**，所以 SQLite 默认不会强制外键；
- 没有为 `moves(gameId)`、`moves(type)`、`moves(playedWord)` 建索引，统计查询会全表扫描。

### 4.3 保存对局

`saveGame(_:)`：

1. 插入 `games`
2. 读 `lastInsertRowid`
3. 遍历 `game.localMoves`，逐条插入 `moves`

问题：

- **没有事务**：第一步成功、后续某一步失败时会留下只有 game 没有 moves 的半局数据；
- `lastInsertRowid` 是 `Int64`，但绑定时转成 `Int32`：

```swift
.integer(Int32(id))
```

极端情况下 ID 超过 `Int32.max` 会溢出。

### 4.4 查询

主要查询：

- `fetchGames(for:)`：通过 `moves.playedWord` 反查 game；
- `fetchStats()`：多次查询聚合统计（AVG / COUNT / MAX / SUM / DISTINCT）；
- `fetchVocab()`：按 `playedWord` 分组统计；
- `playedGamesCount(gameContext:)`：按场景计数。

这些查询都是同步 `run`，但接口对外是 `async throws`：

```swift
public var fetchStats: @Sendable () async throws -> Stats
```

也就是说：闭包是 async，但底层 SQLite 调用是同步阻塞的，而且没有切换到后台执行器。

## 5. DictionarySqliteClient：词典库

### 5.1 使用方式

```swift
var _db: Sqlite!
var db: Sqlite {
  if _db == nil {
    let path = path ?? Bundle.module.path(forResource: "Words.en", ofType: "db", inDirectory: "Dictionaries")!
    _db = try? Sqlite(path: path)
  }
  return _db
}
```

词典库来自 bundle，只读使用。`lookup(string:)`：

```sql
SELECT "word" = ?
FROM "words"
WHERE "word" >= ? AND "word" < ?
LIMIT 1
```

参数：

```swift
.text(string),
.text(string),
.text(string + "ZZ")
```

`Bootstrap/sqlite-words-import.sql` 中表为：

```sql
CREATE TABLE words (word varchar(256) NOT NULL UNIQUE);
```

UNIQUE 约束会创建索引，因此范围查询可以用索引。`string + "ZZ"` 是一个简单的上界技巧。

### 5.2 问题

- lazy `var _db` 没有同步，多线程首次访问存在竞态；
- `try? Sqlite(path:)` 吞掉打开失败，查询时 `nil` 会返回 `.prefix`，可能掩盖资源缺失；
- `lookup` 没有使用语言参数 `language`，当前只支持英文包；
- `contains` / `lookup` 中错误都被 `try?` 转成 fallback，不利于发现数据库损坏。

## 6. 并发与一致性分析

### 6.1 当前模型

```text
LocalDatabaseClient
  └─ UncheckedSendable(Box<Sqlite?>)
       └─ 单个 Sqlite（单个 sqlite3 handle）
            ├─ fetchStats / fetchVocab / fetchGamesForWord（读）
            └─ saveGame / migrate（写）
```

没有：

- 串行写队列；
- 读 / 写连接分离；
- WAL；
- `busy_timeout`；
- 显式事务；
- actor 隔离。

TCA 的 effect 是 `@Sendable` 的，不同 effect 可能并发执行；`Sqlite` 本身不是 `Sendable`，通过 `UncheckedSendable` 绕过了编译器检查。因此当前实现依赖一个隐含假设：**这些数据库调用不会真正并发发生**。一旦并发调用，可能出现：

- 同一个 connection 上并发 prepare / step / finalize；
- `db()` 的 lazy init 竞态；
- `saveGame` 与其他写交错；
- 读操作看到写到一半的数据。

### 6.2 为什么目前可能没出问题

- 调用量小，主要是用户操作触发；
- `saveGame` 多为单局结束写一次；
- 统计 / 词表查询频率低；
- SQLite 编译配置通常是 serialized 模式，对单 connection 有一定保护；
- TCA effect 的调度可能在实践中没有形成高频并发。

但这是**运气 + 低并发**，不是设计保证。

### 6.3 与 IMMessageStore 的对比

前面讨论的 IMMessageStore 模型：

```text
writeDB → serial writeQueue
readDB  → concurrent readQueue
WAL + busy_timeout + transaction + seq cursor
```

isowords 当前没有这些保护。若要改造，最低成本方案是：

1. `Sqlite` 内部加一个 serial queue，所有 `execute` / `run` 都走 queue；
2. `saveGame` 用 `BEGIN / COMMIT / ROLLBACK` 包住 game + moves；
3. 开启 WAL 和 `busy_timeout`；
4. 把 `UncheckedSendable` 换成真正 `Sendable` 的 queue-backed store；
5. 对外仍保持 async 接口，内部同步调用 queue，必要时用 continuation 包一层。

更完整方案：

```text
LocalDatabaseStore（actor 或 final class + queue）
  ├─ writeDB（serial）
  ├─ readDB（concurrent / WAL）
  └─ migrate / saveGame / fetchStats 等方法
```

## 7. 其他技术问题

### 7.1 blob 读取不安全

当前代码：

```swift
case SQLITE_BLOB:
  return .blob(sqlite3_column_blob(stmt, idx).load(as: [UInt8].self))
```

问题：

- `load(as:)` 是按 Swift 类型内存布局解释指针，不读取 `sqlite3_column_bytes`；
- 可能越界读取，也可能把 SQLite blob 字节当成 Swift Array header；
- 当前使用方没有存 blob，但 API 暴露了 `.blob`，将来使用会踩坑。

正确做法：

```swift
case SQLITE_BLOB:
  let count = Int(sqlite3_column_bytes(stmt, idx))
  let pointer = sqlite3_column_blob(stmt, idx)!
  let data = Data(bytes: pointer, count: count)
  return .blob([UInt8](data))
```

### 7.2 `integer` 用 Int32 偏窄

SQLite 的 INTEGER 是 64 位，`Datatype.integer(Int32)` 会截断。建议改成 `Int64`：

```swift
case integer(Int64)
```

调用方再按业务需要转换。

### 7.3 建表没有索引

高频查询：

```sql
WHERE "type" = 'playedWord'
WHERE "gameContext" = ?
WHERE "gameId" = ?
GROUP BY "playedWord"
```

建议索引：

```sql
CREATE INDEX IF NOT EXISTS idx_moves_type_word ON moves(type, playedWord);
CREATE INDEX IF NOT EXISTS idx_moves_game_id ON moves(gameId);
CREATE INDEX IF NOT EXISTS idx_games_context ON games(gameContext);
```

## 8. 面试可讲总结

> isowords 的 SQLite 使用是一个很薄的 C API 封装：`Sqlite` 统一处理 prepare / bind / step / finalize，上层分成游戏记录库和只读词典库。优点是依赖少、封装小、绑定用了 `SQLITE_TRANSIENT`；不足是本地库没有串行写队列、没有 WAL、没有事务，`saveGame` 可能出现半局数据，blob 读取也没有按 `sqlite3_column_bytes` 拷贝。如果重做，我会保留薄封装，但把连接模型改成写连接串行、读连接并发，开启 WAL / busy_timeout，把 `saveGame` 放进事务，并用真正的 Sendable store 替代 `UncheckedSendable`。

## 9. 改造优先级

1. **正确性**：给 `saveGame` 加事务；修复 blob 读取；`Integer` 改成 `Int64`；
2. **并发安全**：用 queue / actor 替代 `UncheckedSendable`，至少串行化所有 sqlite 调用；
3. **性能**：开 WAL，建 `moves(type, playedWord)` / `moves(gameId)` / `games(gameContext)` 索引；
4. **可观测性**：错误带上 `sqlite3_errmsg(db)`，词典库打开失败不要静默吞掉；
5. **一致性**：读 / 写连接分离，UI 数据从 snapshot 读取，避免直接同步查库。
