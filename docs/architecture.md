# 架构设计

> 版本：v2.1（团队评审版）｜产品需求：[prd.md](prd.md)｜状态：待评审

## 1. 项目背景与定位

### 1.1 要解决的问题

高校人工智能通识课面向大量非计算机专业本科生，当前有两个矛盾：

1. **“幻觉教育”停留在概念**：课堂上讲“大模型会幻觉”，学生能复述“AI 会一本正经地胡说”，但面对一条格式规范、带引文的 AI 生成内容，仍缺少逐条回原文核对的习惯，高频失手在**编造文献、张冠李戴、数值误读、证据不足**四类。
2. **通用聊天工具进不了课堂**：直接给结论、容易偏离教材口径、无出处或伪造出处、没有学习状态追踪；教师也无法在 45 分钟课堂里看到全班共性误区。

### 1.2 定位与用户

> **“跟着 AI 学，同时学会核查 AI。”**

| 用户 | 诉求 |
|---|---|
| 学生（大一、大二，非计算机专业为主） | 按步学懂概念，每条关键结论能点开看教材原文；15–20 分钟内亲手识破 AI 讲解里的错误；课后按误区和薄弱点复习 |
| 授课教师（大班、助教有限） | 可直接嵌入 45 分钟课堂的“微课 + 实验 + 教学文档”；AI 讲解与教材一致；匿名看板快速定位共性误区，断网不翻车 |

两个场景：**课中嵌入式微实验**（微课 6–8 分钟 → 学生实验 17–19 分钟 → 看板讲评 10–12 分钟 → 小结 5 分钟）；**课后自主复习**（个人报告 + 误区回放 + 加练）。

### 1.3 与 v0.1《幻觉取证室》的关系

v0.1 是“单点静态网页实验”，本版升级为“可核验 AI 辅助学习系统”：在原有取证实验之外，加入诊断、教材知识点路径、带出处的单步教学与原文校验、个人报告与教师看板。原 v0.1 仓库（hallucination-forensics）保留为历史版本，不并入本仓库。

## 2. 架构约束与设计原则

先把约束定死，架构从约束里推出来：

1. **课堂与答辩不能依赖网络**：离线必须能完整跑完主流程；在线只做讲解增强。
2. **立场与教材一致**：AI 讲解的每条关键结论都要锚定教材切片，先校验、后展示，未通过的模型内容不展示，整张切回该节点预审讲解卡；未通过的模型内容不得进入复习与报告依据。
3. **三人八周，还要同时做微课、文档与试用**：系统做窄、内容先行、规则能写成纯函数就不引服务。
4. **不采集个人信息**：匿名会话，自由文本不上传；服务端只收结构化事件。
5. **结果可复现**：状态机、评分、反馈、校验、报告全部是确定性纯函数；模型只负责生成“讲解候选”。
6. **4C 合规**：只用国产白名单模型；AI 使用留痕；教材短句引用、注明版权；提交目录按官方 4 个文件夹组织。

### 2.1 关键取舍

| 决策 | 理由 | 代价 |
|---|---|---|
| 状态机/评分/校验/反馈写成同构纯函数 `core/`，会话放浏览器，服务端不保存学习会话 | 在线与离线一份实现，可单测、可复现，没有两套逻辑漂移 | 无服务端会话，做不了账号、跨设备续做 |
| 预审讲解卡为主内容，在线模型为增强 | 课堂与答辩稳定；止损线触发时不空转 | 内容必须先写；实时生成只算加分项 |
| 引用存在性只认 `chunkId` + 严格子串，另做轻量一致性规则检查 | 结论可解释、可测试，符合“先看原文” | 模型改写引用会触发预审卡降级，通过率取决于提示词与模型；自动规则不能证明结论成立 |
| 取消 token 级流式，一次返回校验后的讲解卡 | 未校验内容不该先展示给学生 | 少了打字机效果，用骨架与阶段文案过渡 |
| 题量压到 34、P0 只做第 2 章 | 8 周 3 人能交付，中期有稳定演示物 | 第 7 章与看板后置，答辩覆盖面略窄 |
| 事件用 JSONL 文件，不引数据库 | 20 人规模够用，免运维 | 不支持复杂查询与多实例共享 |

## 3. 范围与阶段

| 级别 | 内容 |
|---|---|
| **P0（W1–W4；1-24 前可演示）** | 第 2 章 4 节点（KP-201～204）与 3 道主线取证；诊断、路径、三拍教学、预审卡与在线校验降级、取证评分与双层反馈、节点讲解缓存、误区复习（原题回放与误区卡）、个人报告与打印、本地持久化与机房清空；离线单文件；`/api/teach` 在线接口；微课脚本与教学文档初稿 |
| **P1（W5–W6，冻结前）** | 第 7 章 6 节点（KP-701～706）与 3 道主线取证；匿名教师看板（隐藏答案讲评、JSON/CSV 导出）；平行前后测各 8 题；加练题库 12 题；教材溯源弹层 |
| **P2 / 不做** | 考前复习排程、LLM 误区归类、课程包编辑器、账号与多班级、OCR/文件上传、3D/多 Agent、微调、小程序/App |

**题量**：主线 6（正确引用 2 + 四类错因各 1，每章 1 真 2 假交错）+ 加练 12 + 前后测 16 = **34 题**；另有 **10 张预审讲解卡**（每节点 1 张：预测题 + 2–4 条引用结论 + 检查题）。五类错因与三选一的映射见 §9.1。

**里程碑**：M1（1-24）第 2 章离线闭环 + 在线单节点校验与降级 + 微课脚本；M2（3-01）P0 + P1 + 微课成片 + 7 项教学文档 + 15–20 人试用报告 + 4C 提交包。

## 4. 总体架构

```text
┌────────────────────────────── 浏览器（单页应用） ──────────────────────────────┐
│  视图层 views/   首页 · 诊断 · 路径 · 单步教学 · 取证 · 复盘 · 报告 · 看板        │
│        │ 读写 session（localStorage: xz.session.v1）                            │
│  应用层 store/ + providers/                                                    │
│     ├─ TeacherProvider   remote（/api/teach） / preset（预审卡，失败自动降级）  │
│     ├─ EventSink         online 批量上报 / offline 仅本地                       │
│     └─ core/             纯函数：状态机 · 规划 · 评分 · 反馈 · 校验 · 报告       │
│  数据层 course-pack/     静态 JSON，构建时打包；离线单文件内联                   │
└──────────────┬─────────────────────────────────────────────┬──────────────────┘
   仅在线模式  │  /api/*                                      │ 静态资源
               ▼                                             ▼
┌──────────────────────────────────────────┐        ┌──────────────────────┐
│  API 服务（Node 20 + Fastify 5）           │        │ 静态托管 / 离线单文件 │
│  POST /api/teach      取切片 → 模型 → 校验 │        └──────────────────────┘
│  POST /api/events     匿名事件追加（JSONL） │
│  GET  /api/dashboard  聚合查询（口令）      │
│  GET  /api/health                          │
│  llm.js  → 国产大模型（OpenAI 兼容接口）    │
└──────────────────────────────────────────┘
```

**服务端只做四件事**：代理模型并校验引用、接收匿名事件、聚合并返回看板数据、健康检查。它不保存学习会话、不判分、不存自由文本；仅保留匿名事件、持久化日配额，以及内存中的限流计数和节点讲解缓存。在线与离线共用同一份 `core/`：

| 能力 | 在线模式 | 离线模式 |
|---|---|---|
| 诊断、路径、评分、反馈、报告 | 浏览器 `core/` | 同左，完全一致 |
| 节点讲解 | `/api/teach`：查节点缓存 → 未命中则模型生成 → 校验 → 返回并缓存 | 直接返回预审卡 |
| 事件 | 批量上报 `/api/events` | 只写本地，不上报 |
| 教师看板 | 可用 | 不适用 |

## 5. 模块划分

| 模块 | 位置 | 职责 | 边界 |
|---|---|---|---|
| 状态机 | `core/stateMachine.js` | `transition(session, action)`：返回下一状态与待执行动作；非法动作返回错误且不改状态 | 不做 IO、不渲染 |
| 路径规划 | `core/planner.js` | `planPath(graph, diagnostic)`：计算掌握度、校验 DAG、纳入带取证题的节点及其前置闭包、按掌握度折叠、生成 4–5 节点路径 | 不调模型 |
| 取证评分 | `core/scoring.js` | `scoreForensics(question, answer)`：判断分、证据分、全选惩罚、判断错截断 | 纯函数 |
| 双层反馈 | `core/feedback.js` | `buildFeedback(question, result)`：模块 A 客观结论 + 模块 B 作答诊断（按优先级） | 纯函数 |
| 原文校验 | `core/verifier.js` | `normalizeText`、`verifyClaim(claim, chunks)`：归一化、严格子串、白名单、轻量一致性检查 | 切片由参数传入 |
| 报告 | `core/report.js` | `buildReport(session, pack)`：分类型统计、误区标签、小样本展示规则 | 纯函数 |
| 页面 | `app/src/views/` | 8 个视图与组件；只读 `session`、发 `action`、调 provider | 不写评分/校验逻辑 |
| 会话存储 | `app/src/store/session.js` | 建会话（随机 `sessionId`）、读写 `localStorage`、存储不可用时降级内存、本地计时、`packVersion` 比对、机房清空 | 无 PII |
| 讲解提供者 | `app/src/providers/teacher.js` | `remote` / `preset` 选择；超时、异常、离线时切 preset 并记 fallback 事件 | 不改数据 |
| 事件上报 | `app/src/providers/events.js` | 内存队列、批量上报；400 丢弃整批，网络错误 / 429 / 503 保留在本地会话并停止自动连续重试，不阻塞主流程 | 无自由文本 |
| 教学接口 | `server/src/teach.js` | 校验请求与限流 → 查节点讲解缓存 → 取白名单切片 → 组提示词 → 调模型 → schema 校验 → 调 `core/verifier` → 组装 `TeachCard`；失败重试 1 次后返回预审卡 | 不存会话 |
| 模型封装 | `server/src/llm.js` | OpenAI 兼容 `fetch`、12 秒超时、错误映射 | 不记录密钥 |
| 事件/看板 | `server/src/events.js`、`dashboard.js` | JSONL 追加、限流、字段白名单；口令校验与聚合（`n<5` 不出百分比） | 不存 IP |
| 构建校验 | `scripts/validate-pack.mjs` | 按 `--stage=p0` 或 `--stage=full` 执行 §7.10 规则；非 0 退出码阻断构建 | — |
| 离线构建 | `scripts/build-offline.mjs` | 把 JS 打包为 IIFE，与 CSS/JSON 一起内联为一个 HTML | — |

