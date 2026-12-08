# Technical Portfolio

I build desktop apps, Telegram bots, API integrations, and Godot prototypes.

This repository collects projects I can show with screenshots and short notes.

---

## Projects

| Project | Type | Stack |
|---|---|---|
| [**Yakata**](#yakata) | Desktop app | Rust, Dioxus, Tokio, Win32 API |
| [**AeroNet**](#aeronet) | Telegram bot | Python, Telegram Bot API, Google Sheets API, SQLite |
| [**Moodcast**](#moodcast) | Telegram bot | Python, Telegram Bot API, aiohttp, Hugging Face, SQLite |
| [**Freedom in Rot: Prologue**](#freedom-in-rot-prologue) | Published game prototype | Godot 4, GDScript, 3D |
| [**Incident 21:37**](#incident-2137) | Game prototype | Godot 4, GDScript, 3D |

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

## Freedom in Rot: Prologue

Short first-person horror prototype published on itch.io.

The build includes first-person interaction, 5 endings, VHS/CRT post-processing, sound design, settings UI, and Russian/English localization.

<p>
  <img src="freedom-in-rot-door.png" alt="Freedom in Rot dark doorway scene" width="49%">
  <img src="freedom-in-rot-menu.png" alt="Freedom in Rot main menu" width="49%">
</p>

Itch.io: https://d-ehrenburg.itch.io/freedom-in-rot

---

## Incident 21:37

Work-in-progress PSX-style horror prototype made in Godot.

The current build includes apartment and street scenes, interactable objects, task text, and an in-game clock.

<p>
  <img src="incident-2137-home.png" alt="Incident 21:37 apartment scene" width="49%">
  <img src="incident-2137-street.png" alt="Incident 21:37 foggy street scene" width="49%">
</p>

---

## Notes

Some screenshots show Russian-language interfaces because the projects were designed for Russian-speaking users.

Yakata is based on kakera by enotan.

Some game screenshots include third-party assets. In Incident 21:37, the apartment scene uses House Interior | PSX Asset Pack by McPato, and the street scene uses PSX Style Urban Stacked Pack by valsekamerplant. Scene setup, interaction logic, UI, game flow, lighting, and Godot implementation are my work.

For Freedom in Rot: Prologue, third-party assets, music, and sound effects are credited inside the game.

---

## Links

- GitHub profile: https://github.com/DamianEhrenburg
- Itch.io profile: https://d-ehrenburg.itch.io
