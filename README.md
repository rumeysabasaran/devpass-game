<p align="center">
  <a href="https://devpassgame.vercel.app/"><img src="banner.svg" alt="DevPass — a Passaparola-style word game for developers" width="100%"></a>
</p>

<p align="center">
  <a href="https://devpassgame.vercel.app/"><b>▶ Play now — devpassgame.vercel.app</b></a>
</p>

<p align="center">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white&labelColor=171A20">
  <img alt="TypeScript strict" src="https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white&labelColor=171A20">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white&labelColor=171A20">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind-3-38BDF8?logo=tailwindcss&logoColor=white&labelColor=171A20">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Auth%20·%20Postgres%20·%20Edge-3ECF8E?logo=supabase&logoColor=white&labelColor=171A20">
  <img alt="Vercel" src="https://img.shields.io/badge/Hosted%20on-Vercel-000000?logo=vercel&logoColor=white&labelColor=171A20">
</p>

**DevPass** is a Passaparola-style quiz for developers. Twenty-six letters sit on a ring; for each one you get a clue, and the answer has to **start with that letter**. Three minutes on the clock, combos for answer streaks, a second round for the letters you passed — and every day, the same Rosco for everyone with a public leaderboard.

> 🇹🇷 Yazılımcılar için Passaparola: 26 harf, 3 dakika, 550'den fazla yazılım terimi. Türkçe ve İngilizce oynanabilir. **[Hemen oyna →](https://devpassgame.vercel.app/)**

---

## How to play

1. Each letter on the ring gets a clue — the answer **starts with that letter**.
2. Type the answer, or **pass** and come back to it in the next round.
3. Stuck? Open a **hint** (it costs a few points).
4. Answer in a row to build a **combo** — beat the clock and the leaderboard.

## Why it's fun

- **🎯 Rosco of the day** — everyone gets the same 26 questions. One attempt, a daily streak, and a leaderboard where **the server re-plays your game to verify the score**.
- **🧩 Real-world questions, not textbook trivia** — *"The 'Buy' request reached the server 5 times, yet the card was charged once. What makes this possible?"* Scenario questions sit next to classic definitions.
- **📚 Learn from what you missed** — after the game, the terms you got wrong come back as short cards: what it is, and what's good to know.
- **🔥 Built to come back to** — streaks, a shareable spoiler-free result card (`🟩🟩🟨🟥⬛…`), achievements and per-letter statistics.
- **🌍 Two languages, one game** — switch TR ↔ EN mid-game; the clock, score and letters don't move.

## What's inside

| | |
|---|---|
| **559 questions** | 21 categories and 3 difficulty levels — algorithms, web, mobile, data & AI, cloud, security, Git, game development and more |
| **Two modes** | Classic (3 min, ranked) and Practice (no clock, free hints, explanation after every answer) |
| **Fair answer checking** | case, punctuation and Turkish characters ignored; acronyms and alternatives accepted; a typo-tolerant *"So close!"* second try |
| **Accounts** | GitHub / Google sign-in with playful nicknames (`SleepyCompiler42`) — real names are never shown |

## Highlights

- **Server-verified leaderboard** — the browser sends only what the player did; the server replays the game with the same rules to compute the score and measures the time itself.
- **Pure game engine** — all rules in one UI-independent core; time comes from timestamps, so pausing or switching language never drifts the clock.
- **Automatically tested question bank** — every question is checked for unique answers, the starting letter, both languages, and hints that never give the answer away.
- **Privacy by design** — row-level security on every table, nicknames only on the leaderboard, anonymous statistics.
- **Accessible and calm** — full keyboard play, colour plus icons for every state, reduced-motion support, a minimal dark / light design system.

**Built with** React · TypeScript · Vite · Tailwind CSS · Supabase (Auth, Postgres, Edge Functions) · Vitest · Vercel

---

<p align="center">The source code is private. Questions, ideas or a bug? <a href="https://github.com/rumeysabasaran/devpass-game/issues">Open an issue</a>.</p>
<p align="center">Made with ☕ by <a href="https://github.com/rumeysabasaran">@rumeysabasaran</a></p>