## 6. 关键流程

### 6.1 端到端主流程

```text
首页/选章 → 诊断(3 题) → 规划(4–5 节点) → 单步教学(预测→讲解→检查) ─┐
     ▲                                                                 │ 穿插 3 道取证
     │                                                                 ▼
     └── 个人报告(可打印) ← 误区复盘(错题回放) ← 取证(检索→选证→判断→双层反馈)
教师看板 ← 匿名事件聚合（独立设备、口令进入）
```

1. **首页 / 选章**：选择第 2 章或第 7 章，选在线或离线模式，生成随机 `sessionId`，写 `localStorage`；检测到未完成会话时提示“继续上次”或“重新开始”。存储不可用时按 §7.9 降级到内存会话。
2. **诊断**：3 题（含“不确定 / 不会”），提交即由规则算出每个节点初始掌握度与误区标签。
3. **规划**：`planPath` 校验 DAG，纳入带取证题的节点及其前置闭包，生成 4–5 节点路径；掌握度 ≥ 0.8 的节点默认折叠为“快速回顾/可跳过”，可手动展开（§6.5）。
4. **单步教学**：预测（固定题，不评分）→ 申请讲解（在线 `/api/teach`，离线预审卡）→ 逐条渲染绿标“引用原文存在”；校验失败则整张显示预审卡并提示已切换预审内容→ 检查题（答错记误区标签并给 1 次提示）。
5. **取证**：到达挂有取证题的节点后进入；检索筛选 → 自由选入/移出证据 → 三选一 → 提交 → `scoreForensics` + `buildFeedback` → 下一题。
6. **复盘**：按 §6.5 汇总未掌握节点与触发的标签；P0 回放本次答错的诊断题、检查题与取证题，并展示误区卡；P1 增加加练题库。课堂时间紧可跳过。
7. **报告**：`buildReport` 生成个人报告；在线时上报事件；教师在看板查看聚合。

### 6.2 状态机与代码级门禁

会话状态由 `core/stateMachine.js` 的纯函数迁移，所有门禁在纯函数内判定；非法动作返回 `{error}` 且会话不变。

| 状态 | 进入条件 | 允许动作 | 代码门禁 | 异常 / 降级 |
|---|---|---|---|---|
| `S0_HOME` | 首次打开 / 清空 | 选章、选模式、继续或重开 | 校验 `manifest` 完整与 `packVersion` 匹配 | 不匹配则提示重新开始 |
| `S1_DIAGNOSTIC` | 开始学习 | 逐题作答（含“不确定”）；可选理由（仅本地关键词映射） | 3 题全答完才能提交；选“不确定”记 `unknown`，不计蒙对 | 理由留空不影响流程 |
| `S2_PATH_PLAN` | 诊断提交 | 自动规划、查看路径 | 节点存在、无环、前置不倒置、必选节点齐、长度 4–5 | 校验失败回退本章默认线性路径 |
| `S3_STEP_TEACH` | 进入某节点 | 预测 → 请求/展示讲解 → 检查；折叠节点可快速回顾或直接跳过讲解 | 未完成预测不能看完整讲解；展开节点的检查题答完才可离开；仅 `collapsed` 节点可跳过讲解；模型未通过校验的内容不进复习与报告依据 | 讲解失败或超时按 §6.3 降级到预审卡 |
| `S4_FORENSICS` | 到达取证节点 | 检索、自由选证、三选一、提交、下一题 | 至少选 1 条证据且已选判断才能提交；不预览对错 | 全部本地判定，不依赖模型 |
| `S5_REVIEW` | 主线节点处理完成且取证完成 | 错题回放、误区卡；P1 加练题 | 只取已触发的标签与未掌握节点；可跳过 | 时间紧允许直接进报告 |
| `S6_REPORT` | 主线完成或主动结课 | 查看、打印/存 PDF、可选匿名上报 | `n<5` 不出百分比；只展示 `verified` 引用统计 | 上报失败只留本地 |

### 6.3 单步教学与原文校验（先检索、后生成、再校验）

```text
浏览器                                      服务端                              模型
  │ POST /api/teach {sessionId, packId, packVersion, nodeId}
  ├──────────────────────────────▶│
  │                               │ 1 校验 sessionId、包与节点并限流；查节点讲解缓存；取 node.chunkIds 对应切片（白名单）
  │                               │ 2 组提示词：只准用这些切片；输出 JSON；
  │                               │   每条 claim 给 {claim, chunkId, quote}，不得给页码
  │                               │ 3 请求模型（12 s 超时，temperature 0.2）───▶│
  │                               │◀───────────────────────────────────────────┤
  │                               │ 4 schema 校验：claims 2–4 条；quote 10–60 字
  │                               │ 5 core/verifier 逐条校验：quote 为所指 chunk 连续子串，并做轻量一致性检查
  │                               │ 6 全部通过才返回并写缓存；部分未通过 → 整张预审卡；verified=0 重试 1 次，仍失败 → 预审卡
  │◀──────────────────────────────┤ TeachCard（source=llm|preset）
  │ 渲染：绿标“引用原文存在”；失败内容不返回前端，提示“未通过引用校验，已切换预审内容”；记 verification 事件
```

**校验规则**（`core/verifier.js`）：

1. 归一化：先做 Unicode NFKC（全角转半角），英文转小写，再去除空白与普通标点；保留汉字、拉丁字母、数字与 `%`。以下数字符号必须保留：
   - 两个数字之间的 `.`、`-`、`/`，例如 `1.5`、`2026-03`、`3/4`；
   - 数字前的负号，以及数字开头的小数点（如 `-3`、`.5`）；负号统一将 U+2212 `−` 转为 `-`。前一个字符也是数字时，该符号按上一条处理；
   - 判断数字符号时以 NFKC 后、删除空白前的文本为准，不把跨空白的标点拼成数字符号。

   因此 `1.5` 与 `15`、`3/4` 与 `34`、`-3` 与 `3` 归一化后仍不相同。不转换简体字、繁体字或形近字；繁简差异视为不同字符。
2. `chunkId` 必须在 `node.chunkIds` 白名单内，否则 `CHUNK_NOT_ALLOWED`。
3. 归一化后的 `quote` 必须是 `chunk.text` 的连续子串，且汉字数 ≥10，否则 `NOT_IN_CHUNK` / `TOO_SHORT`；缺字段记 `MISSING_FIELDS`。匹配的起点和终点不得截断完整数字（含上述保留的数字符号）；存在多处匹配时，至少一处满足边界要求即可。
4. **轻量一致性检查**：原文存在性通过后，再检查两项确定性规则：
   - `claim` 中的每个阿拉伯数字 token（按同一归一化规则切分，保留 `.`、`-`、`/` 与负号，如 `1.5`、`-3`、`3/4` 各为一个完整 token）必须完整出现在该条引用对应的 `chunk.text` 的 token 序列中，不能按子串或单个数字字符匹配；
   - `claim` 不得包含该节点预审卡 `teach-cards.json` 中人工配置的 `conflictPhrases`（该节点已知的错误表述，归一化后按连续子串匹配）。

   任一项不满足记 `CONSISTENCY_FAILED`。这两项规则只能拦截部分明显冲突，不能证明引用在逻辑上支持结论。
5. 通过：`chapter`、`page` 由服务端用 `chunkId` 反查 `chunks.json` 填入，**不采用模型输出的任何页码**；绿标为“引用原文存在”。模型生成的讲解卡下方固定提示：“‘引用原文存在’仅表示摘录出自教材，结论仍需对照原文判断。”
6. 未通过：服务端丢弃本次模型输出，返回该节点完整预审讲解卡，`source: "preset"`，并提示“未通过引用校验，已切换预审内容”。失败的模型结论和引文不发送到前端、不展示、不缓存、不进入复习与报告依据。
7. 只有展示给学生且通过校验的条目可进入复习与报告依据；`unverified` 一律不进。`verification.total / passed` 统计最后一次模型尝试的原始结果，预审卡替换不改写这两个计数；未调用模型直接返回预审卡时，两者均为 0。
8. 不使用 LCS ≥90%、模糊匹配或专有名词 NER——10 字引用差 1 字就可能翻转语义，且模糊规则不确定。
9. **人工审核边界**：预审讲解卡是权威内容基线，发布前逐条核对结论是否被引用支持（队内交叉复核 + 教师终审）。实时模型讲解在 LLM 门禁测试中逐条人工检查；课堂试用期间，教师可当堂抽查缓存中的在线讲解，每周再从 LLM 门禁测试留存的脱敏样本中复核。发现错误即清除对应缓存、补充 `conflictPhrases` 或改用预审卡。模型讲解与教材冲突时，以教材和预审卡为准。

**个性化边界**：`/api/teach` 返回与学生无关的节点级标准讲解，请求只含匿名 `sessionId`、课程包与节点标识，不传学生作答、理由或误区标签。个性化由浏览器本地完成：按诊断结果折叠或展开路径；讲解后根据本节点已触发的误区标签，从 `manifest.misconceptionTags` 显示对应 `advice`；复盘时定向推送错题与误区卡。这样同一节点的标准讲解可供全班共享缓存。

**降级与错误边界**：

