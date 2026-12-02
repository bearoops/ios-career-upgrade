# JD 搜索方法说明（2026-12-02 实操记录）

> 这份文档回答两个问题：**这次是怎么搜到这些岗位的**，以及**你以后怎么自己搜**。
> 配套样本：[国内 JD 样本](国内JD样本.md)（9 个）· [海外 JD 样本](海外JD样本.md)（9 个）。

---

## 0. 核心方法论（先看这条）

**SEARCH 五步法**：

```
S - Search terms   搜对关键词（不是职位名，是职责词）
E - Evidence first 看职责不看标题
A - Adjust filters 调平台与地域筛选
R - Record         立即记录原文与链接
C - Classify       按池 A/B + 优先级分类
H - Harvest        提炼高频词反哺学习与简历
```

**最重要的一条**：你在 LinkedIn 搜 `iOS AI` 搜不到，不是因为没岗位，而是因为**岗位标题不写 "iOS AI"**。海外把这类岗位叫 "iOS Engineer (AI-native)"、"iOS Engineer — AI Mobile"，或者干脆叫 "iOS Software Engineer" 但在职责里写 AI features。**所以搜职责词，不搜职位名。**

---

## 1. 国内搜索方法

### 1.1 用的关键词（4 组，实际有效）

> ⚠️ **已删除大厂定向搜索词**（如「字节 阿里 腾讯 iOS AI原生…」）。用户已明确判断头部大厂履历不匹配，**不再为大厂岗位投入搜索时间**。以下保留的是中小厂/创业公司友好的关键词。

| 关键词 | 命中样本 | 有效性 |
|---|---|---|
| `iOS AI客户端工程师 招聘 大模型 流式 SSE 2026 深圳 北京 薪资` | 晰见科技、猎聘 iOS AI 60–90K | ★★★★★ |
| `AI Agent 客户端研发工程师 iOS 招聘 创业公司 AIGC` | 码士集团、智谱 AI | ★★★★★ |
| `iOS 开发工程师 AI交互 端侧智能 招聘` | 智谱 AI、中小厂 AI 产品岗 | ★★★★☆ |
| `端侧AI iOS 开发工程师 招聘` | 移动安全/端侧推理岗（多为池 B，需过滤） | ★★★☆☆ |

### 1.2 用的平台

| 平台 | 用途 | 特点 |
|---|---|---|
| **猎聘** | 主力，薪资标注最清晰（60–90K、25–50K 都出自这里） | 岗位质量高，但需筛掉猎头重复帖 |
| **BOSS 直聘** | 中小厂/创业公司岗位聚合 | 标题党多，必须读职责；**大厂岗直接跳过** |
| **DataHub / 鱼泡 / 职友集** | 补充（智谱岗等） | 小平台常有创业公司岗位，别忽略 |
| **Wellfound / 脉脉** | 创业公司岗位与内推 | 更适合你的背景 |

### 1.3 筛选规则（每条都要过）

1. ✅ 职责里出现：AI 功能集成 / 大模型 / LLM / Agent / 流式响应 / 多模态 / SSE
2. ✅ 技术栈以 Swift/OC/iOS 原生为主
3. ❌ 排除：要求 INT4 量化 / 算子适配 / NPU 后端 / C++ 算法专家 → 池 B，不投
4. ❌ 排除：纯外包驻场、无 AI 内容的普通 iOS 岗
5. ⚠️ 标注：跨端要求（Flutter/RN）——不是硬排除，但要记为缺口

---

## 2. 海外搜索方法

### 2.1 用的关键词（4 组，实际有效）

| 关键词 | 命中样本 | 有效性 |
|---|---|---|
| `"iOS" "on-device AI" OR "Core ML" OR "MLX" engineer job remote 2026 salary` | Dev Technology $100–160K、Trust In SODA £100k | ★★★★★ |
| `iOS engineer AI features streaming responses remote Europe Asia 2026 "iOS" LLM CoreML hire` | Sowelo（欧洲远程）、AboutJobs（波兰）、HeartStamp、RemoteITJobs、OnHires | ★★★★★ |
| `site:linkedin.com/jobs "iOS" "AI" engineer "on-device" OR "LLM" mobile 2026 remote` | 猎聘外资远程 iOS（隐藏岗）、端侧 AI 游戏岗 | ★★★☆☆ |
| `Senior iOS Engineer streaming AI remote 2026` | 标准模板岗批量出现 | ★★★★☆ |

### 2.2 关键关键词拆解（为什么这样搜）

| 关键词片段 | 为什么有效 |
|---|---|
| `on-device AI` / `Core ML` / `MLX` / `TensorFlow Lite` | 海外端侧 AI 岗的标准术语 |
| `AI integration` / `AI-powered features` | 职责里的原话，命中「在 iOS 岗里集成 AI」的隐藏岗 |
| `streaming responses` / `retries` / `fallbacks` | 你的流式 Demo 强项，也是这些岗的核心要求 |
| `non-deterministic AI behavior` | 高度特异的词，一搜一个准（表示岗位真的做 AI 交互） |
| `AI-native` / `agent-first` | 创业公司常用自我描述 |
| `fully remote in Europe` | 锁定对中国候选人时区友好的岗位 |

### 2.3 用的平台

