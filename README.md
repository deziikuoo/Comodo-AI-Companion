<p align="center">
  <img src="assets/logo.png" alt="Comodo AI Companion" width="240" />
</p>

<h1 align="center">Comodo AI Companion</h1>

<p align="center">
  <em>An always-on-top Windows overlay that sits with you in-game — Gemini chat, soundtrack ID, streaming and social surfaces, and game-aware context without alt-tabbing away.</em>
</p>

<p align="center">
  <a href="https://github.com/deziikuoo/Comodo-AI-Companion/releases/latest"><img src="https://img.shields.io/github/v/release/deziikuoo/Comodo-AI-Companion?label=latest%20release&color=793de1" alt="Latest release" /></a>
  <a href="https://github.com/deziikuoo/Comodo-AI-Companion/releases"><img src="https://img.shields.io/badge/platform-Windows-blue" alt="Windows" /></a>
</p>

---

<h2 align="center">Description</h2>

When I’m in a game, the last thing I want is to Alt-Tab into Discord, a browser, or a wiki just to ask a simple question, look up a track, or find a guide. I wanted something that sits with me while I play — helpful when I need it, and out of the way when I don’t.

**Comodo AI Companion** is that idea as a Windows overlay. It stays on top of your game so you can chat with Comodo Ai. It can pick up what game you’re running for better context, and **Modo Muze** listens to your game audio to identify the soundtrack when a track hits. **Modo TV** and **Modo Media** keep streaming and social sites in the overlay. Plus the usual overlay polish: always-on-top, opacity, auto-hide to a dock, click-through with a recovery hotkey, and in-app updates.

Under the hood it’s a Tauri + React desktop app with small local helpers for game detection and Muze, and a cloud API for chat and a few online features.

