# MQTT 协议常识

## 1. MQTT 是什么

MQTT（Message Queuing Telemetry Transport）是一种**基于 TCP/IP 的轻量级发布/订阅消息传输协议**，最初为卫星链路和受限设备设计，如今是 IoT、移动端推送、即时通信的常见选择。

特点：

- **轻量**：固定头部仅 2 字节，协议开销小，适合低带宽、高延迟、不稳定网络。
- **发布/订阅**：生产者与消费者解耦，通过「主题（Topic）」而非直接地址通信。
- **可靠可控**：提供 3 级服务质量（QoS），可按消息重要性选择。
- **长连接**：客户端与 Broker 保持 TCP 长连接，靠心跳维持会话。
- **跨平台**：几乎每种语言都有客户端库，Broker 实现众多（Mosquitto、EMQX、HiveMQ 等）。

典型端口：

| 端口 | 用途 |
|------|------|
| 1883 | 明文 TCP |
| 8883 | TLS 加密 TCP |
| 8083 | WebSocket |
| 8084 | WebSocket over TLS |

## 2. 核心角色与概念

| 概念 | 说明 |
|------|------|
| Broker（服务端） | 消息中转中心，负责接收发布、匹配订阅、分发消息 |
| Client（客户端） | 发布者、订阅者，或两者兼具 |
| Topic（主题） | 消息的分类标签，UTF-8 字符串，用 `/` 分层，如 `home/livingroom/temp` |
| Message（消息） | 由 Topic + Payload（二进制负载）组成 |
| Subscription（订阅） | 客户端向 Broker 声明感兴趣的主题，可带 QoS |

**发布/订阅模型**：客户端 A 向 `sensor/temp` 发布消息，所有订阅了 `sensor/temp`（或匹配其通配符）的客户端都会收到。发布者不需要知道谁在订阅，订阅者也不需要知道消息来自谁。

### 主题通配符

- `+`：单层通配符。`sensor/+/temp` 匹配 `sensor/room1/temp`，但不匹配 `sensor/room1/floor2/temp`。
- `#`：多层通配符，只能放在主题末尾。`sensor/#` 匹配 `sensor` 及其所有子主题。
- 订阅时可使用通配符，**发布时主题必须是具体名称**。
- 主题区分大小写；不要以 `$` 开头（系统主题保留）；避免主题中出现 null 字符。

## 3. 服务质量（QoS）

QoS 描述消息投递的可靠性保证，是 MQTT 最核心的概念之一。

| QoS | 名称 | 含义 | 握手 | 适用场景 |
|-----|------|------|------|----------|
| 0 | At most once | 最多一次，尽力而为，可能丢失 | PUBLISH | 高频传感器数据、可容忍丢失 |
| 1 | At least once | 至少一次，保证送达，但可能重复 | PUBLISH → PUBACK | 一般业务消息，需去重 |
| 2 | Exactly once | 恰好一次，保证不重复不丢失 | PUBLISH ↔ PUBREC ↔ PUBREL ↔ PUBCOMP | 计费、关键状态变更 |

要点：

- QoS 是**发布消息与订阅之间的协商**：实际生效 QoS = min(发布 QoS, 订阅 QoS)。
- QoS 1 的重复需要业务层按 `Packet Identifier` 或消息 ID 去重。
- QoS 2 开销最大（4 次交互），非必要时不要滥用。
- MQTT 5.0 新增 `Reason Code` 和 `Properties`，让失败原因更明确。

## 4. 重要机制

### 4.1 Keep Alive 与心跳

- 连接时客户端声明 Keep Alive 秒数，在此期间无报文发送时须发送 `PINGREQ`，Broker 回 `PINGRESP`。
- 若 Broker 在 1.5 倍 Keep Alive 时间内未收到任何报文，可判定连接断开并断开会话。
- 心跳既保活，也让双方及时发现「半开连接」。

### 4.2 会话（Session）与 Clean Session

- **Clean Session = true**：断开即丢弃会话，不保留订阅和未确认消息；重连后是全新会话。
- **Clean Session = false**：Broker 持久化该 Client ID 的订阅与 QoS 1/2 未确认消息，重连后恢复。
- MQTT 5.0 用 `Clean Start` + `Session Expiry Interval` 替代，控制更精细。
- **Client ID 必须唯一**：相同 ID 的新连接通常会踢掉旧连接。