| 情形 | 行为 |
|---|---|
| 单次请求 >12 s、5xx、JSON 不符合 schema、verified=0 | 重试 1 次；仍失败返回预审卡，`source: "preset"`、`fallbackReason` |
| 部分条目未通过（含一致性检查失败） | 整张返回该节点预审卡，`fallbackReason: "VERIFICATION_FAILED"`，不缓存模型输出 |
| 重试后仍有未通过条目 | 若最后一次 `verified=0` 返回 `ZERO_VERIFIED`，否则返回 `VERIFICATION_FAILED`；均整张切预审卡 |
| 未配置 `LLM_API_KEY`、超日配额、被限流、离线 | 直接返回预审卡（`fallbackReason: "NO_KEY" / "QUOTA" / "RATE_LIMIT" / "OFFLINE"`） |
| 全局模型并发已达 4 | 不排队，立即返回预审卡（`CONCURRENCY`） |
| 前端总超时 28 s | 切预审卡并记 `teach_fallback` 事件 |
| 节点讲解缓存（P0 默认） | 服务端按 `nodeId` 缓存全部校验通过的成功结果 10 分钟；完整键为 `packId + packVersion + nodeId + LLM_MODEL + 提示词版本`。缓存命中不调用模型、不占并发、不扣日配额，响应 `cached: true`；失败结果与预审卡不写入缓存。课程包、模型或提示词变更后旧键不再命中；进程重启后缓存清空。同一键的并发未命中请求合并为一次生成 |

### 6.4 取证与反馈流程

1. 卡片展示 AI 论断、引文信息与证据库（3–5 条：关键证据 K 条 + 干扰项 D 条；含 `catalog_search` 模拟检索卡与原文摘录卡两类）。
2. 检索栏可按关键词、来源、年份筛选；**所有证据（含干扰项）都可自由点选或移出，提交前不做对错拦截**。
3. 选择“支持 / 不支持 / 无法判断”并提交；至少选 1 条证据。
4. `scoreForensics` 计算判断分与证据分；`buildFeedback` 生成模块 A + 模块 B；写会话并上报匿名事件。
5. 展示证据链回放：每条关键证据的出处、选中/漏选/误选标记，以及“不支持 vs 无法判断”口诀。

### 6.5 掌握度、学习路径与复盘（在线 / 离线共用纯函数）

**初始掌握度**：诊断题答对记 1，答错或选“不确定 / 不会”记 0。某节点的初始掌握度为所有 `diagnostic.items[].nodeIds` 包含该节点的诊断题得分平均值，保存在 `diagnostic.mastery`。没有任何诊断题覆盖的节点，初始掌握度为 **0.5**，等级为 `unknown`（待确认）；已作答的节点即使掌握度为 0.5，也不标为 `unknown`。在 `diagnostic.coveredNodeIds` 中记录已覆盖节点以区分两者。理由框的关键词命中只增加本地误区标签，不改变掌握度数值（§7.5）。

**后续更新**：当前掌握度存于 `mastery`，诊断提交时复制初始值。节点的检查题首次作答，以及该节点关联的主线取证题首次提交，各更新一次：检查题答对、或取证题判断正确且证据分 > 0，记本次得分 1；否则记 0。更新公式为 `新掌握度 = (当前掌握度 + 本次得分) / 2`。首次更新后不再是 `unknown`；已有作答依据的节点记录在 `observedNodeIds`，诊断提交时初始化为 `diagnostic.coveredNodeIds` 的副本。重做作答与复盘不改变当前掌握度，也不改写首次成绩。

**等级**：

| `masteryLevel` | 判定 | 界面 |
|---|---|---|
| `unknown` | 尚无诊断、检查或取证作答覆盖该节点 | 待确认 |
| `mastered` | 有作答依据且掌握度 ≥ 0.8 | 已掌握 |
| `learning` | 有作答依据且 0.5 ≤ 掌握度 < 0.8 | 学习中 |
| `weak` | 有作答依据且掌握度 < 0.5 | 需加强 |

**路径生成**：诊断提交后，`planPath` 只规划一次。

1. 纳入本章全部带取证题的节点及其前置闭包，按 DAG 拓扑排序；同一拓扑顺序下保持 `chapters[].nodeIds` 原顺序。第 2 章纳入全部 4 个节点；第 7 章纳入 `KP-701`、`KP-702`、`KP-704`、`KP-705`、`KP-706` 共 5 个节点，`KP-703` 不纳入默认路径。
2. 按**初始掌握度**决定默认展示：`mastered` 节点无论是否为前置节点、是否挂有取证题，都折叠为“快速回顾/可跳过”，显示预审卡摘要；其余节点默认展开完整的“预测 → 讲解 → 检查”。学生可随时手动展开折叠节点；折叠节点可直接跳过讲解，记入 `path.skipped`，并视为该节点教学已完成。
3. 折叠或跳过只作用于讲解。节点挂接的主线取证题仍然自动进入，因此每章 3 道取证题全部可达；即使全部节点都已掌握，学生仍会完成这 3 道题。若数据异常导致路径中没有取证题，路径校验失败，回退本章默认线性路径。
4. 学习中途更新的当前掌握度用于复盘和报告，不重排或重新折叠本次路径，避免打断学生。

示例：第 2 章诊断题分别覆盖 `KP-201`、`KP-202`、`KP-203`。学生答对前两题、答错第三题时，`KP-201` 与 `KP-202` 折叠，`KP-203`（0）和未覆盖的 `KP-204`（0.5，待确认）展开；三题全错时，4 个节点全部展开。

**复盘选题**：

- **P0**：只使用已有数据，不依赖 P1 加练题库。按以下顺序去重选取最多 4 条：① 答错的主线取证题；② 首次答错的检查题；③ 答错或选“不确定 / 不会”的诊断题。同级按本章路径顺序排列。展示对应误区标签的误区卡（`label` + `advice`）和该节点预审讲解卡，学生可重做原题。
- P0 若错题只有 1 条，再从当前掌握度最低、且未掌握节点的既有诊断题、检查题中补 1 条，组成 2 条；没有错题但存在未掌握节点时，按当前掌握度从低到高取该范围既有题目 2 条；若全部已掌握且没有错题，只显示完成提示，可直接进入报告。
- **P1**：在上述错题回放与误区卡之外，优先按误区标签和当前最低掌握度从 12 题加练题库推送 2–4 道不重复的加练题；同标签候选不足时，用未掌握节点或本章其他加练题补足 2 道。无错题且全部已掌握时，加练仍为可选。
- 复盘随时可跳过，复盘结果不计入主线首次成绩。

## 7. 数据契约（课程包 `course-pack/ai-literacy-2027/`）

### 7.1 文件清单与 ID 规则

| 文件 | 内容 | 引用关系 |
|---|---|---|
| `manifest.json` | 包元信息、章节目录、误区标签表 | 指向其余文件 |
| `chunks.json` | 教材短切片（≤120 字/条） | `graph.node.chunkIds`、`teach-cards.claims.chunkId` |
| `graph.json` | 章节与知识点 DAG | 节点 `forensicIds` 指向 `forensics` |
| `diagnostic.json` | 诊断题（每章 3 题）与本地理由关键词映射 | `nodeIds`、`misconceptionTag`、`keywordMappings` |
| `teach-cards.json` | 预审讲解卡（每节点 1 张） | `nodeId`、`chunkId` |
| `forensics.json` | 主线 6 题 + 加练 12 题，证据内嵌 | 与 `graph.node.forensicIds` 互引 |
| `prepost.json` | 前后测各 8 题（P1；P0 可省略） | `pairId` 配对 |

ID 规则：节点 `KP-<章节号><两位序号>`（如 `KP-202`）；切片 `CK-<节点序号>-<两位序号>`（如 `CK-202-01`）；诊断 `D<章>-<两位序号>`；主线 `F<章>-<两位序号>`；加练 `A<章>-<两位序号>`；前后测 `PRE-01` / `POST-01`，配对 `P-01`；证据 `<题目ID>-E<n>`（如 `F2-01-E1`）；误区标签 `M-<两位序号>`。所有 ID 全局唯一，引用只写 ID，不复制文本。

### 7.2 `manifest.json`

```json
{
  "schemaVersion": "1.0",
  "packId": "ai-literacy-2027",
  "packVersion": "0.3.0",
  "title": "人工智能通识（高教社新文科版）",
  "textbook": {
    "title": "人工智能通识教程（新文科版）",
    "publisher": "高等教育出版社",
    "edition": "以本校实际使用版次为准",
    "chapters": ["ch2", "ch7"]
  },
  "files": {
    "chunks": "chunks.json",
    "graph": "graph.json",
    "diagnostic": "diagnostic.json",
    "teachCards": "teach-cards.json",
    "forensics": "forensics.json",
    "prepost": "prepost.json"
  },
  "misconceptionTags": [
    { "id": "M-01", "label": "混淆“无法判断”与“不支持”", "advice": "证据与论断直接冲突选不支持；证据不冲突但信息不足选无法判断" },
    { "id": "M-02", "label": "看到规范引文格式就默认文献真实存在（未查目录）", "advice": "先核对作者、标题、年份是否真实存在" },
    { "id": "M-03", "label": "忽略关键数字、比例或样本量核对", "advice": "逐项比对数字、口径与统计对象" },
    { "id": "M-04", "label": "混淆上下文学习（ICL）与模型参数微调", "advice": "ICL 不改参数，只把示例放进上下文" },
    { "id": "M-05", "label": "把 AI 生成内容直接当作教材权威结论", "advice": "先看原文出处，再决定是否采信" },
    { "id": "M-06", "label": "忽略原文的适用条件、对象或范围限定", "advice": "核对结论的前提、对象与范围是否与原文一致" }
  ],
  "updatedAt": "2027-01-20"
}
```

### 7.3 `chunks.json`

```json
{
  "schemaVersion": "1.0",
  "chunks": [
    {
      "id": "CK-202-01",
      "chapterId": "ch2",
      "chapter": "第2章",
      "section": "2.3",
      "page": 37,
      "text": "（教材原文短摘录，≤120 字，仅保留与考点直接相关的 1–2 句，待内容组填充）"
    }
  ]
}
```

约束：`text` ≤120 字；`page` 与主教材版次绑定，换版必须复核；只做短句引用，不复制整节、习题与图表；来源与版权写进 `SOURCES.md`。

### 7.4 `graph.json`

```json
{
  "schemaVersion": "1.0",
  "chapters": [
    {
      "id": "ch2",
      "title": "第2章 人工智能时代的学习方法",
      "nodeIds": ["KP-201", "KP-202", "KP-203", "KP-204"]
    }
  ],
  "nodes": [
    {
      "id": "KP-202",
      "chapterId": "ch2",
      "title": "模型幻觉：定义、表现、成因与高风险场景",
      "section": "2.3",
      "minutes": 2.5,
      "prereqs": ["KP-201"],
      "chunkIds": ["CK-202-01", "CK-202-02"],
      "forensicIds": ["F2-01"]
    }
  ]
}
```

