# pi-agent-practice

- **实践课1 报告**：`practice-01/README.md`
- **实践课2 报告**：`practice-02/report.md`
- **仓库地址**：[https://github.com/3478415652/pi-agent-practice](https://github.com/3478415652/pi-agent-practice)

## 项目简介

本仓库存放两次实践课的个人作业：

- **实践课1：Pi Agent 安装与使用**。Pi 是命令行 AI 编码客户端，本次安装的是客户端本身，不涉及大模型权重部署，也不编译上游仓库。任务链条：本地安装并启动 → 配置模型跑通一次会话 → 切换模型与思考级别 → @ 引用代码文件、粘贴小图片 → 从 Pi Packages 选装插件并实测 → 让 AI 安装 pptx Skill 并调用。
- **实践课2：组织建仓与源码阅读**。从小组组织仓库 clone 课程源码，核对来源与版本，分析 `packages/` 下 11 个模块的功能、构建产物与内部依赖，绘制模块层级与依赖关系图。

## 目录结构

```text
pi-agent-practice/
├── practice-01/       # 实践课1：Pi Agent 安装与使用
│   ├── README.md      # 报告正文（逐项过程 + 截图说明 + 问题处理 + 原理理解）
│   ├── images/        # 13 张关键截图
│   └── pi-test/        
│       └── hello.py   # add(a, b) 示例，供 @ 引用
├── practice-02/       # 实践课2：组织建仓与源码阅读
│   ├── report.md      # 源码获取、模块分析表、依赖关系图与问题回答
│   ├── dependency-graph.mmd  # 依赖关系图源（Mermaid）
│   └── assets/
│       └── s1-clone.png     # S1：本地仓库目录、远端地址、分支与提交编号
├── .pi/
│   └── skills/
│       └── pptx/       # 选做任务安装的 PPT Skill（SKILL.md / LICENSE.txt / scripts）
└── README.md           # 本文件，仓库总览
```

`practice-01/` 与 `practice-02/` 是人工维护的内容，`.pi/skills/pptx/` 由实践课1 任务六中 Pi 自行下载安装。

## 常用命令

```powershell
# 启动（在项目目录内启动才会加载 .pi 下的 Skill）
cd D:\project\git\pi-agent-practice
pi

# 查看已安装的插件及来源
pi list
```

> 本机 Pi 托管安装在 `D:\APP\PiAgent`，通过用户环境变量 `PI_CODING_AGENT_DIR` 与新 PATH 首项生效。