# pi-agent-practice

- **实践课1 报告**：`practice-01/README.md`
- **实践课2 报告**：`practice-02/report.md`
- **实践课3 报告**：`practice-03/report.md`
- **实践课4 报告**：`practice-04/report.md`
- **仓库地址**：[https://github.com/3478415652/pi-agent-practice](https://github.com/3478415652/pi-agent-practice)

## 项目简介

本仓库存放实践课的个人作业：

- **实践课1：Pi Agent 安装与使用**。Pi 是命令行 AI 编码客户端，本次安装的是客户端本身，不涉及大模型权重部署，也不编译上游仓库。任务链条：本地安装并启动 → 配置模型跑通一次会话 → 切换模型与思考级别 → @ 引用代码文件、粘贴小图片 → 从 Pi Packages 选装插件并实测 → 让 AI 安装 pptx Skill 并调用。
- **实践课2：组织建仓与源码阅读**。从小组组织仓库 clone 课程源码，核对来源与版本，分析 `packages/` 下 11 个模块的功能、构建产物与内部依赖，绘制模块层级与依赖关系图。
- **实践课3：源码安装与编译**。在本地源码仓库检查 Node/npm/Git 版本，阅读根配置确认安装与编译依据，安装依赖、本地编译并验证 CLI 产物，最后通过 `pi-test.bat` 跑通一次本地源码会话。
- **实践课4：模型调用与运行流程**。在 `agent-loop.ts` 加两行 `[P4]` 日志并重新编译，启动编译产物后对比“直接问答”与“读取文件”两次会话，观察模型调用轮次与工具结果进入上下文的顺序。

## 目录结构

```text
pi-agent-practice/
├── practice-01/       # 实践课1：Pi Agent 安装与使用
│   ├── README.md      # 报告正文（逐项过程 + 截图说明 + 问题处理 + 原理理解）
│   ├── images/        # 13 张截图
│   └── pi-test/        
│       └── hello.py   # add(a, b) 示例，供 @ 引用
├── practice-02/       # 实践课2：组织建仓与源码阅读
│   ├── report.md      # 源码获取、模块分析表、依赖关系图与问题回答
│   ├── dependency-graph.mmd  # 依赖关系图源（Mermaid）
│   └── assets/        # 3 张截图
├── practice-03/       # 实践课3：源码安装与编译
│   ├── report.md      # 环境检查、配置依据、依赖安装、构建验证与本地会话
│   └── assets/        # 7 张截图
├── practice-04/       # 实践课4：模型调用与运行流程
│   ├── report.md      # 两行日志改动、A/B 会话对比与调用链路
│   └── assets/        # 8 张截图
├── .pi/
│   └── skills/
│       └── pptx/       # 选做任务安装的 PPT Skill（SKILL.md / LICENSE.txt / scripts）
└── README.md           # 本文件，仓库总览
```

## 常用命令

```powershell
# 启动（在项目目录内启动才会加载 .pi 下的 Skill）
cd D:\project\git\pi-agent-practice
pi

# 查看已安装的插件及来源
pi list
```

> 本机 Pi 托管安装在 `D:\APP\PiAgent`，通过用户环境变量 `PI_CODING_AGENT_DIR` 与新 PATH 首项生效。