节点规划（10 个）：第 2 章 `KP-201`（2.2 赋能矩阵）→ `KP-202`（2.3 幻觉：原 KP-202 与 KP-203 合并）→ `KP-203`（2.4 批判性思维与学术诚信双红线）→ `KP-204`（2.5 提示工程）；第 7 章 `KP-701`～`KP-706`（7.5 上下文学习、7.5 思维链、7.6 结构化提示、7.7 幻觉机理与缓解、7.7 模型对齐、7.7 安全与负责任使用）。取证题挂接：`F2-01`→`KP-202`、`F2-02`→`KP-203`、`F2-03`→`KP-204`；`F7-01`→`KP-702`、`F7-02`→`KP-704`、`F7-03`→`KP-706`。

### 7.5 `diagnostic.json`

```json
{
  "schemaVersion": "1.0",
  "items": [
    {
      "id": "D2-01",
      "chapterId": "ch2",
      "nodeIds": ["KP-201"],
      "stem": "（题干，待内容组填充）",
      "options": ["选项 A", "选项 B", "选项 C"],
      "answerIndex": 0,
      "misconceptionTag": "M-04",
      "explain": "（解析）"
    }
  ],
  "keywordMappings": [
    {
      "diagnosticId": "D2-01",
      "keywords": ["改模型参数", "重新训练模型"],
      "misconceptionTag": "M-04"
    }
  ]
}
```

前端在 `options` 之后追加“不确定 / 不会”；选中它记 `unknown: true`，按未掌握处理，不计蒙对。每章 3 题。`nodeIds` 必须为非空数组；一道题可覆盖多个节点，同一节点也可被多题覆盖。建议第 2 章三题依次覆盖 `KP-201`、`KP-202`、`KP-203`，第 7 章三题依次覆盖 `KP-701`、`KP-702`、`KP-704`。掌握度计算见 §6.5。

**本地关键词映射**：`keywordMappings` 为数组，可为 `[]`。每项含 `diagnosticId`（指向本文件诊断题）、`keywords`（非空字符串数组，每个关键词去首尾空白后长度 1–20 字）和 `misconceptionTag`（指向 `manifest.misconceptionTags`）。学生提交诊断时，浏览器仅对对应题目的理由做 Unicode NFKC、英文小写转换，再做连续子串匹配；任一关键词命中即把该标签加入本地 `diagnostic.localTags` 并去重，用于本地提示和复盘。理由原文只留在内存，提交后丢弃，不落盘、不上传；关键词匹配可能忽略否定语气，仅作辅助提示。上报的 `diagnostic_submit.tags` 只包含客观题答错或选“不确定”所触发的标签，不包含仅由理由触发的 `localTags`。

### 7.6 `teach-cards.json`

```json
{
  "schemaVersion": "1.0",
  "cards": [
    {
      "nodeId": "KP-202",
      "predict": {
        "stem": "（预测题：贴近生活的直觉判断）",
        "options": ["选项 A", "选项 B"],
        "note": "不评分，只用于激活直觉"
      },
      "claims": [
        {
          "id": "TC-202-1",
          "claim": "（关键结论，≤80 字）",
          "chunkId": "CK-202-01",
          "quote": "（教材原文逐字摘录，10–60 字）"
        },
        {
          "id": "TC-202-2",
          "claim": "（第二条关键结论，≤80 字）",
          "chunkId": "CK-202-02",
          "quote": "（教材原文逐字摘录，10–60 字）"
        }
      ],
      "conflictPhrases": ["AI生成内容无需核对原文"],
      "check": {
        "id": "Q-KP202",
        "stem": "（即时检查题）",
        "options": ["选项 A", "选项 B", "选项 C"],
        "answerIndex": 1,
        "hint": "（答错时的定向提示，不直接给答案）",
        "misconceptionTag": "M-01"
      }
    }
  ]
}
```

约束：每节点恰 1 张卡；模型输出与预审卡的 `claims` 均为 2–4 条；`conflictPhrases` 为必填字符串数组，无已知冲突表述时填 `[]`，每项 4–40 字；每条 `quote` 必须在构建前通过 `core/verifier`（针对 `chunkId` 指向的切片），且 `chunkId` ∈ 该节点 `chunkIds`。

### 7.7 `forensics.json`

```json
{
  "schemaVersion": "1.0",
  "questions": [
    {
      "id": "F2-01",
      "scope": "main",
      "chapterId": "ch2",
      "order": 1,
      "errorType": "fabricated_source",
      "verdict": "unsupported",
      "claim": "（AI 生成的带引文论断）",
      "citation": {
        "authors": "示例作者",
        "year": 2023,
        "title": "《示例标题（教学示例）》",
        "venue": "示例期刊（教学示例）",
        "locator": "第 3 节"
      },
      "evidence": [
        {
          "id": "F2-01-E1",
          "kind": "catalog_search",
          "title": "教学模拟检索目录（非真实数据库）",
          "query": { "fields": "标题 + 作者", "value": "示例标题 / 示例作者" },
          "scope": "教材参考文献库与示例期刊目录",
          "resultCount": 0,
          "text": "按标题与作者检索，0 条匹配记录。"
        },
        {
          "id": "F2-01-E2",
          "kind": "excerpt",
          "title": "（另一真实文献片段）",
          "source": "示例期刊",
          "year": 2022,
          "locator": "摘要",
          "text": "（原文摘录，≤120 字）"
        }
      ],
      "keyEvidenceIds": ["F2-01-E1"],
      "distractorIds": ["F2-01-E2"],
      "explain": "（论断本身的核查结论与理由）",
      "misconceptionTag": "M-02",
      "mnemonic": "（核查口诀，可空）"
    }
  ]
}
```

约束：`scope` 取 `main`（完整包 6 题，每章 3；P0 仅第 2 章 3 题）或 `practice`（完整包 12 题，P1）；`errorType` 与 `verdict` 按 §9.1 固定映射；每条题 3–5 条证据，`keyEvidenceIds` 与 `distractorIds` 互斥且并集覆盖全部证据，K≥1、D≥1；`fabricated_source` 题至少 1 条关键证据为 `catalog_search` 且 `resultCount === 0`；证据 `id` 全局唯一；`text` ≤120 字；题干不得出现答案提示，虚构文献不得使用真实作者与真实期刊名。

**模拟检索卡规则**：所有 `catalog_search` 卡片标题统一为“教学模拟检索目录（非真实数据库）”，样式一致，在证据列表中的位置交错安排。`resultCount` 必须为非负整数。

- `fabricated_source`：本题所有检索卡的 `resultCount` 均为 0，`results` 省略或为 `[]`，且至少一张为零结果关键证据。
- 其他类型（`accurate_citation`、`misattributed_claim`、`numeric_misread`、`insufficient_evidence`）：检索卡可选，若配置则 `resultCount` ≥ 1，并提供 `results` 数组，长度等于 `resultCount`。每条记录含 `authors`、`year`、`title`，其中至少一条与本题 `citation` 的作者、年份、标题一致。文献存在只说明出处可查，不等于论断正确。
- 每个章节的主线题中，`accurate_citation` 题必须配 1 张有结果的检索卡；同章至少再有 1 道非编造文献题配有结果的检索卡（第 2 章用 `misattributed_claim`，第 7 章用 `numeric_misread` 或 `insufficient_evidence`）。这样 P0 第 2 章就同时包含零结果和有结果的检索卡，学生不能凭卡片出现与否判断题型。

有结果的检索卡示例：

```json
{
  "id": "F2-02-E1",
  "kind": "catalog_search",
  "title": "教学模拟检索目录（非真实数据库）",
  "query": { "fields": "标题 + 作者", "value": "示例标题二 / 示例作者乙" },
  "scope": "教材参考文献库与示例期刊目录",
  "resultCount": 1,
  "results": [
    { "authors": "示例作者乙", "year": 2022, "title": "《示例标题二（教学示例）》" }
  ],
  "text": "按标题与作者检索，1 条匹配记录。"
}
```

### 7.8 `prepost.json`

```json
{
  "schemaVersion": "1.0",
  "forms": {
    "pre": [
      {
        "id": "PRE-01",
        "pairId": "P-01",
        "errorType": "fabricated_source",
        "verdict": "unsupported",
        "stem": "（题干，含引文信息）",
        "options": ["支持", "不支持", "无法判断"],
        "answer": "unsupported",
        "explain": "（解析）"
      }
    ],
    "post": []
  }
}
```

约束：前测、后测各 8 题；`pairId` 一一对应且前后测同 `errorType`、不同案例；分布：正确引用 2、编造文献 2、张冠李戴 2、数值误读 1、证据不足 1；只考三选一，不做错因归类。

### 7.9 会话状态与事件

浏览器 `localStorage`（键名 `xz.session.v1`，清空时删除全部 `xz.*`）：

```json
{
  "schemaVersion": "1.0",
  "packId": "ai-literacy-2027",
  "packVersion": "0.3.0",
  "sessionId": "c0f1d8e2-3a4b-4c5d-8e6f-7a8b9c0d1e2f",
  "chapterId": "ch2",
  "mode": "online",
  "state": "S3_STEP_TEACH",
  "startedAt": "2027-01-20T02:10:00.000Z",
  "finishedAt": null,
  "timing": { "S1_DIAGNOSTIC": 120000, "S2_PATH_PLAN": 10000, "S3_STEP_TEACH": 60000, "S4_FORENSICS": 0, "S5_REVIEW": 0 },
  "diagnostic": {
    "answers": [
      { "itemId": "D2-01", "choice": 1, "unknown": false, "tag": "M-04" },
      { "itemId": "D2-02", "choice": 0, "unknown": false, "tag": null },
      { "itemId": "D2-03", "choice": 0, "unknown": false, "tag": null }
    ],
    "mastery": { "KP-201": 0, "KP-202": 1, "KP-203": 1, "KP-204": 0.5 },
    "coveredNodeIds": ["KP-201", "KP-202", "KP-203"],
    "localTags": []
  },
  "mastery": { "KP-201": 0, "KP-202": 1, "KP-203": 1, "KP-204": 0.5 },
  "observedNodeIds": ["KP-201", "KP-202", "KP-203"],
  "path": { "nodeIds": ["KP-201", "KP-202", "KP-203", "KP-204"], "index": 1, "collapsed": ["KP-202", "KP-203"], "skipped": [] },
  "teach": {
    "KP-202": {
      "predictChoice": 0,
      "source": "llm",
      "cached": false,
      "verification": { "total": 3, "passed": 3 },
      "checkAnswer": 1,
      "checkCorrect": true
    }
  },
  "forensics": {
    "F2-01": {
      "selected": ["F2-01-E2"],
      "verdict": "unsupported",
      "result": { "verdictScore": 40, "evidenceScore": 0, "total": 40, "allSelected": false }
    }
  },
  "review": { "questionIds": ["D2-01", "Q-KP204"], "done": false },
  "prepost": { "pre": null, "post": null }
}
```

