# 🌐 Trend Research Agent Skill

> An open-source, zero-API-key multi-platform trend intelligence skill for AI coding agents (OpenCode, Claude Code, Cursor, and 50+ others).

[![Skills.sh](https://img.shields.io/badge/skills.sh-agent%20skill-blue)](https://skills.sh)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Zero API Keys](https://img.shields.io/badge/API%20Keys-Not%20Required-orange.svg)]()

---

## 🚀 What is Trend Research?

Most AI trend research tools only look at one channel (like GitHub trending) or require expensive paid API keys (Perplexity, Exa, SandBase). 

**Trend Research** is a self-contained agent skill that orchestrates a **multi-platform signal fusion workflow** using free public tools and your agent's built-in readers (`agent-reach` + web search). Given any topic (e.g., *"best open-source repos to build a Jarvis assistant"*, *"AI agent frameworks"*), it simultaneously scans:

- 🐙 **GitHub & Hugging Face:** Top repositories, stars, and recent code updates.
- 👽 **Reddit:** Authentic community discussions, upvoted comments, and real user pain points.
- 🐦 **X (Twitter):** Viral threads, chatter, and thought leader insights.
- ▶️ **YouTube:** Popular video angles, demos, and feature breakdowns.
- 📰 **V2EX & Web General:** Developer forums and fresh industry articles.

It cross-validates the signals (the *overlap rule*: a trend is only real when it appears across multiple platforms) and generates a **unified executive briefing** saved directly to your local workspace (`~/Documentos/tendencias/`).

---

## ✨ Key Features

- **Zero API Keys Required:** Runs entirely on public data, web search, and agent reach tools. No subscriptions or paid keys needed.
- **Cross-Platform Signal Fusion:** Eliminates single-source bias by correlating code velocity (GitHub) with community sentiment (Reddit/X) and practical demos (YouTube).
- **Automated Reporting:** Outputs clean, structured Markdown reports with direct links, star counts, and actionable takeaways.
- **Agent Native:** Works seamlessly out-of-the-box with any agent supporting the open agent skills standard (`npx skills`).

---

## 📦 Installation

Add this skill directly to your AI agent environment using the skills CLI:

```bash
npx skills add iwgwung/trend-research
```

Or clone the repository into your agent skills directory:

```bash
git clone https://github.com/iwgwung/trend-research.git ~/.agents/skills/trend-research
```

---

## 🕹️ How to Use

Once installed, simply ask your AI coding assistant in natural language:

> *"Research current trends and top open-source repositories to build a personal voice assistant / Jarvis."*

> *"What are the breakthrough AI agent frameworks trending across GitHub and Reddit this week?"*

The agent will automatically execute the 4-step workflow:
1. **Decomposition:** Break down your query into targeted search vectors.
2. **Parallel Collection:** Scan GitHub, Reddit, X, YouTube, and web sources.
3. **Signal Cross-Validation:** Filter out hype and isolate validated tools/trends.
4. **Briefing Generation:** Compile and save the structured Markdown report to `~/Documentos/tendencias/`.

---

## 📂 Report Output Structure

Each generated report is structured for immediate clarity:

```markdown
# 📊 Trend Investigation Report: [Topic]
- **Date:** YYYY-MM-DD
- **Channels Analyzed:** GitHub, Reddit, X, YouTube, Web

## 1. Executive Summary
- Core takeaways and momentum indicators.

## 2. Top Open Source Repositories & Tools
- Repo name, star count, core features, and GitHub link.

## 3. Community Sentiment & Debates (Reddit & X)
- What developers love, what frustrates them, and common use cases.

## 4. Demos & Practical Angles (YouTube)
- Emerging workflows and video tutorials.

## 5. Final Recommendation
- Actionable next steps for adoption or building.
```

---

## 🤝 Contributing

Contributions, feature ideas, and improvements are welcome! Feel free to open an issue or submit a pull request.

## 📜 License

Distributed under the **MIT License**. See `LICENSE` for more information.
