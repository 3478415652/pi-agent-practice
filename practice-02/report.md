# 实践课2：组织建仓与源码分析

## 一、源码获取

- 个人作业仓库：https://github.com/3478415652/pi-agent-practice
- 小组组织仓库：https://github.com/star091221/pi-hunnu-2026
- 实际 clone 地址：`https://github.com/star091221/pi-hunnu-2026.git`
- 本地路径：`D:\project\git\pi-hunnu-2026`
- 分支：`main`
- HEAD 提交编号：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 工作区：`git status --short` 无输出，源码干净

**组织仓库截图：**

![图 组织仓库](assets/org-repo.png)

**clone 后的仓库信息（S1）：**

![图 S1 本地仓库信息](assets/s1-clone.png)

**本地源码目录截图：**

![图 本地源码目录](assets/source-tree.png)

## 二、模块分析

### 2.1 构建顺序

根 `package.json` 的 `build` 按以下顺序串联执行各模块自身的 `npm run build`：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

### 2.2 模块分析表

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
| --- | --- | --- | --- | --- |
| `telemetry` | 厂商无关的遥测契约与类型化 schema 工具 | `tsc -p tsconfig.build.json` 编译到 `dist/`，产出 `index`、`render`、`testing` 入口 | 无 | `packages/telemetry/package.json`；`src/index.ts` |
| `schema` | 不使用 eval 的 JSON Schema 校验器，支持 draft 2020-12 与 draft 7 | `tsc -p tsconfig.build.json` 编译到 `dist/`，产出 `index`、`formats` 入口 | 无 | `packages/schema/package.json`；`src/index.ts` |
| `chord` | 跨进程应用对象运行时：契约、文档、存储、链接、插件、HTTP、worker、Web 与终端客户端 | `tsc -p tsconfig.build.json` 编译到 `dist/`，产出 context、delta、sqlite、http、workers、plugins、app、web、tui、sync 等多入口 | `schema`、`telemetry` | `packages/chord/package.json` → `dependencies`；`src/` |
| `tui` | 终端用户界面库，差分渲染，含原生剪贴板能力 | `tsc -p tsconfig.build.json` 编译到 `dist/`；另有 `build:native:*` 编译各平台原生 `.node` | 无 | `packages/tui/package.json`；`src/index.ts` |
| `codemode` | 沙箱化 JavaScript 执行环境，被注入工具是唯一可调用能力 | `tsc -p tsconfig.build.json` 编译到 `dist/`，产出 `index`、`declarations`、`source`、`portable`、`cloudflare`、`worker` 入口 | 无 | `packages/codemode/package.json`；`src/index.ts` |
| `mcp` | 独立的 MCP 客户端，含 OAuth 与测试工具 | `tsc -p tsconfig.build.json` 编译到 `dist/`，产出 `index`、`oauth`、`testing` 入口 | 无 | `packages/mcp/package.json`；`src/index.ts` |
| `ai` | 统一 LLM API 层：模型发现与 provider 配置，对接 OpenAI、Anthropic、Gemini、Bedrock | `generate-models` 生成模型目录 → 校验数据 → `tsc` 编译 → 拷贝 `providers/data`；产物在 `dist/`，含 CLI `dist/cli.js` | `schema`、`telemetry` | `packages/ai/package.json` → `dependencies`；`src/` |
| `durable` | 持久化会话、任务与文档运行时：存储、工具、图片处理、工具搜索、codemode 集成 | `tsc -p tsconfig.build.json` 编译到 `dist/`，产出 `index`、`env`、`codemode`、`tool-search`、`tools`、`images`、`storage/*` 入口 | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `packages/durable/package.json` → `dependencies`；`src/` |
| `env` | 远程执行环境：SSH 部署的守护进程及 `ExecutionEnv` 客户端 | `tsc` 编译 TS 到 `dist/`；`build:daemon` 用 cargo 编译 Rust 守护进程；产物在 `dist/`、`bin/` | `chord`、`durable` | `packages/env/package.json` → `dependencies`；`src/index.ts` |
| `agent` | 通用 Agent 核心：传输抽象、状态管理、附件支持，组织 agent 循环 | `tsc -p tsconfig.build.json` 编译到 `dist/`，产出 `dist/index.js`、`dist/index.d.ts` | `ai`、`schema` | `packages/agent/package.json` → `dependencies`；`src/agent-loop.ts`、`src/agent.ts`、`src/types.ts` |
| `coding-agent` | 编码 Agent CLI：read、bash、edit、write 工具与会话管理，即 `pi` 命令本体 | `build:unbundled`（`tsc` 编译 + 拷贝资源）→ `build-coding-agent-bundle.mjs` 打包；CLI 入口 `dist/bundle/cli.js`，RPC 入口 `dist/bundle/rpc-entry.js` | `agent`、`ai`、`codemode`、`mcp`、`tui` | `packages/coding-agent/package.json` → `dependencies`；`src/core/agent-session.ts`、`src/extensions/mcp/`、`src/cli/` |