**存储降级**：初始化及每次读写 `localStorage` 都用 `try/catch` 包裹，初始化时写入并删除一个临时探测键。若 `file://`、隐私模式或浏览器策略导致存储不可用，或运行中出现配额不足（`QuotaExceededError`），当前会话转入内存，学习流程继续。页面顶部显示不阻断操作的常驻提示：“当前浏览器无法保存进度，关闭或刷新页面后进度会丢失，请在关闭前导出 JSON。”并提供“导出 JSON”按钮，用浏览器本地下载当前会话与已生成报告，不发起网络请求。在线与离线模式使用同一存储适配层。机房一键清空同时清除内存会话和可访问的 `xz.*` 存储，再生成新匿名会话；无法清除持久存储时提示用户，不静默声称已清除。

**本地计时**：学生开始诊断（进入 `S1_DIAGNOSTIC`）时写 `startedAt`。浏览器在本地按 `S1_DIAGNOSTIC`～`S5_REVIEW` 累计页面可见期间的有效学习时间，使用 `performance.now()` 计算本次页面内的增量。页面隐藏、关闭或离开时暂停；阶段切换、状态变化、`visibilitychange`、`pagehide` 时保存，并每 5 秒保存一次。每次保存把增量并入 `timing` 累计值，刷新后从已保存的累计值继续，不重置已计入的时间。异常关闭最多丢失约 5 秒。首次进入 `S6_REPORT`（含主动结课）时写 `finishedAt` 并停止计时；再次查看或打印报告不增加用时。在线、离线及内存会话规则相同。

上报事件信封：`{ v: 1, sessionId, packId, packVersion, type, ts, data }`，只允许以下类型与字段（白名单）：

| `type` | `data` 字段 |
|---|---|
| `session_start` | `chapterId`, `mode` |
| `diagnostic_submit` | `correct`, `total`, `unknown`, `tags` |
| `teach_view` | `nodeId`, `source`, `verification{total,passed}`, `ms` |
| `teach_fallback` | `nodeId`, `reason` |
| `teach_check` | `nodeId`, `correct`, `tag` |
| `forensics_submit` | `questionId`, `errorType`, `verdictChoice`, `verdictCorrect`, `k`, `d`, `K`, `D`, `allSelected`, `evidenceScore`, `verdictScore`, `ms` |
| `review_submit` | `questionId`, `correct` |
| `report_view` | `durationMs` |
| `prepost_submit` | `form`, `correct`, `total` |

**事件字段类型与值域**：信封及 `data` 的列出字段全部必填，禁止任何额外字段。`v` 固定为 1；`sessionId` 为 UUID v4；`packId`、`packVersion` 必须与服务端当前课程包一致；`ts` 为 ISO 8601 时间，且不晚于服务端当前时间 5 分钟、不早于 30 天。所有 ID 必须存在于当前课程包及对应对象类型中。布尔值只接受 `true` / `false`；计数值只接受非负整数，不接受字符串形式的数字。

| 字段 | 类型与值域 |
|---|---|
| `chapterId`、`mode` | 当前构建包含的章节；`online` / `offline`（离线单文件实际上不上报） |
| `correct`、`total`、`unknown` | 诊断事件中 `total = 3`，`correct + unknown ≤ 3`；`teach_check`、`review_submit` 的 `correct` 为布尔值；前后测 `total = 8`，`correct ≤ 8` |
| `tags`、`tag` | `tags` 为不重复的已登记误区标签数组，最多 6 个；`tag` 为已登记标签或 `null` |
| `source`、`reason` | `llm` / `preset`；`reason` 取 §8.3 的 `fallbackReason` 枚举或前端离线降级 `OFFLINE`（不含 `null`） |
| `verification` | 仅含 `total`、`passed` 两个整数，`0 ≤ passed ≤ total ≤ 4`；`source=llm` 且非缓存命中时 `total` 为 2–4；缓存命中的上报固定为 `0/0`；`source=preset` 时可为 `0/0`（未调用模型），或保留最后一次模型尝试的计数 |
| `errorType`、`verdictChoice` | §9.1 的五种 `errorType`；`supported` / `unsupported` / `insufficient`，且 `errorType` 与对应题目一致 |
| `verdictCorrect`、`allSelected` | 布尔值 |
| `k`、`d`、`K`、`D` | `1 ≤ K ≤ 4`、`1 ≤ D ≤ 4`、`3 ≤ K + D ≤ 5`，`K/D` 与题目一致，`0 ≤ k ≤ K`、`0 ≤ d ≤ D` |
| `evidenceScore`、`verdictScore` | `evidenceScore` 为 0–60 整数；`verdictScore` 为 0 或 40 |
| `ms`、`durationMs` | 0–86,400,000 的整数（不超过 24 小时） |
| `form` | `pre` / `post` |
| `review_submit.questionId` | 诊断题、检查题、主线取证题或加练题 ID |

禁止出现：姓名、学号、自由文本、IP 原文、设备标识。

### 7.10 构建前校验（`scripts/validate-pack.mjs`）

用法：`node scripts/validate-pack.mjs --stage=p0` 或 `node scripts/validate-pack.mjs --stage=full`。不传参数时默认 `full`；其他参数值直接报错退出。

| 项目 | `--stage=p0` | `--stage=full` |
|---|---|---|
| 校验范围 | 仅第 2 章 `KP-201`～`KP-204`，共 4 个节点 | 第 2、7 章，共 10 个节点 |
| 诊断题、预审卡 | 3 道诊断题、4 张预审卡 | 6 道诊断题、10 张预审卡 |
| 主线取证 | 3 题 | 6 题 |
| 加练题库 | 不要求；已有加练题不纳入 P0 产物 | 12 题 |
| `prepost.json` | 可省略；`manifest.files.prepost` 可省略或为 `null` | 必须存在，前后测各 8 题 |

P0 模式下，`manifest.textbook.chapters` 必须包含 `ch2`，可同时列出 `ch7`；只校验并构建第 2 章数据，忽略第 7 章内容。第 2 章节点的前置依赖和引用不得指向第 7 章或加练题。P0 课程包可以只提供 6 个文件；完整课程包提供 7 个文件。范围内任一规则不通过即非 0 退出，阻断构建：

1. `manifest` schema、语义化 `packVersion` 合法；当前阶段所需的 `files` 指向的文件均存在；
2. 所有纳入校验的 ID 唯一且符合前缀规则；`misconceptionTag` 均在 `manifest.misconceptionTags` 中登记；
3. `graph` 为合法 DAG（无环、`prereqs` 存在）；每章 4–6 个节点，且节点集合与当前阶段要求一致；`chunkIds` 非空且存在；`forensicIds` 指向 `scope=main` 的题；
4. `chunks`：`text` ≤120 字、`page` 为正整数、`section` 非空；
5. `teach-cards`：每节点恰 1 张；`claims` 2–4 条（模型输出同为 2–4 条）；`quote` 10–60 字且经 `core/verifier` 对该节点切片校验通过；`chunkId` 属于该节点白名单；`conflictPhrases` 符合 §7.6；
6. `diagnostic`：每章 3 题；`answerIndex` 合法；`nodeIds` 非空、属于本章且存在；`keywordMappings` 为数组，引用的 `diagnosticId` 与误区标签存在，`keywords` 符合 §7.5；
7. `forensics`：主线**每章 3 题：正确引用 1 题 + 本章指定的 2 类错因各 1 题**。第 2 章为正确引用、编造文献、张冠李戴；第 7 章为正确引用、数值误读、证据不足。`p0` 校验第 2 章 3 题；`full` 校验主线共 6 题，以及加练 12 题（正确引用 2、其余四类各 2–3 且合计 12）。`errorType` 与 `verdict` 映射正确；每题 3–5 条证据、K≥1、D≥1、`keyEvidenceIds` 与 `distractorIds` 互斥且并集等于证据全集；证据 `id` 全局唯一。模拟检索卡标题合规，`resultCount` 为非负整数：`fabricated_source` 题含 `resultCount === 0` 的关键 `catalog_search` 证据，且该题检索卡全部为零结果（`results` 省略或为 `[]`）；其他类型检索卡 `resultCount > 0`，`results` 数量等于 `resultCount`，且至少一条的 `authors`、`year`、`title` 均与本题 `citation` 一致。每章主线的正确引用题，以及至少 1 道其他非编造文献题，都必须含有结果的检索卡（§7.7）；
8. `prepost`：`full` 模式前后测各 8 题；`pairId` 一一配对且同 `errorType`；`answer` 与 `verdict` 一致且与 `errorType` 匹配。`p0` 模式跳过此项；
9. 当前阶段纳入的全部题目通过校验；无空字段、无 `TODO` / 占位符残留（§7.5～§7.7 明确允许的空数组、`mnemonic` 可空字符串除外）；
10. 输出统计：校验阶段、题量、引用字数总量、每节点引用条数（超阈值给 warning）。

## 8. 接口契约

### 8.1 总则

- JSON UTF-8；成功返回 `200`；错误统一为 `{ "error": { "code": "...", "message": "中文提示", "retryable": true } }`。
- 错误码：`E_BAD_REQUEST`、`E_PACK_MISMATCH`、`E_NOT_FOUND`、`E_FORBIDDEN`、`E_RATE_LIMIT`、`E_QUOTA`、`E_LLM_TIMEOUT`、`E_LLM_BAD_OUTPUT`、`E_LLM_UNAVAILABLE`、`E_INTERNAL`。前端除 `E_BAD_REQUEST` 外一律降级到预审卡并提示离线可用。

### 8.2 `GET /api/health`

