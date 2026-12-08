<div align="center">

<img alt="whiterain 在细雨窗边的 AI Agent 像素工坊" src="./assets/whiterain-studio-banner.jpg" width="100%" />

<p>
  <img alt="AI Agent Builder" src="https://img.shields.io/badge/WHITERAIN-AI%20AGENT%20BUILDER-5B8FB9?style=for-the-badge&labelColor=F7F3EA" />
  <img alt="Deterministic Systems" src="https://img.shields.io/badge/FOCUS-DETERMINISTIC%20SYSTEMS-6BBF9B?style=for-the-badge&labelColor=F7F3EA" />
  <img alt="Multi-Agent & RAG" src="https://img.shields.io/badge/BUILDING-MULTI--AGENT%20%26%20RAG-E5A34C?style=for-the-badge&labelColor=F7F3EA" />
</p>

</div>

## 你好，我是 whiterain

我的核心方向是 **AI Agent 开发**：构建能够拆解规划、调用工具、沉淀长期记忆、校验约束边界，并把意图可靠转化为结果的系统。

我是 [WayPoint](https://github.com/freewhiterain/Waypoint)、[LockOffer](https://github.com/freewhiterain/lockoffer) 与 [Loom](https://github.com/freewhiterain/Loom) 的作者，持续围绕多 Agent 编排、确定性记忆与工具闭环，通过务实的工程实践把智能体做成真正能干活的软件。

## 我在折腾的方向

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Multi-Agent 编排</h3>
      <p>多子 Agent 并行调研、状态图流转、意图澄清与约束校验，让复杂任务拆解得清晰可控。</p>
    </td>
    <td width="33%" valign="top">
      <h3>确定性记忆与 RAG</h3>
      <p>证据驱动的长期记忆、混合检索（Vector + Keyword / RRF）、强制引用溯源与防幻觉 Diff。</p>
    </td>
    <td width="33%" valign="top">
      <h3>Agent Harness 闭环</h3>
      <p>把大模型、本地工具、MCP 协议与流式交互粘合起来，打磨能真正干活的工程工具。</p>
    </td>
  </tr>
</table>

## Visual Log · 工程切片

<table>
  <tr>
    <td width="33%" valign="top">
      <img alt="五个小机器人协同规划多 Agent 节点图" src="./assets/card-multi-agent.jpg" width="100%" />
      <p align="center"><code>multi-agent orchestration</code></p>
    </td>
    <td width="33%" valign="top">
      <img alt="小机器人将证据记忆卡片归档到确定性记忆库" src="./assets/card-grounded-memory.jpg" width="100%" />
      <p align="center"><code>evidence-grounded memory</code></p>
    </td>
    <td width="33%" valign="top">
      <img alt="小机器人在终端前驱动工具闭环循环" src="./assets/card-tool-loop.jpg" width="100%" />
      <p align="center"><code>close the tool loop</code></p>
    </td>
  </tr>
</table>

## 精选项目 · Featured Builds

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>MULTI-AGENT TRAVEL PLANNER</sub>
      <h3><a href="https://github.com/freewhiterain/Waypoint">WayPoint</a></h3>
      <p>基于 LangGraph 的多 Agent 旅行规划系统。5 路子 Agent 并行调研景点、住宿、美食、天气与交通，由「LLM 选点 + 算法排程 + 约束校验」生成真实可达的逐日地图路线。</p>
      <p><code>Python</code> <code>LangGraph</code> <code>TypeScript</code></p>
      <a href="https://github.com/freewhiterain/Waypoint"><img alt="WayPoint Stars" src="https://img.shields.io/github/stars/freewhiterain/Waypoint?style=flat-square&logo=github&logoColor=2B3340&labelColor=F7F3EA&color=5B8FB9" /></a>
    </td>
    <td width="50%" valign="top">
      <sub>AI CAREER COPILOT</sub>
      <h3><a href="https://github.com/freewhiterain/lockoffer">LockOffer</a></h3>
      <p>AI 求职副驾驶。包含 5 层证据驱动的确定性长期记忆、防幻觉 inline Diff 简历工坊、语音模拟面试复盘与 48h 面试冲刺包。</p>
      <p><code>Next.js</code> <code>Python</code> <code>pgvector</code> <code>RAG</code></p>
      <a href="https://github.com/freewhiterain/lockoffer"><img alt="LockOffer" src="https://img.shields.io/badge/View%20Repo-LockOffer-6BBF9B?style=flat-square&logo=github&logoColor=2B3340&labelColor=F7F3EA" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>TERMINAL CODING AGENT</sub>
      <h3><a href="https://github.com/freewhiterain/Loom">Loom (ZeroCode)</a></h3>
      <p>自研终端 AI 编程助手。把大模型 API 与本地工具通过清晰循环粘合，集成 Tree-sitter 代码分析、Textual TUI 与 MCP / ACP 协议。</p>
      <p><code>Python</code> <code>Textual</code> <code>MCP</code> <code>Tree-sitter</code></p>
      <a href="https://github.com/freewhiterain/Loom"><img alt="Loom" src="https://img.shields.io/badge/View%20Repo-Loom-5B8FB9?style=flat-square&logo=github&logoColor=2B3340&labelColor=F7F3EA" /></a>
    </td>
    <td width="50%" valign="top">
      <sub>VIRTUAL PERSONA FRAMEWORK</sub>
      <h3><a href="https://github.com/freewhiterain/persona">persona</a></h3>
      <p>轻量级虚拟人格多 Agent 对话框架。支持拟人分段延迟与打断重答、多路召回自更新记忆、好感度情绪演化及主动发起话题。</p>
      <p><code>Python</code> <code>Multi-Agent</code> <code>Memory</code></p>
      <a href="https://github.com/freewhiterain/persona"><img alt="persona" src="https://img.shields.io/badge/View%20Repo-persona-E5A34C?style=flat-square&logo=github&logoColor=2B3340&labelColor=F7F3EA" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>ENTERPRISE RAG ASSISTANT</sub>
      <h3><a href="https://github.com/freewhiterain/susu-ai">susu-ai · 小苏</a></h3>
      <p>企业内部知识库 RAG 智能助手。支持多格式文档增量索引、强制引用溯源、多轮工具编排、Token 成本核算与钉钉 IM 接入。</p>
      <p><code>FastAPI</code> <code>RAG</code> <code>SSE</code> <code>TypeScript</code></p>
      <a href="https://github.com/freewhiterain/susu-ai"><img alt="susu-ai" src="https://img.shields.io/badge/View%20Repo-susu--ai-6BBF9B?style=flat-square&logo=github&logoColor=2B3340&labelColor=F7F3EA" /></a>
    </td>
    <td width="50%" valign="top">
      <sub>LOCAL MULTIMODAL SUITE</sub>
      <h3><a href="https://github.com/freewhiterain/local-multimodal-ai">local-multimodal-ai</a></h3>
      <p>本地化多模态 AI 服务平台，一站式集成 ASR、TTS、说话人分离、OCR、对话、摘要与翻译能力。</p>
      <p><code>Python</code> <code>FastAPI</code> <code>ASR / TTS</code> <code>OCR</code></p>
      <a href="https://github.com/freewhiterain/local-multimodal-ai"><img alt="local-multimodal-ai" src="https://img.shields.io/badge/View%20Repo-local--multimodal--ai-5B8FB9?style=flat-square&logo=github&logoColor=2B3340&labelColor=F7F3EA" /></a>
    </td>
  </tr>
</table>

## 常用技术栈 · Toolbox

- **Languages** &nbsp; `Python` · `TypeScript` · `SQL`
- **AI & Agents** &nbsp; `LangGraph` · `MCP` · `RAG` · `pgvector` · `Tree-sitter`
- **Backend & Web** &nbsp; `FastAPI` · `Next.js` · `React` · `Tailwind CSS` · `PostgreSQL`
- **Workflow** &nbsp; `uv` · `Git` · `Docker` · `Playwright`

## Contribution Trail

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/freewhiterain/freewhiterain/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/freewhiterain/freewhiterain/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/freewhiterain/freewhiterain/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

<div align="center">

<sub>让代码守住确定性，让模型释放想象力 · Keep it grounded. Keep building.</sub>

</div>
