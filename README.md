# Agent 学习资源库 · 通往 Harness / Loop 工程师

一份高信噪比的 GitHub 学习清单，面向想成为 **agent-harness / loop 工程师** 的人。按「对这条路线的相关度」分层，而不是照搬 star 榜单 —— 那些「2026 roadmap」里有不少是 AI 批量生成的 SEO 水货，本清单已剔除并标注。

👉 **在线阅读（交互版）**：见本仓库 GitHub Pages。每张卡片可勾选、进度存本地、可按层筛选、深浅色切换。

## 五层结构

| 层 | 主题 | 说明 |
|----|------|------|
| 🎯 Tier 1 | **Harness / Loop 工程** | 最高优先级，直接对口 |
| 🔧 Tier 2 | **从零手写 Agent** | hands-on，读薄抽象源码 + 自己搭 |
| 🧬 Tier 3 | **LLM 内部机制** | 把直觉落到代码 |
| 🗺️ Tier 4 | **2026 AI 工程师技能栈** | 系统性参考，查漏补缺 |
| 📚 Tier 5 | **持续追踪清单** | 订阅式发现 |

## 精选资源

### 🎯 Tier 1 · Harness / Loop 工程（直接对口）
- [walkinglabs/awesome-harness-engineering](https://github.com/walkinglabs/awesome-harness-engineering) — harness 工程主索引（Foundations / Context / Guardrails / Evals / 50+ Benchmarks / Runtimes）
- [humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents) — 生产级 agent 的 12 条原则
- [HumanLayer · Skill Issue: Harness Engineering](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) — 术语与心智模型来源
- [anthropics/claude-cookbooks · patterns/agents](https://github.com/anthropics/claude-cookbooks/tree/main/patterns/agents) + [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)

### 🔧 Tier 2 · 从零手写 Agent
- [huggingface/smolagents](https://github.com/huggingface/smolagents) — ~1000 行的 code-agent 库
- [huggingface/agents-course](https://github.com/huggingface/agents-course) — 官方课程（含中文单元）
- [pguso/ai-agents-from-scratch](https://github.com/pguso/ai-agents-from-scratch) — 本地 LLM、无黑盒
- [nerdai/llm-agents-from-scratch](https://github.com/nerdai/llm-agents-from-scratch) — 覆盖 MCP / Skills / A2A
- [victordibia/designing-multiagent-systems](https://github.com/victordibia/designing-multiagent-systems) — PicoAgents 多智能体

### 🧬 Tier 3 · LLM 内部机制
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) — PyTorch 手写 GPT
- [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) + [Zero to Hero](https://karpathy.ai/zero-to-hero.html)

### 🗺️ Tier 4 · 2026 AI 工程师技能栈
- [chiphuyen/aie-book](https://github.com/chiphuyen/aie-book) — 《AI Engineering》(2025) 配套，最佳单一答案
- [daveebbelaar/ai-cookbook · ai-engineer-2026](https://github.com/daveebbelaar/ai-cookbook/blob/main/roadmaps/ai-engineer-2026.md) — 落地技术栈
- [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer) — 可视化路线图

> ⚠️ 避坑：`Ultimate-AI-Engineer-Roadmap-2026`、`awesome-ai-agents-2026` 这类「2026」新仓库多为 AI 生成 SEO 内容，已刻意剔除。

### 📚 Tier 5 · 持续追踪清单
- [hyp1231/awesome-llm-powered-agent](https://github.com/hyp1231/awesome-llm-powered-agent) — 偏学术
- [kyrolabs/awesome-agents](https://github.com/kyrolabs/awesome-agents) — 框架全景
- [slavakurilyak/awesome-ai-agents](https://github.com/slavakurilyak/awesome-ai-agents) — 300+ 资源

## 🧭 推荐路线

1. **建索引** — 用 awesome-harness-engineering 标出薄弱区（大概率是 Evals 和 Benchmarks）
2. **定框架判断力** — 12-factor-agents + Anthropic patterns/agents 变成你的 checklist
3. **拆源码** — 精读 smolagents（~1000 行看懂一个真 loop）
4. **补短板** — aie-book/resources.md 按章节定点补
5. **动手产出** — 挑一个 benchmark 给自己写的 harness 跑分

---

精选自 2026 年 8 月的检索结果。star 数为快照，会变化。用 ❤️ 与 [Claude Code](https://claude.com/claude-code) 整理。