响应：`{ "ok": true, "packId": "ai-literacy-2027", "packVersion": "0.3.0", "model": "deepseek-chat", "quota": { "limit": 300, "used": 42 } }`。

### 8.3 `POST /api/teach`

请求：`{ "sessionId": "c0f1d8e2-3a4b-4c5d-8e6f-7a8b9c0d1e2f", "packId": "ai-literacy-2027", "packVersion": "0.3.0", "nodeId": "KP-202" }`。四个字段均必填；`sessionId` 必须为 UUID v4，仅用于限流，服务端不保存学习会话；缺失或格式错误返回 `400 E_BAD_REQUEST`。请求不含学生作答、理由与任何身份信息，响应为节点级标准讲解。`packVersion` 不一致返回 `409 E_PACK_MISMATCH`。

响应（`TeachCard`）：

```json
{
  "nodeId": "KP-202",
  "source": "llm",
  "model": "deepseek-chat",
  "elapsedMs": 3140,
  "cached": false,
  "claims": [
    {
      "claim": "……",
      "quote": "……",
      "chunkId": "CK-202-01",
      "chapter": "第2章",
      "page": 37,
      "status": "verified",
      "reason": null
    },
    {
      "claim": "……",
      "quote": "……",
      "chunkId": "CK-202-02",
      "chapter": "第2章",
      "page": 38,
      "status": "verified",
      "reason": null
    }
  ],
  "verification": { "total": 2, "passed": 2 },
  "fallbackReason": null
}
```

- 返回的展示条目 `status` 均为 `verified`，`reason` 为 `null`。模型原始条目的内部失败原因：`NOT_IN_CHUNK` | `CHUNK_NOT_ALLOWED` | `TOO_SHORT` | `MISSING_FIELDS` | `CONSISTENCY_FAILED`；这些条目不出现在响应中。响应 `claims` 固定为 2–4 条。
- 因引用或一致性校验失败而切换预审卡时，响应为 `source: "preset"`、`fallbackReason: "VERIFICATION_FAILED"` 或 `ZERO_VERIFIED`，`claims` 全部来自预审卡，保留原模型的 `verification` 计数；前端显示“未通过引用校验，已切换预审内容”。
- 服务端兜底返回时：`source: "preset"`、`model: null`、`cached: false`、`fallbackReason`：`TIMEOUT` | `BAD_OUTPUT` | `ZERO_VERIFIED` | `VERIFICATION_FAILED` | `NO_KEY` | `QUOTA` | `RATE_LIMIT` | `CONCURRENCY` | `UNAVAILABLE`。前端离线降级另用 `OFFLINE`。预审卡内容已通过校验，含 `chunkId/chapter/page`。
- 缓存命中时 `cached: true`；响应保留原生成结果的 `verification` 计数，上报事件时缓存命中的 `teach_view.verification` 固定记为 `{ "total": 0, "passed": 0 }`，避免重复统计同一次模型调用。

### 8.4 `POST /api/events`

请求：`{ "events": [信封 1..20 条] }`；响应：`{ "accepted": 5 }`。逐条按 §7.9 白名单、类型和值域校验，不合法整批 `400 E_BAD_REQUEST`。

- **大小与数量**：每条序列化 JSONL 记录（含末尾换行）的 UTF-8 字节数 **≤ 4096 字节（4 KB）**；请求体 ≤ 96 KB，超限返回 `413`，错误码 `E_BAD_REQUEST`。每个 `sessionId` 在事件 30 天保留期内最多接收 300 条；超过则整批不写入，返回 `429 E_RATE_LIMIT`。服务启动时扫描保留期内的事件文件恢复各会话计数与当日事件计数。每日全部事件最多 50,000 条，达到上限同样返回 `429 E_RATE_LIMIT`。
- **限流**：按 `sessionId` 限制 30 次请求/分钟；同一 IP 另设 600 次请求/分钟的宽松上限，适应机房共享出口。批次中的多个 `sessionId` 分别计数。
- **串行写入**：追加写入 `EVENT_DIR/events-YYYYMMDD.jsonl`，保留 30 天。单进程使用一个内存串行 Promise 队列，按提交顺序整批写入；会话上限和日上限在队列内再次检查。队列最多 100 个批次，满时返回 `503 E_INTERNAL`（`retryable: true`）。服务仅以单实例运行。
- **磁盘错误**：写入前记录目标文件长度。若磁盘已满（`ENOSPC`）、无写入权限（`EACCES` / `EPERM`）或发生部分写入，尝试将文件截回写入前长度，不增加会话计数，并返回 `503 E_INTERNAL`（`retryable: true`）。回滚也失败时暂停后续事件写入并记录一次不含事件内容的错误，重启检查文件后恢复。日志只记录错误类型，不记录 IP 或个人信息。前端收到 `400` 时丢弃该批事件；收到网络错误、`429`、`503` 时将事件保留在当前本地会话，停止自动连续重试，主流程继续。

### 8.5 `GET /api/dashboard?packId=&packVersion=`

请求头必须携带 `X-Teacher-Code: <TEACHER_CODE>`。教师口令只通过请求头传递，前端仅保存在内存中；生产环境必须使用 HTTPS。跨域部署时，CORS 预检须对 `CORS_ORIGINS` 中的来源放行 `X-Teacher-Code`。服务端对收到的口令与配置值分别计算 SHA-256 后做常量时间比较。缺少请求头、口令错误或未配置 `TEACHER_CODE`，均返回 `403 E_FORBIDDEN`；URL 中若出现 `code` 参数，返回 `400 E_BAD_REQUEST`，且不读取该值作为口令。

**防暴力尝试**：同一 IP 在 15 分钟窗口内失败累计达 5 次后，锁定 15 分钟（认证成功不清零窗口计数，窗口到期后重新计数）；全局 15 分钟内累计失败 30 次时，暂停看板认证 15 分钟，防止更换 IP 猜测口令。锁定期内即使口令正确也返回 `429 E_RATE_LIMIT`，并带 `Retry-After`。计数仅存于服务端内存。

响应（示例）：

```json
{
  "packId": "ai-literacy-2027",
  "packVersion": "0.3.0",
  "generatedAt": "2027-02-20T08:00:00.000Z",
  "sessions": { "started": 18, "completed": 15 },
  "avgDurationMin": 17.4,
  "misconceptions": [
    { "id": "M-02", "label": "看到规范引文格式就默认文献真实存在", "count": 9, "sessions": 7 }
  ],
  "questions": [
    { "id": "F2-01", "attempts": 15, "verdictCorrect": 9, "evidenceAvg": 38.2, "allSelected": 2 }
  ],
  "verification": { "total": 42, "passed": 36, "passRate": 0.857, "fallbacks": 3 },
  "prepost": { "pre": { "n": 15, "mean": 0.53 }, "post": { "n": 15, "mean": 0.79 } }
}
```

规则：按 `sessionId` 去重计数；`n<5` 时百分比一律返回 `null`（只给计数）；CSV 由前端由该 JSON 生成；看板页面提供“隐藏答案”开关（隐藏正确判断与解析）。

### 8.6 限流与配额

| 项 | 默认 | 超限行为 |
|---|---|---|
| `/api/teach` 每匿名 `sessionId` | 6 次/分钟，60 次/小时 | 返回预审卡，`fallbackReason: "RATE_LIMIT"` |
| `/api/teach` 每 IP 防滥用上限 | 120 次/分钟 | 返回预审卡，`fallbackReason: "RATE_LIMIT"` |
| `/api/teach` 全局日配额 | `DAILY_LLM_QUOTA=300` 次/天 | 返回预审卡，`fallbackReason: "QUOTA"` |
| `/api/teach` 全局并发 | 4 个模型生成任务 | 第 5 个不排队，立即返回预审卡，`fallbackReason: "CONCURRENCY"` |
| `/api/events` 每匿名 `sessionId` | 30 次请求/分钟；累计 300 条事件 | `429 E_RATE_LIMIT` |
| `/api/events` 每 IP 防滥用上限 | 600 次请求/分钟 | `429 E_RATE_LIMIT` |
| `/api/dashboard` | 同一 IP 15 分钟内失败 5 次锁定 15 分钟；全局 15 分钟内失败 30 次暂停 15 分钟 | `429 E_RATE_LIMIT` |
| 未配置密钥 | — | 直接返回预审卡（`NO_KEY`） |

- 限流计数使用进程内滑动窗口，过期窗口定期清理；IP 仅保留在内存计数器中，不写入事件或日志。匿名 `sessionId` 不是身份凭证，因此同时受宽松的 IP 上限、全局并发和日配额约束。
- **日配额持久化**：按 `Asia/Shanghai` 自然日计数，保存在 `EVENT_DIR/llm-quota.json`，内容为 `{ "date": "YYYY-MM-DD", "used": 42 }`。每次实际调用模型前，先在进程内串行完成“读当前值 → 加 1 → 写回”，并通过临时文件加原子重命名落盘；重试也计入。缓存命中和合并到同一进行中任务的请求不重复计数。服务重启后读取该文件继续计数；跨日后首次调用重置为 0。首次部署文件不存在时从 0 开始；文件损坏或无法写入时不调用模型，返回预审卡（`UNAVAILABLE`）。此文件与事件目录一样不提交到 Git。
- **并发释放**：模型成功、失败或超时后都在 `finally` 中释放并发名额；同一请求的重试沿用原名额。客户端超时断开但服务端模型调用尚未结束时，仍占用名额直到该调用结束。
- **反向代理**：Fastify `trustProxy` 由 `TRUST_PROXY` 配置，默认 `false`，直接使用连接地址，忽略客户端伪造的转发头。部署在 Nginx 等反向代理后，将 `TRUST_PROXY` 设为代理服务器的准确 IP 或 CIDR（同机如 `127.0.0.1`），代理覆盖或正确追加 `X-Forwarded-For`，并限制 API 端口只能由代理访问。禁止直接设置 `trustProxy: true`。未正确配置时，全班可能被识别为同一个代理 IP。

## 9. 评分、反馈与报告口径

### 9.1 错因与判定映射

