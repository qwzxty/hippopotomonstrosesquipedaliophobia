# 🐝 Spelling Bee — hippopotomonstrosesquipedaliophobia.gg

A collection of fun word games, built by a dad and his 12-year-old son. First up:
**Spelling Bee** — a multiplayer, turn-based spelling game where you hear a word spoken aloud,
then type its spelling before a 10-second timer. Spell it wrong and you're eliminated; the last
speller standing wins a crown. Multi-language from day one: **English, Spanish, Swedish**.

## Gameplay

- Hear the word once (Web Speech / TTS) — no repeat.
- Everyone hears the word and sees its definition; only the active player types.
- 10 seconds per turn. Accents must match. Wrong or too slow → eliminated.
- Online rooms auto-fill with **bots** after 20s so games always feel full.
- First to 3 crowns wins the **match** → end-of-game stats (WPM, streaks, longest word…).

## Look & feel

A cozy, immersive **2.5D isometric world** (Monument Valley style) with charming **bee/bug
avatars** tinted by player color.

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | React + Vite + TypeScript + Tailwind |
| World/render | PixiJS (2.5D isometric) |
| Realtime | PartyKit (Cloudflare Durable Objects) |
| Auth + profiles | Supabase (email/password + Google, Postgres stats) |
| Audio | Web Speech API (pre-generated audio later) |
| Hosting | Cloudflare Pages |

## Docs

- [`docs/specs/spelling-bee-v1.md`](docs/specs/spelling-bee-v1.md) — full v1 spec (rules, architecture, realtime protocol, stats).
- [`docs/design/claude-design-brief.md`](docs/design/claude-design-brief.md) — Claude Design prompt pack for the visual design.

## Status

🚧 Early design phase — spec and art direction locked, visuals next, then build.