| 平台 | 用途 | 特点 |
|---|---|---|
| **Wellfound** | 海外创业公司首选 | 明确标远程地域/融资阶段/技术问题，但本次未直接命中样本 |
| **LinkedIn** | 按公司找人、看公开技术表达 | 关键词搜索匹配差，不适合直接搜岗位 |
| **RemoteHunt / RemoteITJobs / Remotera** | 纯远程岗聚合 | 本次命中多个标准模板岗 |
| **ReactRemoteJobs / FarCoder / CareerPlan** | 远程岗转载 | 同一岗位多平台重复，注意去重 |
| **CodeMind / Mobilesignal** | 美国远程岗 | 高薪但多限美国居住，需核对地域门槛 |
| **猎聘 / BOSS 的英文岗** | 别忽略 | 外资远程岗常在这里（如 30–60K 不限学历年龄岗） |

### 2.4 海外岗位的三道硬门槛（搜到≠能投）

1. **地域/工作许可**：$100–175K 的美国岗多限 US residency 或需 clearance → 直接排除
2. **时区重叠**：HeartStamp 要求 4 小时 US Pacific 重叠 → 对中国不友好
3. **语言**：多数要求 working English，部分要粤语（Appnovation/Accenture）→ 按你的英语现状评估

> 对中国候选人友好的组合：**欧洲远程 + B2 英语门槛 + 异步流程 + 3–5 年经验**。

---

## 3. 记录格式（每份 JD 存什么）

每条样本必须记录：

1. 公司 / 岗位 / 薪资 / 地点 / 经验学历要求
2. 原链接（方便复核时效）
3. 职责要点（原文摘录，不改写）
4. 硬性要求 vs 加分项（分开列）
5. 匹配度评估（命中点 / 风险点 / 建议）
6. 池 A/B 判断
7. 地域/语言/签证门槛（海外岗必填）

> 保存原始信息而不是只写结论——面试前要回看原 JD 准备针对性回答。

---

## 4. 分类与反哺（SEARCH 的 C/H 两步）

### 4.1 分类规则

| 类别 | 判断标准 | 动作 |
|---|---|---|
| S 靶心 | 主线+副线合一 / 职责与 Demo 完全对应 | 月 3 第一批投 |
| A | 硬性要求基本命中 | 月 3–4 投 |
| B | 有硬缺口（跨端/硬件/时区） | 练手或补缺口后投 |
| 排除 | 学历不符 / 地域不符 / 无 AI 内容 | 不投 |

### 4.2 反哺学习与简历（本次已识别的高频词）

| 高频职责词 | 反哺动作 |
|---|---|
| streaming responses / retries / fallbacks | 第 1 月流式 Demo 的核心目标（已在计划中） |
| non-deterministic AI behavior | 概念笔记第 7 条「失效边界」；英文叙述模板加这段 |
| CoreML / on-device ML | 月 2 加分 Demo |
| async/await / concurrency / background tasks | iOS 强项，简历量化呈现 |
| AI Coding 工具（Claude/Cursor/Codex） | 月 1 D3 接入，已在计划中 |
| 跨端 Flutter/RN | 月 2 Demo 加「原生桥接对比」说明 |
| SSE / WebSocket / 长连接 | 概念笔记 + Demo 覆盖 |

---

## 5. 常见错误（这次踩过的坑）

| 错误 | 后果 | 正确做法 |
|---|---|---|
| 搜 `iOS AI`（两个词硬拼） | 搜不到，误以为没岗位 | 搜职责词：`AI integration` / `streaming responses` / `on-device` |
| 看标题判断岗位 | 把普通 iOS 岗当 AI 岗（你加的 3 份英文 JD 都是） | **读职责**，找 AI features / LLM / streaming 字样 |
| 把公司 tagline 当岗位内容 | Appnovation 自称 AI Product Company 但职责无 AI | 区分「公司介绍」和「岗位职责」 |
| 忽略小平台 | 智谱岗等创业公司岗位常不在大平台首页 | DataHub / 鱼泡 / 聚合站都扫一遍 |
| 只看薪资不看门槛 | $175K 岗限美国居住，白投 | 先筛地域/语言/签证硬门槛 |
| 岗位去重不做 | 同一 AI-native 岗在 5 个平台重复 | 按公司+岗位名去重，避免浪费投递额度 |

---

## 6. 给手动搜索的操作清单（你可以照做）

**国内（20 分钟/次）**：
1. 猎聘搜索框输入 `iOS AI 流式` → 按薪资降序看前 20 条
2. BOSS 输入 `iOS 大模型 客户端` → 只看大厂和 AI 公司
3. 对每条读前 3 条职责，有「流式/大模型/Agent/多模态」就记录
4. 贴到 `jobs/JD分析模板.md`，标注池 A/B

**海外（20 分钟/次）**：
1. Wellfound 搜 `iOS AI` → 筛选 Remote + 公司阶段
2. LinkedIn 搜 `iOS engineer AI integration streaming` → 只看人/公司动态里的招聘
3. RemoteHunt / RemoteITJobs 搜 `iOS AI native` → 记录地域门槛
4. 对每条先确认「地域/签证/时区」三道门槛，再记职责
5. 用 [英文 JD 分析](../英文JD分析-2026-12.md) 里的标准模板对照，判断是否值得投

**频率**：每周 1 次，更新 `jobs/JD词频分析.md`。月 1 目标是累计 20 份（当前 18 份：6 中文截图 + 3 英文 + 9 本次搜索）。

---

## 7. 本次搜索的局限

- 结果是 2026-12-02 的快照，招聘状态会变；投递前点原链接复核。
- 部分岗位来自聚合站转载，原始发布方信息可能滞后。
- 薪资为招聘报价，非实际到手；海外薪资需考虑税务与汇率。
- 「海外岗位高度同质」是基于 9 份样本，不代表整个市场——但足以支撑「准备一套通用作品覆盖多数岗位」的策略。
