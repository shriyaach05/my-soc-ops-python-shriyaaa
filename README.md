🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

[![Python 3.13+](https://img.shields.io/badge/python-3.13+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi)](https://fastapi.tiangolo.com/)

# 🎲 Soc Ops

**The icebreaker game that actually works.** Find people who match the questions, get 5 in a row, and make genuine connections at your next event.

Soc Ops brings bingo to your in-person mixers and networking events. It's fast, fun, and gets people talking to strangers in minutes—not hours.

![Soc Ops Game Screenshot](https://via.placeholder.com/800x400/4A90E2/FFFFFF?text=Soc+Ops+Game+Screenshot)

---

## ✨ What Makes It Special

- **🎯 Purpose-Built for Connection** — Questions designed to spark real conversations and find common ground
- **⚡ Quick & Frictionless** — Lightweight web app, play on any device, no setup required beyond a URL
- **🧩 Fully Customizable** — Swap in your own questions, themes, and branding with AI-powered Quiz Master
- **🤖 Agent-Ready** — Built with multi-agent architecture to extend and personalize on the fly

---

## 🎮 How It Works

1. **Start the game** — Player opens the web app on their phone
2. **Find matches** — Match other attendees with the questions on their card
3. **Get signatures** — Collect their initials to confirm the match
4. **Win** — First to 5 in a row shouts "Soc Ops!" and celebrates

---

## 🚀 Get Started in Minutes

### Play Now

```bash
# Start the development server
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Then open `http://localhost:8000` in your browser.

### Or Deploy to Production

Runs on FastAPI with minimal dependencies. Deploy anywhere Python runs.

---

## 📚 Learn & Build

Want to extend Soc Ops or learn how it's built? Follow the interactive lab guide:

| Part | Focus |
|------|-------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Project Overview & Prerequisites |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend Development |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Build a Custom Quiz Master |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development Patterns |

> 📖 Prefer local? All lab guides are also available in the [`workshop/`](workshop/) folder for offline reading.

---

## 🛠 Tech Stack

- **Backend** — FastAPI + Uvicorn
- **Frontend** — Jinja2 templates + HTMX for interactivity
- **Runtime** — Python 3.13+
- **AI Integration** — Multi-agent architecture for extensibility

---

## 📝 Contributing

We'd love your contributions! Check out [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

Licensed under the [MIT License](LICENSE).
