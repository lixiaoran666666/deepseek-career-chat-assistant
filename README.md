# DeepSeek 求职聊天助手

这是一个基于 **Python + PySide6 + DeepSeek API** 的桌面端 AI 聊天客户端。项目支持流式回复、多轮对话、上下文管理、Markdown 展示和基础异常处理，适合作为 AI 应用开发方向的练习项目。

本项目在原有 AI 聊天能力基础上，增加了“求职辅导模式”：可以通过环境变量切换为计算机专业学生的简历优化、项目复盘、八股问答和模拟面试助手。

## 功能特点

- 基于 PySide6 实现桌面端聊天界面。
- 接入 DeepSeek API，支持普通回复和流式回复。
- 支持多轮对话上下文管理。
- 支持 Markdown、代码块和链接展示。
- 支持请求取消、输入长度限制和错误提示。
- API Key 不写入源码，通过环境变量读取。
- 支持求职辅导模式，适合简历优化和面试准备场景。

## 技术栈

- Python 3.10+
- PySide6
- httpx
- markdown
- Pygments
- DeepSeek API

## 快速启动

### 1. 安装依赖

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 2. 配置 DeepSeek API Key

```powershell
$env:DEEPSEEK_API_KEY="你的 DeepSeek API Key"
```

### 3. 启动普通聊天模式

```powershell
.\.venv\Scripts\python.exe main.py
```

### 4. 启动求职辅导模式

```powershell
$env:AI_ASSISTANT_MODE="career"
.\.venv\Scripts\python.exe main.py
```

## 环境变量

| 变量名 | 默认值 | 说明 |
| --- | --- | --- |
| `DEEPSEEK_API_KEY` | 空 | DeepSeek API Key，必须配置 |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | DeepSeek API 地址 |
| `DEEPSEEK_MODEL` | `deepseek-v4-flash` | 模型名称 |
| `DEEPSEEK_TIMEOUT` | `60` | 请求超时时间 |
| `DEEPSEEK_RETRIES` | `2` | 请求重试次数 |
| `AI_CHAT_MAX_CONTEXT_MESSAGES` | `40` | 最多保留的上下文消息数 |
| `AI_CHAT_MAX_CONTEXT_CHARS` | `24000` | 上下文最大字符数 |
| `AI_CHAT_MAX_USER_MESSAGE_CHARS` | `8000` | 单条用户消息最大字符数 |
| `AI_ASSISTANT_MODE` | `learning` | 设置为 `career` 时启用求职辅导模式 |
| `AI_CHAT_SYSTEM_PROMPT` | 内置提示词 | 自定义系统提示词 |

## 项目结构

```text
.
├── main.py              # 程序入口
├── config.py            # 配置项和系统提示词
├── deepseek_client.py   # DeepSeek API 客户端
├── chat_memory.py       # 多轮对话上下文管理
├── qt_gui.py            # PySide6 图形界面
├── rich_text.py         # 富文本渲染
├── test_core.py         # 基础测试
└── requirements.txt     # Python 依赖
```

## 本次改造点

在 `config.py` 中新增 `AI_ASSISTANT_MODE` 配置。当该变量设置为 `career` 时，系统提示词会切换为求职辅导助手，重点帮助用户进行简历项目描述优化、面试问题拆解和 STAR 表达整理。

## 适合简历描述

- 基于 Python + PySide6 + DeepSeek API 开发桌面端 AI 聊天助手，支持流式回复、多轮上下文和 Markdown 展示。
- 封装 DeepSeek API 调用逻辑，对请求超时、网络异常、响应格式异常进行分类处理。
- 增加求职辅导模式，通过系统提示词切换实现简历优化、项目复盘和模拟面试等垂直场景能力。

## 安全说明

不要将真实 API Key 写入源码、README、截图或 issue。建议始终通过环境变量配置密钥。
