<div align="center">

  <img src="tea_pot_icon.png" alt="Tea Pot Transcription Bot Logo" width="112" height="112" style="border-radius:24px; box-shadow: 0 10px 25px rgba(16,185,129,0.28);" />

  # Tea Pot Transcription Bot
  ### Real-Time Discord Voice Transcription &bull; Speaker Attribution &bull; Per-Session Threads

  [![Repository](https://img.shields.io/badge/Repository-tea--pot--transcription--bot-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/htxbby313/tea-pot-transcription-bot)
  [![STT Engines](https://img.shields.io/badge/STT-OpenAI%20Whisper%20%7C%20Deepgram%20Nova--2-10B981?style=for-the-badge&logo=openai&logoColor=white)](transcriber.py)
  [![Deployment](https://img.shields.io/badge/Deployment-Docker%20%7C%201--Click%20Launchers-2563EB?style=for-the-badge&logo=docker&logoColor=white)](Dockerfile)
  [![Ownership](https://img.shields.io/badge/Ownership-Privately%20Owned-E05A47?style=for-the-badge)](TERMS.md)

  <p align="center">
    <strong>Explore Tea Pot:</strong> <a href="https://github.com/htxbby313/tea-pot-transcription-bot"><strong>github.com/htxbby313/tea-pot-transcription-bot</strong></a> &bull; <a href="web/index.html"><strong>Landing Page Source</strong></a>
  </p>

</div>

---

## 🧭 About Tea Pot Transcription Bot

**Tea Pot** is a real-time, stenographer-grade Discord voice channel transcription bot that turns live voice conversations into timestamped, speaker-attributed meeting logs, dedicated session threads, and exportable `.txt` minutes.

Built around **audible two-party consent transparency**, dual cloud Speech-to-Text adapters (**OpenAI Whisper** and **Deepgram Nova-2**), tiered retention controls, and a companion web landing page, Tea Pot makes community calls, sprint reviews, and gaming sessions effortless to document and search.

### Transparency & Consent Standard
* **Audible Voice Channel Chime:** Automatically announces *"Tea Pot Transcription is now active in this channel"* upon joining so every participant is informed.
* **Channel Transparency Notice:** Posts an explicit disclosure message inside `#tea-pot-transcripts` at session start.
* **Server-Scoped Session Threads:** Isolates each voice session into its own dedicated public thread (`🫖 [YYYY-MM-DD HH:MM] Channel`) and archives cleanly on disconnect.

---

## ⚡ Core Sections & Signature Features

### 1. Real-Time Speaker-Attributed Voice Transcription
Tea Pot captures live Discord voice frames via a dedicated audio sink, segments speech cleanly, and streams verbatim speaker-attributed lines with timestamps directly into your session thread.

<div align="center">
  <img src="tea_pot_banner.png" alt="Tea Pot Transcription Bot Banner" width="100%" style="border-radius:16px; margin: 12px 0; box-shadow: 0 10px 25px rgba(0,0,0,0.15);" />
  <p><em>Stenographer-grade Discord voice transcription with dual STT engine support and automated meeting exports.</em></p>
</div>

* **Slash Commands & Mentions:** Summon with `/join`, `/transcribe`, or `@Tea Pot join`; control live sessions via `/pause`, `/resume`, `/status`, `/export`, and `/leave`.
* **Dual STT Providers:** Switch cleanly between **OpenAI Whisper** (`whisper-1`) for verbatim accuracy and **Deepgram Nova-2** for low-latency streaming.
* **Auto-Disconnect & Archiving:** Detects empty voice channels, finalizes speaker participation stats, uploads the `.txt` transcript, and archives the thread automatically.

---

### 2. Tiered Retention, Exports & Companion Landing Site
Includes configurable session tier management (`tier_manager.py`), speaker participation metrics, legal notices (`PRIVACY.md`, `TERMS.md`), and a standalone web landing page under `web/`.

* **One-Click Transcript Export:** Generates formatted `.txt` meeting logs with duration and speaker line counts on `/leave` or `/export`.
* **Tiered Retention Engine:** Manages plan tiers and retention rules cleanly across multi-guild deployments.
* **Standalone Web Presence:** Includes responsive HTML/CSS/JS marketing and legal pages (`web/index.html`, `web/privacy.html`, `web/tos.html`).

---

## 🔒 Proprietary Ownership & Intellectual Property

> ### ⚠️ PROPRIETARY NOTICE & ALL RIGHTS RESERVED
> **Tea Pot Transcription Bot**, including its Python bot architecture, audio capture pipeline, session manager, tier controls, branding assets, and companion web pages, is **privately owned by Coleman & Co Holdings LLC**.
>
> **The intellectual property and proprietary rights to these systems belong exclusively to Tay Coleman / Coleman & Co Holdings LLC.**
>
> * **Terms & Privacy:** Refer to [TERMS.md](TERMS.md) and [PRIVACY.md](PRIVACY.md) for usage terms and data handling standards.

---

## 🛠️ Platform Architecture & Quick Start

### Tech Stack
* **Bot & Audio Engine:** Python (`bot.py`, `session_manager.py`, `audio_sink.py`, `announcer.py`, `tier_manager.py`).
* **Speech-to-Text:** OpenAI Whisper API (`whisper-1`) and Deepgram Nova-2 (`transcriber.py`).
* **Web Landing Page:** HTML5, CSS3, Vanilla JavaScript (`web/`).
* **Containers & Launchers:** Docker (`Dockerfile`, `docker-compose.yml`), `start.bat`, `start.sh`.

### Local Development Setup

```powershell
# 1. Clone and enter the repository
git clone https://github.com/htxbby313/tea-pot-transcription-bot.git
cd tea-pot-transcription-bot

# 2. Configure environment variables
Copy-Item .env.example .env

# 3. Launch on Windows (1-Click) or Docker
.\start.bat
# or: docker compose up -d
```

---

## 🌐 Quick Links & Resources

* **GitHub Repository:** [https://github.com/htxbby313/tea-pot-transcription-bot](https://github.com/htxbby313/tea-pot-transcription-bot)
* **Privacy Policy:** [PRIVACY.md](PRIVACY.md)
* **Terms of Service:** [TERMS.md](TERMS.md)
* **Environment Reference:** [.env.example](.env.example)

---

## 🏢 Business & Contact Details

* **Operating Entity:** Coleman & Co Holdings LLC
* **Founder:** Tay Coleman
* **Inquiries:** [colemanantheus@gmail.com](mailto:colemanantheus@gmail.com)

---

<div align="center">
  <sub>&copy; 2026 Coleman &amp; Co Holdings LLC. All Rights Reserved. Built for clear, transparent voice documentation on Discord.</sub>
</div>

