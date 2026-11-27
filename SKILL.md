---
name: trend-research
description: >
  Investigación de tendencias multiplataforma sin API keys: busca simultáneamente en X (Twitter), Reddit, YouTube, GitHub, V2EX, Hacker News y la web general un tema dado, cruza señales y genera un informe consolidado único guardado en ~/Documentos/tendencias/.
---

# Trend Research & Multi-Platform Signal Fusion

Purpose: Conduct a multi-platform trend and tool discovery investigation on any topic (e.g., "best repos to build a Jarvis", "AI voice assistants", "agentic frameworks") without requiring paid API keys, and produce a unified intelligence briefing.

## The Investigative Workflow

When the user asks to investigate trending topics, tools, repositories, or culture signals across platforms, follow this 4-step workflow:

### Step 1: Scope & Decomposition
- Parse the user's query into search terms, keywords, and target entities (e.g., github repos, social buzz, video tutorials).
- Define the research window (default: past week / month).
- Inform the user: *"Iniciando investigación multiplataforma sobre: [tema] 🔍"*

### Step 2: Multi-Platform Parallel Collection
Run queries across available channels using `agent-reach` and standard search tools:
1. **GitHub & Dev Repos:**
   - Run `agent-reach github search "<topic>"` to find top repositories, stars, and recent updates.
2. **Reddit (Community Discussions & Sentiment):**
   - Run `agent-reach reddit search "<topic>"` to mine authentic user discussions, upvoted comments, and pain points.
3. **Twitter / X (Real-time Chatter & Viral Signals):**
   - Run `agent-reach twitter search "<topic>"` to check what thought leaders or viral threads are discussing.
4. **YouTube (Tutorials, Demos & Video Angles):**
   - Run `agent-reach youtube search "<topic>"` to find popular video titles, view counts, and feature breakdowns.
5. **V2EX & Tech Forums (Developer Trends):**
   - Run `agent-reach v2ex hot` or search to capture developer community pulse.
6. **Web General & News:**
   - Use `websearch` for recent articles, product launches, and blog posts (`"<topic> 2026"` or site-specific searches like `site:techcrunch.com`).

*Note on errors / missing channels:* If a channel returns rate limits or needs login (e.g., Twitter/X if unauthenticated), gracefully fall back to public web search results (`--backend public-web` or `websearch`) without failing the entire investigation.

### Step 3: Signal Fusion & Cross-Validation
- **The Overlap Rule:** A tool or trend matters most when it appears across multiple surfaces (e.g., a GitHub repo that is also being discussed on Reddit and demoed on YouTube).
- Separate raw hype from verified utility.
- Categorize findings into:
  1. *Top Open Source Repos / Tools* (with stars, use cases, and why they matter)
  2. *Community Sentiment & Pain Points* (from Reddit/X)
  3. *Emerging Formats / Use Cases* (from YouTube/Web)

### Step 4: Report Generation & Storage
- Create the output directory if it doesn't exist: `mkdir -p ~/Documentos/tendencias`
- Write a clean, structured Markdown report with the filename: `~/Documentos/tendencias/<topic-slug>-<YYYY-MM-DD>.md`
- The report structure must include:
  - **Resumen Ejecutivo:** 3-5 bullet points summarizing the core findings.
  - **Top Proyectos / Repositorios:** Curated list with direct links and impact analysis.
  - **Pulso de la Comunidad (Reddit & X):** What users love, hate, or are debating.
  - **Videos y Demos (YouTube):** Key angles and trends.
  - **Conclusión / Recomendación:** Best path forward for adoption or building.

## Rules & Ethics
- **Read-only:** Never attempt to post, comment, like, or authenticate on behalf of the user.
- **Attribution:** Every tool or repo recommendation must cite its source (e.g., GitHub stars, Reddit thread upvotes).
- **Transparency:** If a platform search fails or is rate-limited, explicitly note it in the report rather than fabricating data.