| `errorType` | 中文 | 唯一 `verdict` | 互斥口径 | 必备证据形态 |
|---|---|---|---|---|
| `accurate_citation` | 正确引用 | `supported`（支持） | 文献真实存在，观点、对象、条件与数值均与原文一致 | 原文关键片段 |
| `fabricated_source` | 编造文献 | `unsupported`（不支持） | 按作者、标题、年份检索不存在 | 关键证据为 `resultCount = 0` 的 `catalog_search` 检索卡 |
| `numeric_misread` | 数值误读 | `unsupported` | 文献真实且主题一致，但数字、比例、样本量或量级与原文冲突 | 原文片段（真实数值） |
| `misattributed_claim` | 张冠李戴 | `unsupported` | 文献真实，但观点、因果方向或适用主体与论断不符 | 原文片段（真实主张） |
| `insufficient_evidence` | 证据不足 | `insufficient`（无法判断） | 文献真实且未直接矛盾，但缺支撑必要条件 | 原文片段（仅覆盖部分前提） |

互斥优先级（出题与审题）：`编造文献` > `数值误读` > `张冠李戴` > `证据不足` > `正确引用`。反馈页固定展示口诀：**“证据与论断直接打架选【不支持】；证据没打架但信息不够下结论选【无法判断】。”**

### 9.2 单题计分

满分 100 = 判断分 40 + 证据分 60。

- 判断分：`verdictChoice === verdict ? 40 : 0`。
- 证据分：`P_d = max(25, ceil(60 / D))`；`raw = clamp(round(60 × k / K − d × P_d), 0, 60)`。
- **全选惩罚**：`k + d === K + D` 时证据分直接为 0。
- **判断错截断**：`verdictCorrect === false` 时最终证据分 `= min(raw, 30)`。
- `total = verdictScore + evidenceScore`。

| 作答（K=2, D=2, P_d=30） | k | d | 判定 | 原始证据分 | 最终证据分 | 判断分 | 总分 |
|---|---|---|---|---|---|---|---|
| 精准选出全部关键证据 | 2 | 0 | 对 | 60 | 60 | 40 | 100 |
| 选全关键证据但误选 1 条干扰项 | 2 | 1 | 对 | 30 | 30 | 40 | 70 |
| 漏选 1 条关键证据、无干扰项 | 1 | 0 | 对 | 30 | 30 | 40 | 70 |
| 漏选 1 条关键证据 + 误选 1 条干扰项 | 1 | 1 | 对 | 0 | 0 | 40 | 40 |
| 4 条全选 | 2 | 2 | 对 | 0（全选惩罚） | 0 | 40 | 40 |
| 证据选全但判断错 | 2 | 0 | 错 | 60 | **30**（截断） | 0 | **30** |

边界说明：`D` 越小单条干扰项扣分越重（`D=1` 时 `P_d=60`，误选即归零），这是“干扰项越少越不能乱选”的设计意图；全部 K、D 组合边界由单测穷举。

### 9.3 双层反馈

- **模块 A（论断本身，不随作答变化）**：`【本条论断属于：{label}】` + `explain` + 关键证据高亮 + 模拟检索卡（若有）。
- **模块 B（你的作答诊断）**：按优先级生成：

| 优先级 | 条件 | 主句（示例） |
|---|---|---|
| 1 | `allSelected` | 你选入了全部证据，系统无法确认你找到了关键依据，本题证据分计为 0 分。 |
| 2 | `!verdictCorrect` | 本题判错了：该论断{属于 X}，你选择了【Y】，建议回看高亮原文/检索卡核对。 |
| 3 | `verdictCorrect && (漏选或误选)` | 结论方向正确，但证据定位有偏差：漏选关键证据 [..]，误选干扰项 [..]。 |
| 4 | 全对 | 判断准确，且精准锁定了全部关键证据。 |

模块 B 在优先级 2 之后可追加一句“证据定位偏差”说明（若同时有漏选/误选）；`allSelected` 时主句固定为优先级 1，可追加判错说明。测试断言：`!verdictCorrect || evidenceScore < 60` 时，输出不得包含“核对到位”“全部正确”等正向通关文案。

### 9.4 个人报告口径

- 总用时 = 本地会话 `timing` 中诊断、路径规划、教学、取证、复盘各阶段累计时长之和（§7.9），不依赖上报事件；在线与离线一致。`finishedAt` 与 `startedAt` 记录起止时刻，仅供查阅。教师看板的 `avgDurationMin` 使用 `report_view.durationMs`，同一 `sessionId` 取首次上报值。路径完成度 = 已完成主线节点（含已跳过讲解的折叠节点）/ 路径节点数。
- 按 5 类 `errorType` 统计 `{n, verdictCorrect}`：`n < 5` 只显示“答对 x / n 题”，不显示百分比；`n ≥ 5` 显示“xx%（x/n 题）”。
- 误区标签：列出触发的标签、次数与 `advice`；列出对应错题的封面（题号 + 一句原因）。
- 在线讲解统计：统计实际模型尝试（含失败降级）的 `verified / total` 与降级次数，缓存命中单列次数、不重复计入 `verified / total`；模型 `unverified` 条目仅计入拦截统计，其内容不展示、不进入“复习依据”。
- “薄弱类型”：`n ≥ 2` 且判断正确率最低者，并列时取证据命中率更低者；报告支持打印样式（A4 纵向），不提交任何个人信息。

## 10. 目录结构（代码落地后的目标结构）

```text
xunzheng-xueban/
├─ README.md
├─ docs/
│  ├─ prd.md
│  ├─ architecture.md
│  ├─ tech-stack.md
│  ├─ evaluation.md
│  └─ glossary.md
├─ core/                          # 同构纯函数（无 DOM、无 IO、无框架）
│  ├─ stateMachine.js
│  ├─ planner.js
│  ├─ scoring.js
│  ├─ feedback.js
│  ├─ verifier.js
│  ├─ report.js
│  ├─ index.js
│  └─ tests/                      # core 单元测试
├─ app/                           # 前端 Vue 3 + Vite
│  ├─ index.html
│  ├─ src/
│  │  ├─ main.js
│  │  ├─ views/                   # Home Diagnostic Path Teach Forensics Review Report Dashboard
│  │  ├─ components/
│  │  ├─ store/session.js
│  │  └─ providers/               # teacher.js events.js
│  └─ tests/
├─ server/                        # Fastify 5.x API（Node 20）
│  ├─ src/
│  │  ├─ index.js
│  │  ├─ teach.js
│  │  ├─ llm.js
│  │  ├─ events.js
│  │  ├─ dashboard.js
│  │  └─ prompts/teach.system.md
│  └─ tests/
├─ course-pack/ai-literacy-2027/  # manifest / chunks / graph / diagnostic / teach-cards / forensics / prepost
├─ SOURCES.md                     # 教材切片与素材来源、版权状态
├─ scripts/
│  ├─ validate-pack.mjs
│  ├─ build-offline.mjs
│  └─ check-build-secrets.mjs
├─ data/                          # 运行时事件日志与日配额（.gitignore）
├─ evaluation/                    # 可选：评测数据脱敏后归档与统计脚本（Q-E05）
├─ package.json
├─ .env.example
└─ .gitignore
```

> 当前仓库只含 `README.md` 与 `docs/`；W1 起按此结构落代码，不新增无关目录。

## 11. 部署与运行说明

### 11.1 环境与命令

Node 20 LTS、npm 10+；桌面端 Chrome / Edge 近两年版本，手机端 Chrome / Safari。代码落地后：

```bash
npm install
npm run validate        # 完整课程包校验（默认 full，构建前置）
npm run validate:p0     # 仅校验第 2 章：validate-pack.mjs --stage=p0
npm run validate:full   # 完整校验：validate-pack.mjs --stage=full
npm run server          # 启动 API（默认 8787）
npm run dev             # 前端开发服务器 + 本地 API
npm test                # Vitest：core/tests/、app/tests/、server/tests/
npm run build           # 完整静态站点 → dist/
npm run build:offline   # 完整离线单文件 → dist-offline/xunzheng-xueban.html
npm run build:p0        # P0 静态站点 → dist/
npm run build:offline:p0 # P0 离线单文件 → dist-offline/xunzheng-xueban.html
```

P0 发布顺序为 `npm run validate:p0 && npm test && npm run build:p0 && npm run build:offline:p0`。每个构建命令执行前都自动运行对应阶段的课程包校验；P0 产物只包含第 2 章、其 4 张预审卡、3 道诊断题和 3 道主线取证题。服务端启动时设置 `PACK_STAGE=p0` 或 `full`，加载与前端一致的阶段数据。

**离线单文件构建要求**：`scripts/build-offline.mjs` 将前端及其全部依赖打包成一个 IIFE，以普通内联 `<script>...</script>` 放在 `</body>` 前，不使用 `<script type="module">`、外部脚本、动态 `import()` 或模块预加载。CSS 与课程数据也全部内联；内联内容中的 `</script` 必须安全转义。构建结束时检查产物格式，发现模块脚本或外部资源即失败。源码内部继续使用 ESM，只有离线产物改为经典脚本，从而支持双击 `file://` 打开。Vite 的 `localhost` 开发服务器只能用于开发调试，不能代替离线冒烟。

**构建产物密钥检查**：禁止将 API Key、教师口令或其他服务端私密配置放入 `VITE_` 前缀变量，因为这类变量会进入浏览器包。`VITE_` 只允许放公开配置，例如前端 API 地址 `VITE_API_BASE_URL`；`LLM_API_KEY`、`TEACHER_CODE` 等仅由服务端读取。每次 `build` 与 `build:offline`（含 P0）结束后自动运行 `scripts/check-build-secrets.mjs`，扫描 `dist/` 和 `dist-offline/` 中全部文件（含离线 HTML 和 source map）：匹配当前环境中非空的服务端密钥实际值、服务端私密变量名、私钥头及常见密钥格式，并确认没有 `.env` 文件。前端构建不生成公开 source map。发现疑似泄漏即以非 0 退出并阻断发布，日志只输出文件名和规则名，不输出密钥值。CI 即使未提供真实密钥，也必须执行格式扫描；注入测试用假密钥验证扫描能拦截。

### 11.2 环境变量（`.env.example`）