This repository is the public home for installs and project info from an independent developer. Grab the latest Windows installer from [Releases](https://github.com/deziikuoo/Comodo-AI-Companion/releases).

Current public build is **0.2.6**. Still early and actively evolving — shared so people can try it out, send feedback, and follow along.

<h3 align="center">Game display mode</h3>

Comodo sits on top of your game the same way a sticky note sits on a window. If the game is in **Fullscreen** (sometimes called **Exclusive Fullscreen**), the game takes over the whole monitor and Windows will not let another app draw on top of it. Comodo can still run, but you will not see it over the game.

For the overlay to stay visible, set the game to one of these instead:

- **Borderless Windowed** (also called **Borderless Fullscreen**, **Fullscreen Windowed**, or **Windowed Fullscreen**) — looks like fullscreen, no window frame. **Best experience.**
- **Windowed** — a normal window with a title bar. The overlay works; you may see the desktop around the game.

Look for this in the game’s **Graphics**, **Video**, or **Display** settings. If you only see “Fullscreen,” check for a second dropdown or an “Exclusive” toggle and turn exclusive off.

---

<h2 align="center">Showcase</h2>

<p align="center">
  <img src="assets/showcase/in-game-chat.png" alt="In-game chat" width="100%" />
</p>

<br />

<p align="center">
  <img src="assets/showcase/modo-muze-listening.png" alt="Modo Muze listening" width="100%" />
</p>

<br />

<p align="center">
  <img src="assets/showcase/modo-muze-live.png" alt="Modo Muze live" width="100%" />
</p>

<br />

<p align="center">
  <img src="assets/showcase/game-detection-menu.png" alt="Game detection menu" width="46%" />
  &emsp;&emsp;
  <img src="assets/showcase/settings.png" alt="Settings" width="46%" />
</p>

---

<h2 align="center">Google Gemini (bring your own key)</h2>

Comodo Ai uses **Google Gemini** on the **free tier**. You create your own API key in [Google AI Studio](https://aistudio.google.com/apikey) and paste it into Comodo once (~2 minute set up, no credit cards, payments, or subscriptions).

<h3 align="center">Quota</h3>

- Google’s free plan typically allows on the order of **~1,500 requests per day** per key (limits can change — check [AI Studio](https://aistudio.google.com/) / Google’s docs for current quotas).
- That allowance is **yours**, tied to your Google account — Comodo doesn’t give you a shared pool of keys.

<h3 align="center">What we don’t store</h3>

- We **never see or store your Google password**. Sign-in happens on Google’s site.
- Your Gemini API key is stored **only on your PC** (OS keychain), not in this public repo and not as a Comodo-owned cloud secret.
- Chat is sent through Comodo’s cloud API to Google so the model can answer; we don’t keep your Google login credentials.
- Install / uninstall telemetry sends only an anonymous install ID, app version, and OS/arch — not chat contents or your API key.

You can delete or replace the key anytime in AI Studio and in Comodo’s settings.

---

<h2 align="center">Live Features</h2>

### Overlay shell

- Always-on-top frameless window: drag, resize, minimize, close
- Light / dark color mode, opacity, and saved position / size presets
- Auto-hide to a side docker icon, with a configurable delay and recovery hotkey
- Click-through mode so mouse input reaches the game
- In-app updates from this repo (`Settings → Support → Check for updates`)
- Boot splash and first-run Gemini setup

### Comodo Ai chat

- Multi-thread chat (“New Agent” + history), streaming replies
- Game-aware answers using the detected or selected title
- Image attachments (drag, paste, file picker) and **Screenshot Ask** (hotkey / camera button)
- Lore companion mode with spoiler levels: Off / Light / On
- Auto thread titles, rolling history summarize, thumbs feedback
- Export a thread as Markdown or JSON

### Game detection & Focus

- Auto-detect the running game (process scan) plus catalog search and cover art
- Manual game picker and override
- Focus profiles: Casual, Story / Immersion, Ranked Focus, Minimal
- Pin a profile to a game; Ranked Focus can close Modo TV mid-session

### Modo Muze (soundtrack ID)

- Identifies the track playing from game audio (loopback + Shazam)
- Session Playlist with listen counts
- Now Playing banner, share card (copy / save PNG, Spotify / Apple links)
- Session Diary: archived play sessions, export Markdown / JSON
- Separate Muze docker icon while you play

### Modo TV

- Provider hub: **YouTube**, Netflix, Hulu, Crunchyroll, Max, Disney+, Prime Video, Tubi
- YouTube search, URL paste, recent history, in-app watch, and **floating PiP**

### Modo Media

- Isolated in-app browsers for Instagram, TikTok, YouTube, Discord, Threads, X, and Reddit

### Settings & support

- Display, Position, Size, Behavior, Chat, Support, and Provider tabs
- In-app support feedback (creates a GitHub issue + email)

---

<h2 align="center">In development</h2>

Coded or partly shipped, but **not** ready to treat as finished.

- **DRM pop-out PiP** — popping Netflix / Hulu / etc. into a floating window still shows a **black video** (audio can keep playing). YouTube PiP is the working pop-out path.
- **DRM provider QA** — in-app login / browse / playback still being validated per service. Some sites may block, challenge, or refuse hardware DRM in WebView2.
- **Related videos / “Find video” from chat** — the UI exists; packaged installs may not get search results until that path is wired through the cloud API.
- **Whisper cards** — built and opt-in, default **off**. Quiet session tips (playlist, diary, game switch). Still being tuned so they stay out of the way.
- **Voice input** — mic path exists behind a build flag; not shown in the public installer.
- **Local soundtrack library (Spectra / OST ingest)** — parked. Live ID uses Shazam, not a local fingerprint DB.

---

<h2 align="center">Planned</h2>

Not built yet.

- **Live snapshot advice** — optional armed snapshots of the game window for short, labeled tips (not Coach)
- **Screen-record bursts** — 2–5s capture when a single frame isn’t enough (only if a native spike stays stable)
- **Coach** — game-specific advice with a confidence gate. Ships only when accuracy is good enough for at least one title
- **Deeper Muze discovery** — artist pages, related tracks, charts, lyrics / track facts (data exists; no UI yet)
- **Smoother video-guide flow** from chat (cloud search + watch, without the current local-helper gap)
- **Voice input** as a shipped, tested WebView2 feature
- Overlay accessibility and first-run polish from early-user feedback

---

<h2 align="center">Install guide</h2>

<h3 align="center">Requirements</h3>

- **Windows 10/11** (64-bit)
- Network access for chat / updates (and Muze recognition when identifying tracks)
- A free **Google Gemini API key** if you want Comodo Ai chat (optional to try the shell)
- Your own accounts for Modo TV / Modo Media sites you want to use

<h3 align="center">Steps</h3>

1. Open **[Releases](https://github.com/deziikuoo/Comodo-AI-Companion/releases/latest)**.
2. Download the latest **`Comodo AI Companion_*_x64-setup.exe`**.
3. Run the installer and follow the wizard.
4. Launch **Comodo AI Companion**.
5. When prompted (or later in **Settings**), connect free Gemini / Comodo Ai and paste your key from [Google AI Studio](https://aistudio.google.com/apikey).

<h3 align="center">Notes</h3>

- Windows **SmartScreen** may warn on first run until a paid code-signing certificate is in place — choose *More info* → *Run anyway* if you trust the download from this repo.
- Closing the app stops **local** helpers on your machine; it does not shut down shared cloud infrastructure for everyone.
- Existing installs (0.2.2+) can use **Settings → Support → Check for updates**.
- Use **Borderless Windowed** (or Windowed) in the game — not exclusive Fullscreen — or Comodo will sit behind the game.

---

<h2 align="center">About the developer</h2>

<div align="center">

| | |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name** | Dawan Rashad Wright — Sensophy |
| **Role** | Indie developer — design, product, and engineering |
| **Links** | [GitHub](https://github.com/deziikuoo) · [LinkedIn](https://www.linkedin.com/in/dawan-wright/) · [Buy Me a Coffee](https://buymeacoffee.com/deziikuoo) |
| **Contact** | [ifdawanprintqualified14@gmail.com](mailto:ifdawanprintqualified14@gmail.com) |

</div>

---

<h2 align="center">License</h2>

<p align="center">
  Proprietary. <strong>Not open source.</strong><br />
  © Dawan Rashad Wright. All rights reserved. See <a href="LICENSE">LICENSE</a>.
</p>

<p align="center">
  You may download and use the released Windows installer from this repository’s Releases. Source code is not licensed for copying, modification, or redistribution.
</p>