### 4.3 保留消息（Retained Message）

- 发布时设置 `Retain = true`，Broker 会保存该主题最后一条保留消息。
- 新订阅者订阅该主题时，会立即收到这条保留消息，常用于「最新状态」。
- 向该主题发布**空负载**的保留消息可清除它。

### 4.4 遗嘱消息（Last Will and Testament, LWT）

- 客户端连接时登记遗嘱主题与负载。
- 若客户端**异常断开**（未发 DISCONNECT，且 Keep Alive 超时），Broker 自动发布遗嘱消息。
- 常用于「设备离线通知」：正常断开时主动发布「offline」，异常掉线时 Broker 代发遗嘱。

## 5. 报文类型

MQTT 报文由固定头（类型 + 标志 + 剩余长度）、可变头、负载组成。常见控制报文：

| 类型 | 方向 | 说明 |
|------|------|------|
| CONNECT | C → B | 建立连接，携带 Client ID、Keep Alive、凭证、遗嘱等 |
| CONNACK | B → C | 连接确认，返回连接结果码 |
| PUBLISH | 双向 | 发布消息 |
| PUBACK | 双向 | QoS 1 确认 |
| PUBREC / PUBREL / PUBCOMP | 双向 | QoS 2 三阶段确认 |
| SUBSCRIBE | C → B | 订阅主题列表与期望 QoS |
| SUBACK | B → C | 订阅确认，返回每主题授予的 QoS（或失败码） |
| UNSUBSCRIBE / UNSUBACK | C → B / B → C | 取消订阅及确认 |
| PINGREQ / PINGRESP | C → B / B → C | 心跳 |
| DISCONNECT | C → B | 正常断开 |
| AUTH | 双向 | MQTT 5.0 增强认证（如 SCRAM） |

## 6. MQTT 5.0 主要改进

- **Reason Code / Properties**：所有确认报文中携带原因码与属性，失败可诊断。
- **Session Expiry Interval**：会话过期时间独立于连接，控制更灵活。
- **消息过期时间（Message Expiry Interval）**：消息可设置 TTL。
- **主题别名（Topic Alias）**：用短整数代替长主题，降低带宽。
- **用户属性（User Property）**：自定义键值对，透传业务元数据。
- **共享订阅（Shared Subscription）**：`$share/group/topic` 实现消费者负载均衡。
- **请求/响应（Request/Response）**：内置响应主题与关联数据，方便 RPC 模式。
- **流量控制**：客户端与服务端可协商最大并发未确认消息数。

## 7. 安全要点

- **传输加密**：生产环境使用 TLS（8883 / WSS），避免明文 1883。
- **身份认证**：用户名/密码、客户端证书（mTLS）、MQTT 5.0 增强认证。
- **授权（ACL）**：按 Client ID / 用户名限制可读、可写的主题，最小权限原则。
- **负载安全**：MQTT 只负责传输，业务数据敏感时应在应用层加密。
- **防止 Topic 越权**：订阅端不要盲目订阅 `#`；发布端主题设计避免注入式拼接。
- **Broker 加固**：关闭匿名访问、限制连接数、及时打补丁。

## 8. 与 HTTP 的对比

| 维度 | MQTT | HTTP |
|------|------|------|
| 通信模型 | 发布/订阅，双向推送 | 请求/响应，客户端主动拉取 |
| 连接 | 长连接 + 心跳 | 通常短连接（或 HTTP/2 长连接） |
| 开销 | 固定头 2 字节 | 头部较大，文本协议 |
| 实时性 | 好，Broker 主动推送 | 需轮询、长轮询或 WebSocket |
| 可靠性 | QoS 0/1/2 可选 | 依赖 TCP 与业务重试 |
| 适用 | IoT、消息推送、状态同步 | Web API、资源获取 |

## 9. 常见实践与踩坑

