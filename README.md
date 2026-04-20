🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

<div align="center">

# 🎱 Soc Ops

### Social Bingo for in-person mixers — powered by GitHub Copilot

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![HTMX](https://img.shields.io/badge/HTMX-2.0-3D72D7?logo=htmx&logoColor=white)](https://htmx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

*Break the ice. Find your people. Get five in a row.*

</div>

---

## 🎮 What is Soc Ops?

Soc Ops is a **Social Bingo** web app built for live in-person events. Each player gets a randomised 5×5 bingo card filled with fun prompts — *"bikes to work"*, *"speaks more than 2 languages"*, *"can juggle"* — and races to find real people who match them. First to five in a row wins!

But it's more than a game: Soc Ops is the **project you'll transform** during this hands-on workshop. Starting from a working-but-plain app, you'll use **VS Code Agent Mode** and **GitHub Copilot** to redesign the UI, create custom AI agents, and ship new features — all without writing a single line of code by hand.

---

## 🧠 What You'll Learn

| # | Skill | Description |
|---|-------|-------------|
| 1 | **Context Engineering** | Teach AI your codebase with custom instructions |
| 2 | **Agentic Primitives** | Copilot CLI sessions, cloud agents & custom workflows |
| 3 | **Design-First Development** | Let AI iterate on UI while you guide the vision |
| 4 | **Test-Driven Development** | Use TDD agents to build reliable features fast |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3.13 |
| Web Framework | FastAPI + Jinja2 |
| Interactivity | HTMX (no build step!) |
| Package Manager | [uv](https://github.com/astral-sh/uv) |
| Dev Environment | VS Code DevContainer |

---

## ⚡ Quick Start

```bash
# 1. Install dependencies
uv sync

# 2. Run the dev server
uv run uvicorn app.main:app --reload --reload-dir app --host 0.0.0.0 --port 8000
```

Then open **http://localhost:8000** and start playing. 🎉

> 💡 **Tip:** Use the included **DevContainer** for a fully pre-configured environment — no local Python setup required!

---

## 📚 Lab Guide

| Part | Title | Time |
|------|-------|------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | — |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | 15 min |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | 15 min |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | 10 min |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | 20 min |

> 📝 Lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

**Total time: ~1 hour · Level: Intermediate**

---

## 🚀 Getting Started

Head to **[Part 00: Overview](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview)** for prerequisites and setup instructions.

**Prerequisites checklist:**
- [ ] VS Code **v1.107+**
- [ ] **GitHub Copilot** active (Free, Pro, Business, or Enterprise)
- [ ] Python 3.13 & `uv` installed (or use the DevContainer)

> ⚠️ **Free-tier Copilot users:** Cloud Agents are not available on free-tier plans. The workshop provides alternative instructions wherever Cloud Agents are used.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. This project follows the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
