# 实践课4：个人实验报告（Pi Agent 的模型调用与运行流程）

## 1. 基本信息

- GitHub 登录名：3478415652

- 个人仓库地址：[https://github.com/3478415652/pi-agent-practice](https://github.com/3478415652/pi-agent-practice)

- 小组组织仓库：https://github.com/star091221/pi-hunnu-2026

- 使用模型：`deepseek-v4.1-flash`

## 2. 实践过程与关键截图

### 2.1 任务一：在模型调用前加日志（S1）

打开 `packages/agent/src/agent-loop.ts`，在 `const response = await streamFunction(...)` 上方插入一行日志。

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

这行日志写在每次把当前上下文交给模型调用函数之前，因此 Agent 每进行一次模型请求，就打印一条。

![图 S1 模型调用前的日志](assets/s1-loop-before-model.png)

截图说明：编辑器顶部的路径导航条显示 `packages > agent > src > agent-loop.ts`，可见新增的 `[P4] Agent 即将请求模型` 在 `await streamFunction(...)` 上方。

### 2.2 任务一：在工具结果写入上下文后加日志（S2）

同一文件内，在 `currentContext.messages.push(result);` 下方插入一行日志。

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

因为写在循环体内，每写入一条工具结果就打印一次；没有工具调用时循环不执行，这行日志也不会出现。

![图 S2 工具结果入上下文的日志](assets/s2-loop-tool-result.png)

截图说明：编辑器顶部的路径导航条显示 `runLoop`（`for` 循环所在函数），同框可见 `for (const result of toolResults)`、`currentContext.messages.push(result)` 以及紧随其后的新增日志。

### 2.3 任务二：重新编译（S3）

保存源码后，在仓库根目录执行 `npm run build` 重新构建。该命令按根 `package.json` 的 `scripts.build` 顺序逐个编译子包，即 telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent。

![图 S3a 构建开始](assets/s3a-build-start.png)

![图 S3b 构建结束与退出码](assets/s3b-build-exit0.png)

截图说明：S3a 是构建命令与开头几个子包的编译过程；S3b 是结尾 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)` 与回显的 `exit=0`，说明构建成功返回。

### 2.4 任务二：启动编译产物（S4）

构建成功后使用`node .\packages\coding-agent\dist\cli.js`直接启动编译产物：

![图 S4 启动编译产物](assets/s4-start-cli.png)

截图说明：画面顶部是启动命令，中间是打开的 Pi 交互界面，底部状态栏显示当前目录 `D:\project\git\pi-hunnu-2026 (main)` 与模型 `deepseek-v4.1-flash`，可证明运行的是本次编译出来的 CLI。

### 2.5 任务三：会话 A 直接问答（S5）

在仓库根目录创建 `practice4.txt`，写入一行自定代号 `P4-DEMO-2026`。随后在**新会话**中输入：

```text
请直接用一句话解释什么是 Git 分支。
```

Pi 的回复为：“Git 分支只是一个指向某次提交的可移动指针，新建分支就是创建一个指向当前提交的新指针，切换分支就是移动 HEAD 到另一个指针。”整个过程没有出现任何工具调用，界面底部只打印了一条 `[P4] Agent 即将请求模型`。

![图 S5 会话 A](assets/s5-session-a-direct-qa.png)

截图说明：同框可见输入指令、模型回复与底部唯一一条 `[P4] Agent 即将请求模型`，没有 `工具结果已加入上下文`；本次请求 `in 6,552`。

### 2.6 任务三：会话 B 读取文件（S6a、S6b）

退出后重新启动，另开一个**新会话**输入：

```text
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

发出指令后 Pi 先请求一次模型，模型返回 `read` 工具调用；工具在本地读取文件，结果写入上下文；之后带着这条结果再请求一次模型，得到回答：“实验代号是 P4-DEMO-2026（文件 practice4.txt 只有这一行内容）。”

![图 S6a 第一次请求模型](assets/s6a-session-b-first-request.png)

截图说明：此时 `read` 尚未执行完（界面只有一个等待中的 `read ...` 块，状态为 `Working`），底部已出现第一条 `[P4] Agent 即将请求模型`。

![图 S6b 工具结果入上下文与第二次请求](assets/s6b-session-b-tool-result.png)

截图说明：同框可见 `read D:/project/git/pi-hunnu-2026/practice4.txt` 的读取记录、回复中的代号 `P4-DEMO-2026`，以及底部依次出现的 `[P4] 工具结果已加入上下文` 与 `[P4] Agent 即将请求模型`；本次请求 `in 13,201`。

两次会话按发生顺序记录的日志如下：

```text
会话 A：
[P4] Agent 即将请求模型

会话 B：
[P4] Agent 即将请求模型        ← 第一次请求（S6a）
[P4] 工具结果已加入上下文       ← read 结果写入上下文（S6b 第一条）
[P4] Agent 即将请求模型        ← 第二次请求（S6b 第二条）
```

## 3. 问题回答

**1. 两次会话各调用了工具吗？出现了几条日志、进入了几轮模型调用？**

A 没有调用工具，只出现 1 条 `[P4] Agent 即将请求模型`，进入 1 轮模型调用。B 调用了一次 `read practice4.txt`，两类日志共出现 3 条，进入 2 轮模型调用。差别来自工具：只要某一轮产生了工具结果，循环就会带着结果再请求一次模型，`即将请求模型` 也就再打印一次。

**2. 谁实际读了文件？下一轮模型请求多带了什么？**

模型只输出一个 `read(practice4.txt)` 调用，真正读文件的是 Agent 的工具执行层：`agent-loop.ts` 中的 `executeToolCalls` 在本地读取文件，把内容封装成一条工具结果消息，再由 `currentContext.messages.push(result)` 写入上下文，这正是第二类日志的位置。下一次 `streamFunction` 请求因此比第一次多了这条工具结果消息，也多了上一轮 assistant 的工具调用消息；两次请求的 `in tokens` 从 6,552 增加到 13,201，可直接看出上下文变长。

**3. Pi一次问答请求的调用链路图。**

```mermaid
flowchart LR
    CLI["coding-agent<br/>dist/cli.js 交互界面"] --> AG["agent<br/>agent-loop.ts 循环"]
    AG --> AI["ai<br/>streamFunction"]
    AG --> TOOL["工具执行层<br/>read / bash"]
    AI -->|"请求 + 流式响应"| LLM["远程模型服务<br/>deepseek-v4.1-flash"]
    TOOL -->|"工具结果写回上下文"| AG
```

`coding-agent` 负责交互界面与会话管理；`agent` 是循环主体，决定何时请求模型、何时执行工具、把结果写回上下文；`ai` 包负责把上下文打包成请求并流式解析远程模型服务的响应；工具由本机的 agent 进程执行，模型只负责返回工具调用请求，不接触本地文件。

## 4. 结论

- 两行日志对应循环的两个节点：`即将请求模型` 出现在每次 `streamFunction` 之前，`工具结果已加入上下文` 出现在每条工具结果写入上下文之后。
- 无工具调用（A）：1 条第一类日志、0 条第二类日志，1 轮模型调用。
- 有工具调用（B）：日志顺序为 `即将请求模型 → 工具结果已加入上下文 → 即将请求模型`，2 轮模型调用；文件由工具执行层读取，结果进入下一轮请求的上下文。