- **主题设计先规划**：按 `产品/设备/功能/数据` 分层，便于通配订阅与权限控制。
- **QoS 按需选**：不要让所有消息都用 QoS 2，性能与带宽代价高。
- **Client ID 稳定**：需要离线消息恢复时，同一设备使用固定 Client ID 且 Clean Session = false。
- **遗嘱 + 状态主题**：设备上线/离线用状态主题 + 遗嘱消息，避免「假在线」。
- **处理重连**：网络恢复后重新订阅；会话持久化时确认消息是否能补发。
- **Retain 的副作用**：陈旧保留消息可能误导新订阅者，注意过期清理。
- **Backpressure**：消息积压时控制订阅速率，避免客户端 OOM。

## 10. Swift 客户端示例（CocoaMQTT）

iOS 没有系统内置 MQTT 客户端，下面以 CocoaMQTT 为例。示例只演示「连接 → 订阅 → 发布 → 重连 → 遗嘱」主链路，具体 API 以实际集成版本为准。

```swift
import CocoaMQTT
import UIKit

final class MQTTService: NSObject, CocoaMQTTDelegate {
    private let client: CocoaMQTT
    private let deviceID: String
    private var seenMessageIDs = Set<String>()

    init(host: String, port: UInt16 = 8883, deviceID: String) {
        self.deviceID = deviceID
        let clientID = "ios-\(deviceID)"      // 同一设备固定，Broker 才能恢复会话
        self.client = CocoaMQTT(clientID: clientID, host: host, port: port)
        super.init()

        client.username = "app"
        client.password = "token"
        client.keepAlive = 30
        client.cleanSession = false           // 重连后恢复订阅与 QoS 1/2 未确认消息
        client.autoReconnect = true
        client.enableSSL = true
        client.allowUntrustedCerts = false
        client.delegate = self

        let will = CocoaMQTTWill(topic: "device/\(deviceID)/state", payload: "offline")
        will.qos = .qos1
        will.retained = true
        client.willMessage = will             // 异常断开时 Broker 代发 offline
    }

    func connect() {
        client.connect()
    }

    func subscribeState() {
        // 主题分层：设备 ID + 功能，便于 ACL 与通配订阅
        client.subscribe("device/\(deviceID)/#", qos: .qos1)
    }

    func publishOnline() {
        let msg = CocoaMQTTMessage(topic: "device/\(deviceID)/state", string: "online")
        msg.qos = .qos1
        msg.retained = true                   // 新订阅者立刻拿到最新状态
        client.publish(msg)
    }

    func mqtt(_ mqtt: CocoaMQTT, didConnectAck ack: CocoaMQTTConnAck) {
        guard ack == .accept else { return }
        subscribeState()                      // 会话不持久时也要重订阅
        publishOnline()
    }

    func mqtt(_ mqtt: CocoaMQTT, didReceiveMessage message: CocoaMQTTMessage, id: UInt16) {
        // QoS 1 可能重复，按业务消息 ID 去重
        guard let text = String(data: message.payload, encoding: .utf8),
              let msgID = messageID(from: text),
              seenMessageIDs.insert(msgID).inserted else { return }
        DispatchQueue.main.async { /* 更新 UI 或通知业务层 */ }
    }

    func mqttDidDisconnect(_ mqtt: CocoaMQTT, withError err: Error?) {
        // autoReconnect 由库处理；这里只记录原因，回到前台可主动检查连接
    }

    private func messageID(from text: String) -> String? { /* 解析业务消息 ID */ nil }
}
```

> 示例要点：Client ID 固定 + `cleanSession = false` 才能恢复会话；QoS 1 仍要按业务 ID 去重；Retain 用于发布「最新状态」，遗嘱主题要和在线状态主题一致；UI 更新回主线程。

## 11. CocoaMQTT 内部主逻辑

> 依据 emqx/CocoaMQTT 源码与 Wiki（2021）梳理；库仍在演进，具体行为以锁定的版本 tag 为准。

核心类 `CocoaMQTT` 不做拆包和重传，只做**状态与编排**：连接状态 `connState`、配置（Client ID / Keep Alive / Clean Session / 遗嘱）、订阅表 `subscriptions`、自动重连退避（默认 1s 起，指数增长到 128s），并把回调切到 `delegateQueue`（默认主线程）。对外暴露 `connect / publish / subscribe / ping / disconnect` 这套门面。

