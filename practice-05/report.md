# 实践课5：个人实验报告（Pi Agent 源码泛读与功能定位）

## 1. 基本信息

- GitHub 登录名：3478415652

- 个人仓库地址：[https://github.com/3478415652/pi-agent-practice](https://github.com/3478415652/pi-agent-practice)

- 小组组织仓库：https://github.com/star091221/pi-hunnu-2026

## 2. A 阶段：单轮交互与工具调用

在仓库根目录创建交接单 `handoff.txt`，写入两行：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-892
```

启动编译产物后在新会话输入：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

![图 S1 会话输入与第一次请求](assets/s1-a-input.png)

截图说明：输入指令后界面进入 `Working`，底部出现第一条 `[P4] Agent 即将请求模型`，此刻 `read` 还未执行。

![图 S2 工具结果与第二次请求](assets/s2-a-read.png)

截图说明：`read D:/project/git/pi-hunnu-2026/handoff.txt` 执行成功，回复原样给出待办与启动命令；底部日志为 `[P4] 工具结果已加入上下文` 紧接 `[P4] Agent 即将请求模型`。

这一轮只输入了一次，但发生两次模型调用：第一次模型返回 `read` 工具调用，工具在本机执行并把文件内容写回上下文，第二次模型带着这条结果生成最终回答。

### 2.1 图 1：单轮工具调用的代码级时序图

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant I as 交互与会话层
    participant A as Agent 执行层
    participant M as 模型请求层
    participant R as read 工具

    U->>I: 输入“用 read 读取 handoff.txt”并回车
    I->>A: onSubmit → AgentSession.prompt → Agent.prompt(messages)
    A->>M: streamFunction(config.model, llmContext)（打印“即将请求模型”）<br/>ai 包按 api 选适配器，向远端模型发请求
    M-->>A: 流式响应 → assistant 消息，含 tool_call：read handoff.txt
    A->>R: executeToolCalls 执行工具
    R-->>A: 文件两行原文（无 offset/limit，走 readFile 缓冲读）
    A->>A: currentContext.messages.push(result)（打印“工具结果已加入上下文”）
    A->>M: 第二次 streamFunction，上下文多了这条工具结果（再打印“即将请求模型”）
    M-->>A: assistant 最终文本
    A-->>I: emit message_update / message_end
    I-->>U: handleEvent 渲染回复
```

说明按图中编号对应：

- **第 2 步，输入入口**：`interactive-mode.ts` 的 `defaultEditor.onSubmit`（`setupEditorSubmitHandler`）拿到文本，交给 `AgentSession.prompt`，再由 `Agent.prompt(messages)` 进入 `runAgentLoop`。这三处是同层跨文件调用，合并在一条箭头上。
- **第 3~4 步，模型边界**：`agent-loop.ts` 的 `streamFunction` 是本地代码与远端服务的分界；`ai` 包按 api 选适配器，向远端 `deepseek-v4.1-flash` 发请求并流式接收响应，回来的是带 `tool_call` 的 assistant 消息。
- **第 5~7 步，文件读取与写回**：`core/tools/read.ts` 里，本次读两行小文件、没有 `offset`/`limit`，走 `ops.readFile` 整文件读入缓冲区，再由 `selectLinesFromBuffer` 取行，**不是流式**；带行范围时才走 `createReadStream`。结果回到执行层后，`currentContext.messages.push(result)` 写进上下文。
- **第 10~11 步，显示回复**：`interactive-mode.ts` 的 `handleEvent` 在 `message_update`、`message_end` 分支渲染，用户看到两行原文。

## 3. B 阶段：恢复会话与新建会话

A 阶段已经把启动命令写进会话历史。退出后按两种方式重新提问，输入内容完全相同：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

### 3.1 恢复原会话（`-c`）

在同一个项目目录用原启动命令加 `-c`：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

![图 S3 恢复会话后的回答](assets/s3-c-resume.png)

截图说明：界面上方保留了 A 阶段的提问、`read handoff.txt` 记录与答复，说明会话历史已被恢复；下方回答直接给出 README 启动说明草稿，其中包含 `npm run demo -- --profile river-892`。本轮底部只有 1 条 `[P4] Agent 即将请求模型`，没有 `[P4] 工具结果已加入上下文`。

### 3.2 新建会话（`/new`）

在当前界面输入 `/new`，界面回显 `✓ New session started`，聊天区被清空，然后用同一句话提问。

![图 S4 新建会话后的回答](assets/s4-new.png)

截图说明：画面里 `/new` 之后出现 `✓ New session started`，上方只剩启动时加载的 `AGENTS.md`、Skills、Prompts、Extensions，A 阶段的对话记录已不存在；回答表示“这次会话里没有上次的待办内容，也没有交接单”，给不出启动命令，只能要求提供交接单原文、旧会话记录或直接给出命令。本轮只有 1 条 `[P4] Agent 即将请求模型`，`in 6,584`。

### 3.3 两次结果对照

| 项目 | `-c` 恢复原会话 | `/new` 新建会话 |
| --- | --- | --- |
| 界面里的历史记录 | 保留 A 阶段对话 | 已清空 |
| 是否给出 `river-892` | 给出完整命令 | 未给出，声明缺少交接单内容 |
| 是否调用工具 | 否（0 条工具结果日志） | 否（0 条工具结果日志） |
| 请求里的上下文 | 恢复出的历史消息 + 本次提问 | 仅本次提问 |

结论：`river-892` 这条命令只出现在 A 阶段的工具结果里，`-c` 分支既没有重新读文件、又能原样写出，说明它使用了从会话文件恢复的历史消息；`/new` 分支历史为空，因此只能承认缺信息。

### 3.4 图 2：恢复旧会话与新建会话的对照

```mermaid
flowchart TB
    S["A 阶段结束<br/>Pi 已读到并回答启动命令，会话文件已保存"] --> C{"重新启动方式"}
    C -->|"node cli.js -c"| L1["args.ts 解析 --continue<br/>SessionManager.continueRecent(cwd, sessionDir)"]
    L1 --> L2["从会话文件恢复历史消息，装载进 AgentSession"]
    L2 --> L3["用户输入：给 README 起草启动说明"]
    L3 --> L4["请求 = 恢复的历史消息 + 本次提问<br/>历史里含 read handoff.txt 的结果"]
    L4 --> L5["回答写出 npm run demo -- --profile river-892<br/>本轮无工具调用"]
    C -->|"/new"| R1["interactive-mode.ts：/new → handleClearCommand<br/>runtimeHost.newSession()"]
    R1 --> R2["创建聊天历史为空的新会话"]
    R2 --> R3["用户输入同一句话"]
    R3 --> R4["请求 = 仅本次提问<br/>历史中没有启动命令"]
    R4 --> R5["回答给不出命令，要求提供交接单"]
```

两条分支的差别只在启动入口：`-c` 走 `--continue`，由 `SessionManager.continueRecent` 取当前目录最近一次会话文件并把历史消息恢复进会话；`/new` 走 `handleClearCommand`，由 `runtimeHost.newSession()` 建一个空历史的新会话。之后两者都同样经过 `Agent.prompt` → `agent-loop` → `streamFunction`，区别仅仅在于打包给模型的 `llmContext` 里有没有 A 阶段那几轮消息。

## 4. 结论

- 一次用户输入可以触发多次模型调用：工具调用那一轮结束时会带着工具结果再请求一次模型，`[P4]` 日志的两类各对应其中一环。
- 文件读取发生在本地 `read` 工具里，本次是整文件读入缓冲区；模型只返回工具调用请求。
- 会话历史是请求的一部分：`-c` 恢复历史后可复述 A 阶段的命令且无需重新读文件，`/new` 历史为空则无法复述。