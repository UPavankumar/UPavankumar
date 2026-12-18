# Pavan Kumar

I build AI systems that run real operations: an email agent that handles 100+ inbound leads a day, a multi-tenant e-invoicing pipeline filing 2,000+ documents a month, and a real-time voice assistant.

Business Analyst at Envision Beyond, Bengaluru. B.E. Computer Science (Data Science), MVJ College of Engineering, 2024.

[Portfolio](https://pavan-kumar.is-a.dev/) · [LinkedIn](https://linkedin.com/in/u-pavankumar) · [pavan.aidev@gmail.com](mailto:pavan.aidev@gmail.com)

## What I've built

### Inbound lead agent · Envision Beyond

Mail lands in a shared Outlook inbox. The agent reads it through Microsoft Graph, separates real leads from everything else, researches the sender's company, writes the reply as an Outlook draft for a person to send, assigns the lead round-robin within region and seniority, and keeps PostgreSQL and Odoo in sync.
`Python` `Microsoft Graph` `PostgreSQL` `Odoo` `Groq LLaMA` · 100+ emails a day.

### Multi-tenant e-invoicing · Envision Beyond

Invoices, credit notes and debit notes arrive as PDFs and spreadsheets. The pipeline extracts the fields, reconciles line items, tax and totals, validates against the Malaysian LHDN e-Invoice schema and files with MyInvois. Tenants are isolated down to credentials and configuration, and every step is idempotent so a replayed email never files twice.
`Python` `OAuth 2.0` `Microsoft Graph` `PostgreSQL` · 2,000+ documents a month.

### Aria, real-time voice assistant

Pipecat and WebRTC carry the audio; Whisper transcribes, LLaMA answers from a knowledge base, ElevenLabs speaks. Each stage streams into the next so the caller hears the first words early, an interruption stops the reply mid-sentence, and a stalled provider falls back instead of freezing the call.
`Python` `Pipecat` `WebRTC` `Groq Whisper` `LLaMA 3.1`

### Content and SEO engine · Envision Beyond

Topic and keyword research, a brief built on search intent, prompt-engineered drafts, a deterministic quality gate, then publishing and tracking. It ran on an enterprise site I built that scores 100 for performance. Qualified inbound leads inside 30 days, and first-page Google rankings for commercial keywords in two months.

### Earlier · Spire Technologies, data analyst internship

Python and SQL pipelines over 100K+ records, and Power BI recruitment reporting that cut turnaround by 15%.

## Repositories

| Repo | What it is |
|---|---|
| [discord-insights](https://github.com/UPavankumar/discord-insights) | Ask a Discord analytics dataset in plain English. The model writes SQL, a sqlglot guard allows only single SELECTs on six whitelisted tables, and four model tiers fall back to a deterministic engine. FastAPI, PostgreSQL, React. |
| [hedera-enterprise-agent](https://github.com/UPavankumar/hedera-enterprise-agent) | Accounts-payable agent on Hedera testnet: extract an invoice, write an immutable audit record to HCS, transfer HBAR, notify through a custom Hedera Agent Kit plugin. |
| [oauth-path](https://github.com/UPavankumar/oauth-path) | Setup and approval guides for 78 provider OAuth apps, plus live generation that writes a guide from fetched documentation only. |
| [Portfolio_Assistant](https://github.com/UPavankumar/Portfolio_Assistant) | Streamlit assistant that answers questions about my work from a single Markdown knowledge base. It runs on my portfolio site as Alfred. |
| [sagepilot-order-supervisor](https://github.com/UPavankumar/sagepilot-order-supervisor) | Late-parcel follow-up agent: courier webhook in, one drafted customer message out for human approval, exactly one owner, timers and escalation, full trace. 14 tests, standard library only. |
| [sweety](https://github.com/UPavankumar/sweety) | Blood glucose tracker: Node and Express, PostgreSQL, React, JWT auth, with a Jest suite over auth, validation, CRUD and reports. |

## Open source

Open pull requests in [txtai](https://github.com/neuml/txtai/pull/1937) (TF-IDF term-index stats on delete), [crewAI](https://github.com/crewAIInc/crewAI) (XML file encoding, negative `max_rpm`), llama_index and dspy.

## Stack

Python, SQL, FastAPI, PostgreSQL, React · LLM agents, RAG, prompt engineering, voice AI (Pipecat, Whisper) · Microsoft Graph, OAuth 2.0, Odoo, REST, SSE · Docker, AWS (EC2, S3), Power BI, Git