### 11.1 收发两条链路

```mermaid
flowchart LR
  subgraph 发送
    A[业务 API] --> B[CocoaMQTT 核心]
    B --> C[Deliver]
    C --> D[Socket]
  end
  subgraph 接收
    E[Socket] --> F[Reader]
    F --> G[CocoaMQTT 核心]
    G --> H[Delegate]
  end
```

**接收链路：Socket → Reader → 核心类 → Delegate**

- `CocoaMQTTSocket` 包装 `MGCDAsyncSocket`（CocoaAsyncSocket 分支），只负责 TCP 连接、TLS 信任评估、iOS 后台 socket，以及把 read / write / disconnect 事件转发给核心类；通过 `CocoaMQTTSocketProtocol` 抽象，便于替换和测试。
- `CocoaMQTTReader` 是三段式状态机：`readHeader()` 读 1 字节固定头 → `readLength()` 读剩余长度（最多 4 字节，校验最小编码和最大包长）→ `readPayload()` 读负载 → `frameReady()` 按 `FrameType` 构造 `FrameConnAck / FramePublish / FramePubAck / FramePubRec / FramePubRel / FramePubComp / FrameSubAck / FrameUnsubAck / FramePingResp / FrameDisconnect / FrameAuth` 并回调 delegate。协议错误就 `socket.disconnect()`，然后回到 `readHeader()` 继续下一包。

**发送链路：API → 核心类 → Deliver → Socket**

- `CocoaMQTTDeliver` 是 QoS 引擎，跑在串行队列 `deliver.cocoamqtt.emqx` 上。
- `mqueue` 待发队列（默认上限 1000）、`inflight` 飞行窗口（默认 10）、`connectionQueue` 暂存 CONNECT 期间的新消息、`storage` 用于会话恢复。
- 路径是 `add()` → `tryTransport()` → `deliver()` → `sendfun()`，再经 `eventLoopQueue` 回到核心类写 socket。
- QoS 0 直接发；QoS 1/2 进 `inflight`，带 `nextRetryAtUptimeNs`；MQTT 3.1.1 下 `awaitingTimer` 默认 5000ms 重发，重发时置 `dup = true`。
- `ack(by:)` 根据 `PUBACK / PUBREC / PUBCOMP` 移除 inflight；QoS 2 收到 PUBREC 时把 `FramePublish` 替换成 `FramePubRel`。MQTT 5 还受 `receiveMaximum` 发送配额约束。

### 11.2 连接保活与恢复

- `keepAlive` 定时发 PINGREQ；断线时按 `autoReconnect` 退避重连（1s → 128s 上限）。
- `cleanSession = false` 时配合 Deliver 的 `storage` 恢复未确认消息；`subscriptions` 保存当前订阅表，重连后据此确认订阅。

### 11.3 对自己封装 SDK 的启示

- 协议抽象隔离传输层（`CocoaMQTTSocketProtocol`），便于替换和单测。
- 串行队列收口状态与队列，避免多线程竞态。
- 把「连接 / 拆帧 / 重传 / 业务回调」分成四层，业务侧只依赖门面与错误分类。

### 11.4 内部主逻辑代码示例（脱敏伪代码）

下面**不是 CocoaMQTT 源码**，而是把上面四条链路压缩成能在白板上讲清的最小实现。`Frame / FrameType / QoS` 为简化占位，真实库还要处理 MQTT 5 属性、最大包长、最小编码和会话存储。

**① Reader：把字节流拆成一帧一帧**

```swift
final class PacketReader {
    enum State { case header, length, payload }

    private var state: State = .header
    private var header: UInt8 = 0
    private var length = 0
    private var multiplier = 1
    private var payload: [UInt8] = []

    var onFrame: (UInt8, Data) -> Void = { _, _ in }

    func feed(_ input: [UInt8]) {
        var i = 0
        while i < input.count {
            switch state {
            case .header:
                header = input[i]; i += 1
                state = .length

            case .length:
                let b = input[i]; i += 1
                length += Int(b & 0x7f) * multiplier
                if b & 0x80 == 0 {
                    if length == 0 { emit() } else { state = .payload }
                } else {
                    multiplier *= 128
                }

            case .payload:
                let need = length - payload.count
                let take = min(need, input.count - i)
                payload.append(contentsOf: input[i..<(i + take)])
                i += take
                if payload.count == length { emit() }
            }
        }
    }

    private func emit() {
        onFrame(header & 0xf0, Data(payload))
        reset()
    }

    private func reset() {
        state = .header; header = 0
        length = 0; multiplier = 1
        payload = []
    }
}
```

