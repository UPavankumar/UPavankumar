<p align="center">
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/UPavankumar/UPavankumar/main/images/hero-light.svg"/><img src="images/hero.svg" width="100%" alt="Pavan Kumar. Building AI systems at Envision Beyond. I build AI agents, real-time voice AI and automation that runs real operations."/></picture>
</p>

<p align="center">
  <a href="https://pavan-kumar.is-a.dev"><img src="images/buttons/portfolio.svg" height="44" alt="Portfolio"/></a>&nbsp;
  <a href="https://linkedin.com/in/u-pavankumar"><img src="images/buttons/linkedin.svg" height="44" alt="LinkedIn"/></a>&nbsp;
  <a href="mailto:pavan.aidev@gmail.com"><img src="images/buttons/email.svg" height="44" alt="Email pavan.aidev@gmail.com"/></a>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/UPavankumar/UPavankumar/main/images/impact-light.svg"/><img src="images/impact.svg" width="100%" alt="2,000+ financial documents processed per month · 100K+ records through Python–SQL pipelines · 6 AI and ML systems built · 4 LLM fallback layers per answer"/></picture>
</p>

## ⚡ `whoami --verbose`

<p align="center">
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/UPavankumar/UPavankumar/main/images/about-light.svg"/><img src="images/about.svg" width="100%" alt="class PavanKumar(AIEngineer): AI Engineer @ Envision Beyond. Experience: Envision Beyond — e-Invoicing at 2,000+ docs/month, Graph API + Odoo CRM; Spire Technologies — Data Analyst Consultant, Python–SQL pipelines over 100K+ records. Builds AI agents, voice AI, RAG, enterprise ETL, LLM failover. B.E. CS (Data Science), MVJ College of Engineering, 2020–24. Certified: Google Project Management, Google Data Analytics, SUNY Smart Contracts, HackerRank Python, Claude Certified Developer (Foundations)."/></picture>
</p>

## 🚀 What I build

Agents that do real work: an LLM that writes SQL has to be unable to break the database, and an agent that orders food has to respect an allergy before it respects a request. Everything below is public code with a screenshot or a live link.

