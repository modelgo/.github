<div align="center">

<a href="https://modelgo.ai/?utm_source=modelgo-github&utm_medium=sponsorship&utm_content=org-profile&campaign_id=modelgo-github&ad_group_id=org-profile">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="ModelGo — One API for every major LLM · 一个 API，接入主流大模型" src="./assets/banner-light.svg" width="100%">
</picture>
</a>

**English** · [中文](#中文)

<a href="https://modelgo.ai/models"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stat-models-en-dark.svg"><img src="./assets/stat-models-en-light.svg" alt="100+ models, one key" width="260"></picture></a>
<a href="https://modelgo.ai/docs"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stat-sla-en-dark.svg"><img src="./assets/stat-sla-en-light.svg" alt="99.5% uptime SLA" width="260"></picture></a>
<a href="https://modelgo.ai/models"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stat-save-en-dark.svg"><img src="./assets/stat-save-en-light.svg" alt="Up to 70% off vendor list prices" width="260"></picture></a>

[![Website](https://img.shields.io/badge/Website-modelgo.ai-1e293b?style=for-the-badge)](https://modelgo.ai/?utm_source=modelgo-github&utm_medium=sponsorship&utm_content=org-profile&campaign_id=modelgo-github&ad_group_id=org-profile)
[![Docs](https://img.shields.io/badge/Docs-modelgo.ai%2Fdocs-1e293b?style=for-the-badge)](https://modelgo.ai/docs)
[![Models](https://img.shields.io/badge/Models-100%2B-1e293b?style=for-the-badge)](https://modelgo.ai/models)
[![X](https://img.shields.io/badge/@ModelGo__AI-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/ModelGo_AI)

</div>

ModelGo is a unified LLM API gateway. One key and one base URL reach 100+ models from OpenAI, Anthropic, Google, DeepSeek, Qwen, GLM, Kimi, MiniMax and more, through the protocols your code already speaks.

## Why ModelGo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/why-en-dark.svg">
  <img alt="100+ models, one key: text, image, video, audio, embedding and rerank models behind one account. Native protocols: OpenAI Chat Completions, OpenAI Responses and Anthropic Messages; change the base URL and key. Up to 70% off vendor list prices; every model's price is on modelgo.ai/models. Ready for production: 99.5% SLA, with workspaces, budgets and usage auditing for teams." src="./assets/why-en-light.svg" width="100%">
</picture>

## Quick start

Create a key (it starts with `mgk_`) in the [modelgo.ai](https://modelgo.ai/?utm_source=modelgo-github&utm_medium=sponsorship&utm_content=org-profile&campaign_id=modelgo-github&ad_group_id=org-profile) console, then point the SDK you already use at ModelGo.

**Python** — the official `openai` package

```bash
pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.modelgo.ai/v1", api_key=os.environ["MODELGO_API_KEY"])

resp = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

**Node.js** — the official `openai` package

```bash
npm install openai
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.modelgo.ai/v1", apiKey: process.env.MODELGO_API_KEY });

const resp = await client.chat.completions.create({
  model: "deepseek-v4.1-flash",
  messages: [{ role: "user", content: "Hello" }],
});
console.log(resp.choices[0].message.content);
```

**curl**

```bash
curl https://api.modelgo.ai/v1/chat/completions \
  -H "Authorization: Bearer $MODELGO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "Hello"}]}'
```

Swap `model` for any id on [modelgo.ai/models](https://modelgo.ai/models). The full guide is in the [quickstart](https://modelgo.ai/docs/quickstart/overview).

## Our open source

### Plugins

| Repo | What it is |
| --- | --- |
| [**dsh-modelgo-provider**](https://github.com/modelgo/dsh-modelgo-provider) | ModelGo models in the DeepSeek Harness model picker.<br>Install: **Plugins → Add plugin** → `@model-go/dsh-modelgo-provider` |
| [**workbuddy-modelgo-plugin**](https://github.com/modelgo/workbuddy-modelgo-plugin) | ModelGo models in the Tencent WorkBuddy model list.<br>Install: `/plugin marketplace add modelgo/workbuddy-modelgo-plugin` |

### CLI & skills

| Repo | What it is |
| --- | --- |
| [**modelgo-cli**](https://github.com/modelgo/modelgo-cli) | Official CLI, plus ModelGo skills for Claude Code, Trae and other agents.<br>Install: `npx @model-go/cli@latest install` |

### Setup scripts

| Repo | What it is |
| --- | --- |
| [**clients**](https://github.com/modelgo/clients) | One-line setup scripts for AI coding clients, starting with pi.<br>Install: see the [one-line command](https://github.com/modelgo/clients#quick-start--快速开始) |

Using Claude Code, Codex, Cursor, Cline or OpenCode? Follow the step-by-step [AI coding tools](https://modelgo.ai/docs/quickstart/agent-clients) guides.

## Resources

- 🌐 **Website:** [modelgo.ai](https://modelgo.ai/?utm_source=modelgo-github&utm_medium=sponsorship&utm_content=org-profile&campaign_id=modelgo-github&ad_group_id=org-profile)
- 📚 **Docs:** [modelgo.ai/docs](https://modelgo.ai/docs)
- 🧠 **Models & pricing:** [modelgo.ai/models](https://modelgo.ai/models)
- 📝 **Changelog:** [modelgo.ai/docs/changelog](https://modelgo.ai/docs/changelog)
- 𝕏 **X:** [@ModelGo_AI](https://x.com/ModelGo_AI)
- ✉️ **Email:** [feedback@modelgo.com](mailto:feedback@modelgo.com)
- 🐞 **Found a bug in a plugin?** Open an issue in that repo.

<sub>Discount: up to 70% off vendor list prices; the price that applies is the one shown for each model on modelgo.ai/models.</sub>

---

<a id="中文"></a>

<div align="center">

[English](#why-modelgo) · **中文**

<a href="https://modelgo.ai/models"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stat-models-zh-dark.svg"><img src="./assets/stat-models-zh-light.svg" alt="100+ 可用模型，一个 Key 全部调用" width="260"></picture></a>
<a href="https://modelgo.ai/docs"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stat-sla-zh-dark.svg"><img src="./assets/stat-sla-zh-light.svg" alt="99.5% 可用性 SLA" width="260"></picture></a>
<a href="https://modelgo.ai/models"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/stat-save-zh-dark.svg"><img src="./assets/stat-save-zh-light.svg" alt="最高省 70%（相对厂商官方价）" width="260"></picture></a>

</div>

ModelGo 是统一的大模型 API 中转站。一个 Key、一个 Base URL，就能用上 OpenAI、Anthropic、Google、DeepSeek、通义千问、智谱 GLM、Kimi、MiniMax 等厂商的 100+ 个模型，沿用你代码里已有的协议。

### 为什么选 ModelGo

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/why-zh-dark.svg">
  <img alt="100+ 模型，一个 Key：文本、图像、视频、语音、向量、重排模型，同一个账号统一调用。原生协议：OpenAI Chat Completions、Responses 与 Anthropic Messages，只改 Base URL 和 Key。最高省 70%：相对厂商官方价，每个模型的价格见 modelgo.ai/models。生产可用：99.5% SLA，另有工作空间、预算控制、用量审计等团队管控。" src="./assets/why-zh-light.svg" width="100%">
</picture>

### 快速开始

在 [modelgo.ai](https://modelgo.ai/?utm_source=modelgo-github&utm_medium=sponsorship&utm_content=org-profile&campaign_id=modelgo-github&ad_group_id=org-profile) 控制台创建 Key（以 `mgk_` 开头），再把你正在用的 SDK 指向 ModelGo。

**Python**（官方 `openai` 包）

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.modelgo.ai/v1", api_key=os.environ["MODELGO_API_KEY"])

resp = client.chat.completions.create(
    model="deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "你好"}],
)
print(resp.choices[0].message.content)
```

**Node.js**（官方 `openai` 包）

```javascript
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.modelgo.ai/v1", apiKey: process.env.MODELGO_API_KEY });

const resp = await client.chat.completions.create({
  model: "deepseek-v4.1-flash",
  messages: [{ role: "user", content: "你好" }],
});
console.log(resp.choices[0].message.content);
```

**curl**

```bash
curl https://api.modelgo.ai/v1/chat/completions \
  -H "Authorization: Bearer $MODELGO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash", "messages": [{"role": "user", "content": "你好"}]}'
```

`model` 可以换成 [modelgo.ai/models](https://modelgo.ai/models) 上的任意模型 ID。完整说明见[快速开始](https://modelgo.ai/docs/quickstart/overview)。

### 开源项目

#### 插件

| 仓库 | 说明 |
| --- | --- |
| [**dsh-modelgo-provider**](https://github.com/modelgo/dsh-modelgo-provider) | 在 DeepSeek Harness 的模型选择器里使用 ModelGo 模型。<br>安装：**插件 → 添加插件** → `@model-go/dsh-modelgo-provider` |
| [**workbuddy-modelgo-plugin**](https://github.com/modelgo/workbuddy-modelgo-plugin) | 在腾讯 WorkBuddy 的模型列表里使用 ModelGo 模型。<br>安装：`/plugin marketplace add modelgo/workbuddy-modelgo-plugin` |

#### CLI 与技能

| 仓库 | 说明 |
| --- | --- |
| [**modelgo-cli**](https://github.com/modelgo/modelgo-cli) | ModelGo 官方命令行工具，并给 Claude Code、Trae 等 Agent 装上 ModelGo 技能。<br>安装：`npx @model-go/cli@latest install` |

#### 接入脚本

| 仓库 | 说明 |
| --- | --- |
| [**clients**](https://github.com/modelgo/clients) | AI 编程客户端一键接入脚本，目前支持 pi。<br>安装：见[一键命令](https://github.com/modelgo/clients#quick-start--快速开始) |

在用 Claude Code、Codex、Cursor、Cline、OpenCode？请看分步接入指南：[AI 编程工具](https://modelgo.ai/docs/quickstart/agent-clients)。

### 资源

- 🌐 **官网：**[modelgo.ai](https://modelgo.ai/?utm_source=modelgo-github&utm_medium=sponsorship&utm_content=org-profile&campaign_id=modelgo-github&ad_group_id=org-profile)
- 📚 **文档：**[modelgo.ai/docs](https://modelgo.ai/docs)
- 🧠 **模型与价格：**[modelgo.ai/models](https://modelgo.ai/models)
- 📝 **更新日志：**[modelgo.ai/docs/changelog](https://modelgo.ai/docs/changelog)
- 𝕏 **X：**[@ModelGo_AI](https://x.com/ModelGo_AI)
- ✉️ **邮箱：**[feedback@modelgo.com](mailto:feedback@modelgo.com)
- 🐞 **插件有问题？** 请在对应仓库提 issue。

<sub>折扣说明：最高省 70%，相对厂商官方价；实际价格以 modelgo.ai/models 上每个模型的标价为准。</sub>