**② Deliver：待发队列 + 飞行窗口 + QoS 重传**

```swift
final class DeliveryEngine {
    private var queue: [Frame] = []
    private var inflight: [UInt16: Frame] = [:]
    private var nextID: UInt16 = 1
    private let windowSize = 10

    func add(_ frame: Frame) {
        queue.append(frame)
        drain()
    }

    private func drain() {
        while inflight.count < windowSize, let next = queue.first {
            queue.removeFirst()
            var frame = next
            frame.msgid = nextID &+= 1
            frame.dup = false
            inflight[frame.msgid] = frame
            transport.write(frame.encoded())   // 真实库走 eventLoopQueue → socket
            scheduleRetry(frame.msgid)          // 3.1.1 下 5s 后置 dup 重发
        }
    }

    func ack(_ msgid: UInt16, type: FrameType) {
        guard let frame = inflight[msgid] else { return }

        if frame.qos == .qos1, type == .puback {
            inflight.removeValue(forKey: msgid)
        } else if frame.qos == .qos2, type == .pubrec {
            // PUBLISH 被 PUBREL 替换，继续占飞行窗口直到 PUBCOMP
            let pubrel = Frame(type: .pubrel, msgid: msgid, qos: .qos2)
            inflight[msgid] = pubrel
            transport.write(pubrel.encoded())
        } else if type == .pubcomp {
            inflight.removeValue(forKey: msgid)
        }
        drain()
    }

    private func scheduleRetry(_ msgid: UInt16) { /* 定时器 + nextRetryAtUptimeNs */ }
}
```

**③ 核心类：状态编排与 Delegate 回调**

```swift
final class MiniMQTT {
    private let reader = PacketReader()
    private let deliver = DeliveryEngine()
    private var subscriptions: [String: QoS] = [:]

    func connect(host: String, port: UInt16 = 8883) {
        reader.onFrame = { [weak self] type, payload in
            self?.handle(type: FrameType(type), payload: payload)
        }
        transport.connect(host: host, port: port)   // TCP + TLS 由 Socket 层负责
    }

    private func handle(type: FrameType, payload: Data) {
        switch type {
        case .connack:
            deliver.resume()                         // 放行 CONNECT 期间暂存的消息
            subscriptions.forEach { subscribe($0.key, qos: $0.value) }
        case .publish:
            delegate?.didReceive(parsePublish(payload))
        case .puback, .pubrec, .pubcomp:
            deliver.ack(msgid(from: payload), type: type)
        case .pingresp:
            keepAlive.reset()
        default:
            break
        }
    }

    func publish(_ frame: Frame) { deliver.add(frame) }

    func subscribe(_ topic: String, qos: QoS) {
        subscriptions[topic] = qos
        transport.write(Frame(type: .subscribe, topic: topic, qos: qos).encoded())
    }
}
```

> 对应关系：Reader 对应 `CocoaMQTTReader`，Deliver 对应 `CocoaMQTTDeliver`，MiniMQTT 对应 `CocoaMQTT`；Socket 层被收进 `transport` 占位。面试讲的时候强调「库把协议拆成四层，业务只依赖门面」。

### 11.5 transport 的 MGCDAsyncSocket 实现示例

CocoaMQTT 的 `CocoaMQTTSocket` 包装 `MGCDAsyncSocket`（CocoaAsyncSocket 分支）。下面按它的接口形态写脱敏示例，展示 `connect / write / readData(toLength:tag:) / disconnect` 和事件转发；示例类名沿用 `CocoaMQTTSocket` 便于对照，但实现是教学简化版、不是库源码，证书信任评估在真实库里由 `CocoaMQTTServerTrustEvaluator` 单独处理。

**协议抽象**

