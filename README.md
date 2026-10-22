# 🐆 Panther Intelligence Bot v3.0

A Telegram bot that packs an AI assistant, OSINT utilities and cybersecurity
simulation demos into one chat dashboard. Built with Python and
pyTelegramBot — part toolkit, part training ground.

## 🎛️ Modules (all on the chat dashboard)

| Module | Command | Kya karta hai (verified from code) |
|---|---|---|
| 🤖 Ask AI | `/ask <question>` | Google Gemini Pro se live Q&A — chat me hi AI analysis |
| 🌍 IP Tracer | `/ip <address>` | Real IP geolocation — country, city, ISP, coordinates (public ip-api.com ke through; address na do to `8.8.8.8` default) |
| 🔐 Password Gen | `/pass` | 16-character random password (letters + digits + `!@#$%^&*`) |
| 🕵️ Synthetic Identity | `/fakeid` | Dev/testing ke liye random test identity (Faker, en_IN) — name, email, job, test card number, address. Ye data randomly generated hai, kisi real insaan ka nahi |
| 🔏 Encode / Decode | `/encrypt <text>` · `/decrypt <code>` | Base64 text encode/decode utility. (Note: bot isse "AES-256 (Simulated)" label karta hai — asal me ye Base64 hai, real cryptography nahi) |
| 💀 Breach Sim | `/hack <name>` · `/ddos <url>` | Scripted chat animations only — "bypassing firewall", "packet load 100%" jaise steps sirf messages hain, inme koi real request ya attack capability nahi hai |

Dashboard par 6 buttons bhi hain: Ask AI, IP Tracer, Password Gen,
QR Generator, Fake Identity, Breach Sim.
**Note:** QR Generator button abhi `/qr` se connected nahi hai —
code me "Feature under maintenance" likha hai.

## ⚙️ Setup

```bash
git clone https://github.com/samir07niu/Panther-Intelligence-bot.git
cd Panther-Intelligence-bot
pip install -r requirements.txt
```

1. Telegram me [@BotFather](https://t.me/BotFather) se apna bot token lo.
2. [Google AI Studio](https://aistudio.google.com/) se Gemini API key lo.
3. `panther_intelligence.py` me `BOT_TOKEN` aur `API_KEY_GEMINI` ke
   placeholder values ko apni keys se badlo —
   **real keys ko kabhi GitHub par commit mat karo, environment variables use karo.**
4. `python panther_intelligence.py` — startup par
   `[SYSTEM] Panther Intelligence v3.0 is Online...` print hoga.

## 🧰 Tech Stack

- **Python** — `pyTelegramBot` (Telegram bot framework)
- **Google Gemini Pro** (`google-generativeai`) — AI assistant module
- **Faker** (en_IN locale) — synthetic test identities
- **requests** — IP geolocation via public ip-api.com

> **Housekeeping note:** repo me purana `requirement.txt` (misspelled) abhi
> bhi hai — uski jagah `requirements.txt` standard naam se aa gayi hai
> (contents same: pyTelegramBot, google-generativeai, faker, requests).
> Purani file web UI se delete ki ja sakti hai.

## ⚠️ Disclaimer

**Educational & simulation purposes only.** `/hack` aur `/ddos`
commands koi real cyber attack ya network stress test perform nahi karte —
ye sirf visual/chat simulations hain. Fake identity data randomly generated
hai, testing fixtures ke liye. Kisi bhi misuse ki responsibility user ki hai.

---

**Developer:** Samir Raja (Panther) · 🐆 v3.0
