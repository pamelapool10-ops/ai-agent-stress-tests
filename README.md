# AI Agent Stress-Testing Scenario Library

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![LangChain](https://img.shields.io/badge/LangChain-0.2+-green)
![Scenarios](https://img.shields.io/badge/Scenarios-250%2B-purple)

A curated library of **250+ richly-layered, multi-step task scenarios** designed to stress-test autonomous LLM agents and expose their reasoning failure modes.

---

## 🔍 What It Does

Autonomous AI agents are increasingly deployed in real workflows — but most benchmarks test simple, single-step tasks. Real-world agent failures happen in complex, ambiguous, multi-step situations. This library simulates exactly those.

**Scenario categories:**
- 📧 **Email Triage** — conflicting priorities, ambiguous urgency, missing context
- 📅 **Calendar Conflict Resolution** — overlapping meetings, time zone errors, chain-reaction rescheduling
- 📁 **Document Retrieval** — multi-hop search, partial matches, stale documents
- 🤝 **Multi-Party Negotiation** — competing stakeholder goals, implicit constraints
- 🔀 **Cross-Tool Reasoning** — tasks requiring coordinated use of email + calendar + docs

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Scenario authoring | Python, Jinja2 templating |
| Schema validation | JSON Schema, Pydantic |
| Agent framework | LangChain, OpenAI API |
| Simulated environments | Synthetic Gmail, Slack, Google Calendar, Drive |
| Scoring harness | Python (automated rubric evaluation) |

---

## 📂 Project Structure
ai-agent-stress-tests/
├── scenarios/
│   ├── email_triage/       # 60+ email scenarios
│   ├── calendar/           # 50+ scheduling scenarios
│   ├── document_retrieval/ # 70+ document search scenarios
│   ├── negotiation/        # 40+ multi-party scenarios
│   └── cross_tool/         # 30+ cross-tool scenarios
├── environments/
│   ├── synthetic_gmail.py
│   ├── synthetic_calendar.py
│   └── synthetic_drive.py
├── evaluator/
│   ├── rubrics/            # Scoring rubrics per scenario type
│   └── harness.py          # Automated scoring
└── README.md