**[Twiggy Genie](https://github.com/UPavankumar/twiggy-genie)** · [live](https://twiggy-genie-zeta.vercel.app): food ordering agent over 120 restaurants, with the same eight tools exposed to Claude, ChatGPT and Gemini over MCP. Diet, allergens and budget are enforced in code on every tool call. Evals: 28 of 28 tuning, 12 of 12 holdout, and 37 of 40 in the model-only run with zero constraint violations, the three misses being dishes the catalogue does not have in that city; the adversarial pass holds 51 of 52 checks.

**[Discord Insights](https://github.com/UPavankumar/discord-insights)**: conversational analytics over Postgres. Plain English in, and the agent writes a single whitelisted `SELECT` through a sqlglot AST guard, then renders the chart. Four-provider failover ending in an offline engine, so it answers with no API key.

**[Alfred](https://github.com/UPavankumar/Portfolio_Assistant)** · [live](https://portfolio-bot.streamlit.app): a chat assistant grounded in one Markdown knowledge base that answers questions about my work, with hard caps on length and spend and a model fallback chain.

**Also public:** [Order Supervisor](https://github.com/UPavankumar/sagepilot-order-supervisor) (late-parcel agent with human approval, single-owner assignment and a 14-test guardrail suite) · [OAuth Path](https://github.com/UPavankumar/oauth-path) (78 setup guides for provider OAuth apps) · [Hedera AP agent](https://github.com/UPavankumar/hedera-enterprise-agent) (invoice extraction, HCS audit trail, HBAR transfer on testnet).

**At work (private code):** Aria, a real-time voice AI assistant over WebRTC with interruption handling; a multi-tenant e-Invoice pipeline filing 2,000+ Malaysian LHDN documents a month; an AI sales agent that ingests email, researches the company, drafts the reply and syncs the CRM. Written up at [pavan-kumar.is-a.dev](https://pavan-kumar.is-a.dev).

## 🏗️ Under the hood — Discord Insights

An LLM that writes SQL is only useful if it can't hurt the database. Every answer goes through a failover chain of models and a validation layer before anything touches Postgres:

```mermaid
flowchart LR
    Q(["💬 Plain-English question"]) --> O["⚡ FastAPI agent<br/>orchestrator"]
    O <--> LLM
    subgraph LLM ["🧠 LLM failover chain"]
        direction TB
        G["Groq · Llama 3.3 70B"] -->|429 / error| GM["Gemini 2.5 Flash"]
        GM -->|429 / error| OA["GPT-4o-mini"]
        OA -->|429 / error| OFF["Offline rule engine"]
    end
    O --> P["🔌 Auto-discovered plugins<br/>query · chart · summary"]
    P --> V[["🛡️ sqlglot AST guard<br/>SELECT-only · table whitelist"]]
    V -->|safe| DB[("🐘 PostgreSQL<br/>read-only · 500 rows · 5s")]
    V -.->|rejected| X["⛔ blocked"]
    DB --> UI["📡 SSE stream<br/>React + Chart.js"]

    classDef ai fill:#2e1065,stroke:#a78bfa,color:#ede9fe
    classDef guard fill:#052e16,stroke:#3fb950,color:#dcfce7
    classDef io fill:#0c1d33,stroke:#58a6ff,color:#e0f2fe
    classDef bad fill:#3b0a0a,stroke:#f85149,color:#fee2e2
    class G,GM,OA,OFF,O ai
    class V,DB guard
    class Q,P,UI io
    class X bad
    style LLM fill:#0d1117,stroke:#7c3aed,color:#c4b5fd
```

<details>
<summary><b>🎙️ How Aria's voice loop fits together</b></summary>
<br/>

```mermaid
flowchart LR
    U(["🗣️ User speaks"]) -->|WebRTC audio| PC["Pipecat pipeline"]
    PC --> STT["Whisper STT<br/>domain-tuned recognition"]
    STT --> LLM["Groq LLaMA"]
    LLM --> OUT["🔊 Spoken reply"]
    OUT -->|WebRTC audio| U
    U -. "talks over the bot" .-> INT["✋ Interruption handling<br/>stop · listen · respond"]
    INT -.-> PC

    classDef ai fill:#2e1065,stroke:#a78bfa,color:#ede9fe
    classDef io fill:#0c1d33,stroke:#58a6ff,color:#e0f2fe
    class PC,STT,LLM ai
    class U,OUT,INT io
```

</details>

## 🧰 Stack

<p align="center">
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/UPavankumar/UPavankumar/main/images/stack-light.svg"/><img src="images/stack.svg" width="100%" alt="Tech stack — AI & LLMs: Groq LLaMA, Whisper, Pipecat, Gemini, GPT-4o-mini, RAG, AI agents, prompt engineering. Backend & APIs: Python, FastAPI, Pydantic, REST, OAuth 2.0, SSE, WebRTC, React, Streamlit. Data & ML: PostgreSQL, SQL, MongoDB, sqlglot, XGBoost, scikit-learn, Power BI, Chart.js. Infra & integrations: Docker, AWS, Git, GitHub Actions, Microsoft Graph API, Odoo CRM, Firebase."/></picture>
</p>

## 📈 Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/UPavankumar/UPavankumar/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/UPavankumar/UPavankumar/output/github-snake.svg"/>
    <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/UPavankumar/UPavankumar/output/github-snake-dark.svg"/>
  </picture>
</p>

<p align="center">
  <a href="https://git.io/streak-stats"><picture><source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=UPavankumar&mode=weekly&hide_border=true&border_radius=16&background=FFFFFF&stroke=D0D7DE&ring=7C3AED&fire=7C3AED&currStreakNum=1F2328&sideNums=1F2328&currStreakLabel=7C3AED&sideLabels=59636E&dates=6E7781&card_width=900"/><img src="https://streak-stats.demolab.com?user=UPavankumar&mode=weekly&hide_border=true&border_radius=16&background=0D1117&stroke=30363D&ring=7C3AED&fire=A78BFA&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=A78BFA&sideLabels=8B949E&dates=6E7681&card_width=900" alt="GitHub streak"/></picture></a>
</p>

## 📜 Credentials

- **Claude Certified Developer – Foundations** (Dec 2026)
- Google Project Management (2023)
- Google Data Analytics
- SUNY Smart Contracts (2022)
- HackerRank Python

B.E. Computer Science (Data Science), MVJ College of Engineering, 2020-2024.

---

<p align="center">
  <i>Building autonomous enterprise AI layers that run operations, eliminate manual queues, and scale under strict governance.</i>
  <br/><br/>
  <img src="https://komarev.com/ghpvc/?username=UPavankumar&style=flat-square&color=7C3AED&label=profile+views" alt="Profile views"/>
</p>