```swift
protocol MQTTSocketProtocol: AnyObject {
    func setDelegate(_ delegate: MQTTSocketDelegate?, queue: DispatchQueue)
    func connect(host: String, port: UInt16, timeout: TimeInterval) throws
    func write(_ data: Data, tag: Int)
    func read(length: UInt, timeout: TimeInterval, tag: Int)
    func disconnect()
}

protocol MQTTSocketDelegate: AnyObject {
    func socketDidConnect(_ socket: MQTTSocketProtocol)
    func socket(_ socket: MQTTSocketProtocol, didRead data: Data, tag: Int)
    func socket(_ socket: MQTTSocketProtocol, didWrite tag: Int)
    func socket(_ socket: MQTTSocketProtocol, didDisconnect error: Error?)
}
```

**用 MGCDAsyncSocket 实现**

```swift
import MqttCocoaAsyncSocket

final class CocoaMQTTSocket: NSObject, MQTTSocketProtocol {
    private let socket = MGCDAsyncSocket()
    private weak var delegate: MQTTSocketDelegate?
    private var tlsSettings: [String: NSObject]?
    private var enableTLS = false

    func setDelegate(_ delegate: MQTTSocketDelegate?, queue: DispatchQueue) {
        self.delegate = delegate
        socket.setDelegate(self, delegateQueue: queue)   // 回调切到核心类队列
    }

    func configureTLS(serverName: String, certificates: [SecCertificate] = []) {
        enableTLS = true
        var settings: [String: NSObject] = [
            kCFStreamSSLPeerName as String: serverName as NSString
        ]
        if !certificates.isEmpty {
            settings[kCFStreamSSLCertificates as String] = certificates as NSArray
        }
        tlsSettings = settings
    }

    func connect(host: String, port: UInt16, timeout: TimeInterval) throws {
        try socket.connect(toHost: host, onPort: port, withTimeout: timeout)
    }

    func write(_ data: Data, tag: Int) {
        socket.write(data, withTimeout: -1, tag: tag)
    }

    func read(length: UInt, timeout: TimeInterval, tag: Int) {
        socket.readData(toLength: length, withTimeout: timeout, tag: tag)
    }

    func disconnect() {
        socket.disconnect()
    }
}

extension CocoaMQTTSocket: MGCDAsyncSocketDelegate {
    func socket(_ sock: MGCDAsyncSocket, didConnectToHost host: String, port: UInt16) {
        #if os(iOS)
        _ = sock.enableBackgroundingOnSocket()   // 后台保活
        #endif
        if enableTLS {
            sock.startTLS(tlsSettings ?? [:])    // 等 socketDidSecure 再报连接成功
        } else {
            delegate?.socketDidConnect(self)
        }
    }

    func socketDidSecure(_ sock: MGCDAsyncSocket) {
        delegate?.socketDidConnect(self)
    }

    func socket(_ sock: MGCDAsyncSocket, didRead data: Data, withTag tag: Int) {
        delegate?.socket(self, didRead: data, tag: tag)
    }

    func socket(_ sock: MGCDAsyncSocket, didWriteDataWithTag tag: Int) {
        delegate?.socket(self, didWrite: tag)
    }

    func socketDidDisconnect(_ sock: MGCDAsyncSocket, withError err: Error?) {
        delegate?.socket(self, didDisconnect: err)
    }
}
```

**和 Reader 的配合**：Socket 不自己拆包，而是按 Reader 的请求读指定长度；`tag` 区分当前读到的是哪一段（header = 0，length = 1，payload = 2）。

```swift
func socketDidConnect(_ socket: MQTTSocketProtocol) {
    reader.start()                         // 第一次 read(length: 1, tag: header)
}

func socket(_ socket: MQTTSocketProtocol, didRead data: Data, tag: Int) {
    switch tag {
    case 0: reader.headerReady(data.first!)  // 固定头
    case 1: reader.lengthReady(data.first!)  // 剩余长度
    default: reader.payloadReady(data)       // 变长负载
    }
}
```

> 要点：`transport` 只做字节管道与事件转发；协议状态、拆帧和 QoS 重传分别在 Reader / Deliver 里，核心类通过协议注入把这几层拼起来。
