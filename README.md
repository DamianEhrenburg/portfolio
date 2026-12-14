# Technical Portfolio

I build desktop apps, Telegram bots, API integrations, and Godot games.

This repository collects projects I can show with screenshots and short notes.

---

## Projects

| Project | Type | Stack |
|---|---|---|
| [**Yakata**](#yakata) | Desktop app | Rust, Dioxus, Tokio, Win32 API |
| [**AeroNet**](#aeronet) | Telegram bot | Python, Telegram Bot API, Google Sheets API, SQLite |
| [**Moodcast**](#moodcast) | Telegram bot | Python, Telegram Bot API, aiohttp, Hugging Face, SQLite |
| [**Cold&nbsp;Recess**](#cold-recess) | Released game | Godot 4, GDScript, 3D |

---

## Yakata

Windows desktop launcher and playtime tracker for visual novels.

The app catalogs local libraries, pulls metadata and covers from VNDB, tracks playtime across child processes and wrappers via Win32 API, and supports Discord Rich Presence.

<p>
  <img src="https://raw.githubusercontent.com/DamianEhrenburg/yakata/main/assets/screenshot.png" alt="Yakata desktop library demo" width="90%">
</p>

Repository: https://github.com/DamianEhrenburg/yakata

---

## AeroNet

Telegram bot built for an internet service provider to collect customer connection applications.

The bot guides the user through a step-by-step form, normalizes phone numbers, stores records in a local SQLite buffer, and syncs submissions to Google Sheets via a background worker.

<p>
  <img src="aeronet-demo.png" alt="AeroNet Telegram bot demo" width="55%">
</p>

Repository: https://github.com/DamianEhrenburg/aeronet

---

## Moodcast

Telegram bot that recommends movies and TV shows from a mood description.

The bot classifies mood and plot themes with a local Hugging Face NLP model, parses genres and negative filters, scores Kinopoisk catalog results, and saves bookmarks to SQLite.

<p>
  <img src="moodcast-demo.png" alt="Moodcast Telegram bot demo" width="55%">
</p>

Repository: https://github.com/DamianEhrenburg/moodcast

---

## Cold Recess

Short first-person psychological horror game published on itch.io.

Built in Godot 4.8 (Forward+), the release includes five behavior-driven endings, two-stage world-space inspection, dynamic blackout and spatial audio states, 4:3 film-grain post-processing, English and Russian localization, and optional local JSONL gameplay telemetry.

<p>
  <img src="cold-recess-corridor.png" alt="Cold Recess foggy school corridor" width="49%">
  <img src="cold-recess-room3b.png" alt="Cold Recess Room 3-B doorway" width="49%">
</p>

Itch.io: https://d-ehrenburg.itch.io/cold-recess

---

## Links

- GitHub profile: https://github.com/DamianEhrenburg
- Itch.io profile: https://d-ehrenburg.itch.io