### 2.3 依赖关系图

箭头方向：使用方 → 被依赖方；实线为 `dependencies` 声明的直接运行时内部依赖。

依赖口径：表中“直接依赖”仅统计 `dependencies` 声明的内部运行时模块。`chord` 的 `peerDependencies`（esbuild、react、ws）标记为 optional，属可选对等依赖；各模块 `devDependencies`（vitest、类型定义等）仅用于开发与测试，二者均不计入下图。

**层级划分依据**：按抽象层次与被依赖程度自左向右分为四层——

1. **编排与入口层**：`coding-agent`、`agent`，面向最终用户组织会话、工具与界面。
2. **能力层**：`ai`、`durable`、`env`，在基础层之上组合出 LLM 通信、持久化会话、远程执行等业务能力。
3. **基础运行时层**：`chord`、`tui`、`codemode`、`mcp`，各自封装一类独立基础能力（对象运行时、终端界面、沙箱执行、协议客户端）。
4. **基础层**：`schema`、`telemetry`，不依赖任何内部模块，提供通用契约、校验与遥测基础类型。

```mermaid
flowchart LR
    subgraph L4[编排与入口层]
        coding-agent[coding-agent]
        agent[agent]
    end
    subgraph L3[能力层]
        ai[ai]
        durable[durable]
        env[env]
    end
    subgraph L2[基础运行时层]
        chord[chord]
        tui[tui]
        codemode[codemode]
        mcp[mcp]
    end
    subgraph L1[基础层]
        schema[schema]
        telemetry[telemetry]
    end

    coding-agent --> agent
    coding-agent --> ai
    coding-agent --> codemode
    coding-agent --> mcp
    coding-agent --> tui

    agent --> ai
    agent --> schema

    durable --> chord
    durable --> ai
    durable --> codemode
    durable --> schema
    durable --> telemetry

    env --> durable
    env --> chord

    ai --> schema
    ai --> telemetry

    chord --> schema
    chord --> telemetry

    classDef base fill:#f4f8f5,stroke:#5e8b76,color:#22332b,stroke-width:1.2px;
    classDef runtime fill:#f7f9f8,stroke:#7ba393,color:#22332b,stroke-width:1.2px;
    classDef ability fill:#f6f4ef,stroke:#9aa886,color:#33301f,stroke-width:1.2px;
    classDef entry fill:#f3f6f4,stroke:#4f7d68,color:#1f2f27,stroke-width:1.4px;
    class schema,telemetry base;
    class chord,tui,codemode,mcp runtime;
    class ai,durable,env ability;
    class agent,coding-agent entry;

    style L1 fill:#ffffff,stroke:#cfe0d7,color:#22332b;
    style L2 fill:#ffffff,stroke:#cfe0d7,color:#22332b;
    style L3 fill:#ffffff,stroke:#cfe0d7,color:#22332b;
    style L4 fill:#ffffff,stroke:#cfe0d7,color:#22332b;

    linkStyle default stroke:#8aa69a,stroke-width:1px;
```

图源文件：`practice-02/dependency-graph.mmd`

### 2.4 问题回答

**1. 根目录与子模块的** `npm run build` **分别读取什么配置、执行什么工作？**

根目录 `build` 不直接编译源码，只按固定顺序串联执行各模块的 `npm run build`。子模块大多执行 `tsc -p tsconfig.build.json`，该配置继承根 `tsconfig.base.json`，`rootDir: ./src`、`outDir: ./dist`，把 `src/` 编译为 `dist/` 下的 JS 与 `.d.ts`。例外：`ai` 先 `generate-models` 再校验、编译、拷贝数据；`coding-agent` 先编译并拷贝资源，再由根脚本打包；`env` 另有 cargo 编译守护进程；`tui` 另有各平台原生模块脚本。

**2. 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？**

构建顺序遵循“被依赖方先构建、使用方后构建”，保证后构建模块能拿到前置模块的 `dist/` 与类型声明。但相邻构建的模块不一定互相依赖：顺序是线性排列，依赖是有向图。例如 `tui` 与 `codemode` 相邻却无直接依赖；`chord` 与 `tui` 相邻也无依赖。是否依赖以 `package.json` 的 `dependencies` 和 `src/` import 为准。

**3. 选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工。**

路径：`coding-agent → agent → ai → schema`。

- `schema`：提供 JSON Schema 校验与类型推导，是底层契约基础。
- `ai`：在 `schema` 之上封装统一 LLM API，对接各家 provider，处理模型发现、请求响应兼容与消息内容。
- `agent`：基于 `ai` 组织 agent 循环、传输抽象与状态管理。
- `coding-agent`：依赖 `agent`，叠加工具、TUI、MCP 与会话管理，形成终端 `pi` 命令。

分工链条：契约校验 → 模型通信 → 会话编排 → 命令行产品。