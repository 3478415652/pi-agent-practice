# 实践课3：个人实验报告（Pi Agent 源码安装与编译）

## 1. 基本信息

- GitHub 登录名：3478415652

- 个人仓库地址：[https://github.com/3478415652/pi-agent-practice](https://github.com/3478415652/pi-agent-practice)

- 小组组织仓库：https://github.com/star091221/pi-hunnu-2026

- 编译产物版本：Pi `1.5.2`，CLI 入口 `packages/coding-agent/dist/bundle/cli.js`

## 2. 实践过程与关键截图

### 2.1 任务一：检查开发工具版本（S1）

打开 PowerShell，先逐条确认 Node.js、npm 和 Git 是否可用：`node --version`、`npm --version`、`git --version`，再用 `node -e "console.log('Hello, Node.js!')"` 验证 Node 运行时能正常执行脚本。

实测 Node.js 为 v24.18.0，满足根项目 `engines` 声明的 `>=22.19.0`；npm 11.16.0 随 Node.js 附带；Git 2.55.0.windows.5 可正常输出版本号，`node -e` 打印出 `Hello, Node.js!`。

![图 S1 环境版本](assets/s1-env.png)

截图说明：终端依次显示 Node、npm、Git 三个版本号，最后一条 `node -e` 输出 `Hello, Node.js!`，证明三个工具在当前终端都能被找到、Node 运行时可用。

### 2.2 任务二：确认源码来源与版本（S2）

源码已在实践课2clone到本地，本次用 git 核对远端与分支：`git remote -v` 查看 origin，指向 `https://github.com/star091221/pi-hunnu-2026.git`；`git branch --show-current` 查看当前分支，当前分支为 `main`；`git status --short` 检查工作区是否干净，无输出，源码干净。

![图 S2 本地仓库信息](assets/s2-repo.png)

截图说明：远端地址与当前分支同框，工作区无改动记录。

### 2.3 任务三：阅读配置，确认安装与编译依据（S3）

用编辑器打开根目录，依次查看 `README.md`、根 `package.json`、`package-lock.json`、`packages/` 目录，以及 CLI 包 `packages/coding-agent/package.json`。

Node.js 版本要求写在根 `package.json` 的 `engines` 字段，`node` 声明为 `>=22.19.0`，即仓库要求的最低 Node.js 版本。`npm run build` 的命令则从根 `package.json` 的 `scripts.build` 读取：脚本通过 `cd` 进入各子包，按固定顺序用 `&&` 串联各包自己的 `npm run build`，前一步成功后才继续下一步，顺序为 `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`。

![图 S3a engines.node 版本要求](assets/s3-config-engines.png)

![图 S3b scripts.build 构建脚本](assets/s3-config-build.png)

截图说明：第一张是根 `package.json` 的 `engines` 段，显示 Node 最低版本要求；第二张是 `scripts` 段，显示 `build` 串联各子包构建命令的调用关系。

### 2.4 任务四：安装项目依赖（S4）

确认当前目录包含根 `package.json` 后，执行 `npm install --ignore-scripts`。

本次安装结果为 `added 333 packages, and audited 356 packages in 3m`，`found 0 vulnerabilities`。日志里的提示本次有 `prebuild-install@7.1.3`、`node-domexception@1.0.0` 两条；`vulnerabilities` 是依赖树审计结果，`found 0 vulnerabilities` 只表示该次审计没有报告已知漏洞；其余 `Unknown project config "min-release-age-exclude"`、`npm notice` 属于配置提示和版本更新提醒。

![图 S4 依赖安装结果](assets/s4-install.png)

截图说明：安装结束汇总显示包数量、审计包数与 `0 vulnerabilities`，并保留弃用提示和配置警告。

### 2.5 任务五：本地编译与构建产物验证（S5）

在仓库根目录执行 `npm run build`。构建完成后，先用 `Test-Path .\packages\coding-agent\dist\bundle\cli.js` 检查 CLI 入口产物是否生成，再用 `node .\packages\coding-agent\dist\bundle\cli.js --version` 运行产物查看版本号，并回显 `$LASTEXITCODE` 确认退出码。实测 `Test-Path` 返回 `True`，版本号为 `1.5.2`，退出码 `0`。该入口来自 CLI 包 `packages/coding-agent/package.json` 的 `bin.pi` 配置（`"pi": "dist/bundle/cli.js"`）。`dist/` 保存构建产物。

![图 S5 构建产物与版本验证](assets/s5-build.png)

截图说明：顶部是构建结尾 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`；接着 `Test-Path` 返回 `True`，`--version` 输出 `1.5.2`，`exit=0`。

### 2.6 任务六：启动本地源码版本并完成一次会话（S6）

先验证源码入口，在仓库根目录执行 `.\pi-test.bat --version`。随后执行 `.\pi-test.bat` 启动交互界面。进入会话后发送提示词：「请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。」确认实际收到模型回复。

![图 S6 本地源码会话](assets/s6-session.png)

截图说明：界面由 `.\pi-test.bat` 启动，底部状态栏显示当前工作目录与模型 `deepseek-v4.1-flash`；画面包含自己发出的提示词和模型的实际回复，可证明本地源码会话已跑通。

## 3. 问题回答

**1. Node.js 版本要求在哪里？**

写在根 `package.json` 的 `engines` 字段，`node` 声明为 `>=22.19.0`，即仓库要求的最低 Node.js 版本。

**2. `npm run build` 实际从哪里读取命令？**

从根 `package.json` 的 `scripts.build` 读取。脚本通过 `cd` 进入各子包，按固定顺序用 `&&` 串联各包自己的 `npm run build`，前一步成功后才继续下一步，顺序为 `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`。`npm run build` 的具体工作由项目配置决定，不是 npm 对所有项目执行同一套编译过程。

**3. 本次如何确保运行的是本地源码？源码入口与 `dist/bundle/cli.js` 入口分别适合什么场景？**

- 确保运行本地源码：使用仓库根目录的 `.\pi-test.bat` 启动，而不是全局 `pi`；脚本加载 `packages/coding-agent/src/cli.ts` 源码解析器。
- 源码入口（`pi-test.bat` → `src/cli.ts`）：适合开发调试，修改 `src/` 后可直接跑，便于观察改动。
- 编译产物入口（`dist/bundle/cli.js`）：适合验证构建结果，对应打包后实际分发运行的形态。

## 4. 结论

- 依赖位置：仓库根目录 `node_modules`，由 `npm install --ignore-scripts` 按工作区安装。
- 构建执行：根 `package.json` 的 `scripts.build` 按依赖顺序串联各子包构建，产物在各包 `dist/`，CLI 入口为 `packages/coding-agent/dist/bundle/cli.js`。
- 运行版本：通过 `.\pi-test.bat` 运行本地源码；通过 `node .../cli.js --version` 验证编译产物版本为 `1.5.2`。