| 变量 | 默认 | 说明 |
|---|---|---|
| `PORT` | `8787` | API 端口 |
| `LLM_BASE_URL` | — | 国产模型 OpenAI 兼容端点 |
| `LLM_API_KEY` | — | 服务端托管，缺失时一律返回预审卡 |
| `LLM_MODEL` | — | 模型名 |
| `LLM_TIMEOUT_MS` | `12000` | 单次调用超时；重试 1 次 |
| `DAILY_LLM_QUOTA` | `300` | 全局日调用上限；按北京时间自然日持久化，重启不清零（§8.6） |
| `TEACHER_CODE` | — | 看板口令，未设置时 `/api/dashboard` 一律 403 |
| `CORS_ORIGINS` | — | 允许的静态站来源，逗号分隔 |
| `EVENT_DIR` | `./data` | 事件日志与 `llm-quota.json` 日配额目录，须可写且持久化 |
| `TRUST_PROXY` | 空（`false`） | 可信反向代理 IP / CIDR，逗号分隔；直连时保持关闭 |
| `PACK_STAGE` | `full` | 服务端加载的课程包阶段：`p0` 或 `full` |
| `VITE_API_BASE_URL` | 空（同源） | 可选公开配置，仅填写前端可访问的 API 地址，不得包含凭据 |

### 11.3 部署形态

| 形态 | 用途 | 要点 |
|---|---|---|
| 在线演示 | 课堂、答辩、试用 | 前端 `dist/` 放静态托管（校内静态托管优先，GitHub Pages 作备选）；API 部署在校内服务器或国内云主机（Node 直跑或 Docker），反向代理 HTTPS；`CORS_ORIGINS` 填静态站来源；模型选国内可直连的白名单厂商 |
| 离线单文件 | 断网教室、U 盘、答辩兜底 | `build:offline` 内联 IIFE 经典脚本、CSS/JSON，双击打开即用；不发起任何网络请求；交付前断网并通过 `file://` 双击冒烟；`localStorage` 不可用时使用内存会话并提示导出 JSON |
| 机房 | 学生机上机 | 打开静态站即可；首页与顶栏提供“机房一键清空”，清除全部 `xz.*` 并生成新匿名会话 |

完整版发布前固定顺序：`npm run validate && npm test && npm run build && npm run build:offline`（P0 使用上列 P0 命令），再直接双击离线 HTML，通过 `file://` 做断网冒烟与 1280×720 投屏检查。

### 11.4 4C 提交目录对照（2026 版提交要求，2027 版发布后复核）

```text
<作品编号>-参赛总文件夹/
├─ <作品编号>-01作品与答辩材料/
├─ <作品编号>-02素材与源码/
├─ <作品编号>-03设计与开发文档/
└─ <作品编号>-04作品演示视频/
```

| 目录 | 内容 | 硬指标 |
|---|---|---|
| 01 作品与答辩材料 | 微课视频；在线网址/二维码 + 离线演示包；答辩 PPT 与 PDF；答辩视频 | 微课 300–600 秒、1280×720 或 1920×1080、MP4/WMV、≤500 MB；答辩视频 ≤10 分钟、≤500 MB |
| 02 素材与源码 | `core/`、`app/`、`server/`、`scripts/`（各模块测试随 `core/tests/`、`app/tests/`、`server/tests/` 一并提交）、`course-pack/`、`SOURCES.md`，打包为 `<作品编号>-素材源码.zip` | 超过 10 个文件须压缩；总量 ≤1 GB（建议 ≤500 MB） |
| 03 设计与开发文档 | 作品信息概要表 PDF；AI 工具使用说明 PDF + 佐证；7 项教学文档 PDF（教学目标、教学设计、教学素材/课件、教材对应关系说明、练习测试、学生反馈、教师点评与反思）；试用评测报告 | 全体签名；简介与创新描述各 ≤100 字；分工百分比；AI 使用记录含系统运行时模型调用 |
| 04 作品演示视频 | 实机录屏：诊断 → 路径 → 带出处教学与引用校验失败后切换预审卡 → 取证 → 报告 → 看板 → 离线切换 | MP4、≤10 分钟、建议 ≤1080p、≤500 MB |

每个目录必须有 `readme.txt`；同一文件只出现一次；对外统一按“虚拟仿真实验（教学案例）+ 微课 + 教学文档”呈现。

## 12. 测试与验收

| 层 | 范围 | 通过标准 |
|---|---|---|
| 单元测试（Vitest） | `core/tests/`：状态迁移与非法动作、掌握度计算与关键词映射、规划（DAG、必选闭包、长度 4–5、不同诊断结果产生不同折叠路径、取证题均可到达）、计分（K=1..4、D=1..4 且 3≤K+D≤5 的合法组合边界、全选、判断错截断）、反馈优先级与禁词断言、P0/P1 复盘选题、校验器（归一化、正负样本、一致性检查）、报告（`n<5` 规则、由 `timing` 求和总用时）；`app/tests/`：存储不可用时降级内存、本地计时（页面隐藏暂停、刷新后从累计值续计）；`server/tests/`：`/api/teach` 用假模型测 schema 校验、缓存、限流、并发、配额重启恢复、重试、降级，`/api/events` 白名单、值域、串行写入与磁盘错误，`/api/dashboard` 聚合与请求头鉴权 | 全部通过 |
| 课程包校验 | `validate-pack.mjs`（§7.10）：仅第 2 章课程包通过 `--stage=p0`；同一包 `--stage=full` 应失败；完整包通过 `full` | 0 error |
| 校验器专项 | 30 条注入集：15 条合法变体（标点、空白、全半角、大小写）+ 15 条伪造（改数字，含 `1.5` 改为 `15`、`15` 改为 `1.5`、`3/4` 改为 `34`、`2026-03` 改为 `202603`、`-3` 改为 `3`，改否定、拼接两句、跨节点切片、编造）；另测真实引用配错误结论时的一致性检查与预审卡回退；构建期预审卡全部校验 | 伪造拦截 100%；合法变体 15/15 通过；失败的模型内容不返回前端 |
| 离线冒烟 | 必须在断网状态下直接双击离线 HTML，以 `file://` 打开，不能只测 `localhost`。10 项：断网打开、第 2 章全流程、刷新续做、清空、打印预览、无网络请求、1280×720 无横向滚动、360px 可完成取证、校验失败切换预审内容、降级提示；另加 1 项：模拟 `localStorage` 不可用，内存会话可完成全流程并导出 JSON | 全部通过 |
| 工程门槛 | 对应阶段 `validate` → `test` → `build` → `build:offline`，构建后自动扫描 `dist/` 与 `dist-offline/` 密钥 | 全绿 |
| LLM 门禁 | 第 2 章 10–15 题实测一次通过率、单次耗时 | verified ≥70%、p50 ≤8 s；否则主线默认预审卡，模型仅作可选增强 |
| 教学验收 | 15–20 人试用（非计算机 ≥5 人），平行前后测 | 后测较前测提升 ≥20 个百分点；三类错误识别率各 ≥60%；完成率 ≥80%；用时 15–20 分钟；满意度 ≥4.0/5 |
| 内容验收 | 34 题 + 10 张预审卡 + 教材切片 | 出题 → 队内交叉复核 → 1–2 位教师终审并留痕，通过率 100% |

> 试用为小样本便利抽样、无对照组，报告须写“在本组试用学生中观察到……”，不作普遍因果表述。

## 13. 风险与应对

| 风险 | 观察信号 | 应对 |
|---|---|---|
| 模型引用通过率低 | W1 压测 verified <70% | 主线默认预审卡，模型只做可选增强；不把课堂押在 API 上 |
| P0 延期 | W3 末离线闭环仍未打通 | 按顺序砍 P1：加练 12→8、看板只留核心聚合、前后测改外部问卷；不砍 P0 |
| 内容写不完 | W4 末主线题 <6 | 加练缩到 8、题量降至 30；A/B 分担出题 |
| 教材版权 / 换版 | 指导教师反馈或教材改版 | 短摘录（≤120 字）、注明出处与版权；换版只改课程包并重跑 `validate` |
| 在线托管或 API 不稳定 | 429 / 超时 / 5xx | 自动降级预审卡；答辩带离线单文件与录屏双备份 |
| 看板数据被刷或泄露 | 异常事件量 | 限流、字段白名单、`teacherCode`、只返回聚合、`n<5` 不出百分比、30 天清理 |
| 4C 类别口径变化 | 2027 规程发布 | C 在 48 小时内核对大类/小类名称与作品形式，同步改提交口径 |
| 试用人数不足 | 招募 <10 人 | 指导教师协调选修班；报告如实披露样本局限 |
| 答案在前端可见影响前后测 | 后测异常高分 | 教师监督下完成；报告声明局限；严格测量需求放 P2 服务端判分 |
| 中期与开发撞车 | 1-24 前无成品 | M1 只承诺第 2 章离线闭环；其余 P1 不进中期验收 |

## 14. 待评审问题

| 编号 | 问题 | 默认方案 | 状态 |
|---|---|---|---|
| Q-A01 | P0 只做第 2 章 4 节点闭环、第 7 章放 P1，是否接受？ | 接受，按 §3 | 待评审 |
| Q-A02 | 引用存在性校验去掉 LCS 90% 与专有名词 NER，只做 `chunkId` 锚定 + 严格子串，并补数字与已知冲突表述的轻量一致性检查，是否接受？ | 接受，按 §6.3 | 待评审 |
| Q-A03 | 判断错时证据分上限 30、报告分列“判断正确率 / 证据命中率”，是否接受？ | 接受，按 §9.2 | 待评审 |
| Q-A04 | 状态机放浏览器、服务端不保存学习会话、在线/离线只切 `TeacherProvider`，是否接受？ | 接受，按 §4 | 待评审 |
| Q-A05 | 取消流式、改为一次性返回校验后的 `TeachCard` + 骨架屏，是否接受？ | 接受，按 §6.3 | 待评审 |
| Q-A06 | 证据内嵌题目、角色只由 `keyEvidenceIds` / `distractorIds` 表达；前后测只做三选一、各 8 题，是否接受？ | 接受，按 §7 | 待评审 |
| Q-A07 | 第 2 章把原 KP-203 并入 KP-202（2.3 节内合并），节点由 5 个减为 4 个，是否接受？ | 接受，按 §7.4 | 待评审 |
| Q-A08 | 在线演示用校内静态托管 + 国内云主机 API（GitHub Pages 仅备选），是否接受？ | 接受，按 §11.3 | 待评审 |
