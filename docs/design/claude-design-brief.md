# Claude Design brief — Spelling Bee

Copy-paste prompts for **claude.ai/design**. Built from `docs/specs/spelling-bee-v1.md`.
Work top to bottom: establish the design system first, then do one screen at a time and
iterate.

## How to use this

1. Paste **Prompt 0** first — it sets the product + design system. Let Claude Design produce a
   style frame / component sampler.
2. Then paste the screen prompts **one at a time**, in order. After each, iterate in your own
   words ("warmer", "bigger timer", "show it in Swedish").
3. Keep the look consistent: each screen prompt says "use the established design system."

**Important caveat — the world vs the screens.** The immersive isometric lobby is rendered at
runtime with **PixiJS** (a game canvas), which Claude Design can't produce directly. So use
Claude Design for: the **brand/identity**, the **2D HUD + menu screens**, and a **static
"concept frame" illustration** of how the world should look. The living isometric world gets
built in Claude Code from that agreed art direction. Set this expectation as you go.

---

## Prompt 0 — Product + design system (paste first)

> I'm designing **Spelling Bee**, the first game on **hippopotomonstrosesquipedaliophobia.gg**
> — a collection of word games a dad is building with his 12-year-old son. It's a fun,
> multiplayer, turn-based spelling game: you hear a word spoken aloud, then type its spelling
> before a 10-second timer; spell it wrong and you're eliminated; last speller standing wins a
> crown. It runs in the browser on phones, tablets, and desktop, and supports English, Spanish,
> and Swedish.
>
> **Art direction: cozy modern isometric, Monument Valley style.** Warm, serene, premium, and
> friendly to both kids and adults. Rounded architecture, soft long shadows, gentle ambient
> light plus one warm key light, calm pastel-but-saturated palette, lots of negative space.
> Borrow the hand-crafted *craft* and characterful charm of Hollow Knight's creatures, but keep
> everything **light and warm, never dark or moody**.
>
> **Mascot/avatars:** charming little **bee/bug creatures** (ties to "Spelling Bee" and the
> domain). In the game every player uses the **same bee shape, tinted by their chosen color**.
>
> Establish a reusable **design system**:
> - **Palette** (starting point, refine freely): honey/amber `#F7B538` (primary), warm coral
>   `#EE6C4D`, soft teal `#3AAFA9`, plum/violet `#6C5ECF` (also the default avatar color), cream
>   background `#FBF3E4`, warm ink text `#2E2A3B`. Use soft gradients on architectural planes
>   like Monument Valley.
> - **Type**: a friendly rounded display face for headings (e.g. Fredoka / Baloo 2) + a clean
>   legible sans for gameplay and body (e.g. Nunito / Inter).
> - **Shapes**: generous rounded corners, soft shadows, big tappable targets, chunky friendly
>   buttons.
> - **Motion**: gentle floats, soft springy transitions — calm, not frantic.
>
> Output a style frame: palette swatches, type scale, button states, an input field, a tile/
> card, the bee mascot in 3–4 color tints, and a small isometric "concept" vignette of a warm
> Monument-Valley-style room. Mobile-first, responsive. It'll be implemented in React +
> Tailwind + PixiJS, so keep it implementation-friendly.

---

## Prompt 1 — Logo / identity

> Using the established design system, design a **logo and wordmark** for the game. The domain
> is a famously long word (hippopotomonstrosesquipedaliophobia = the fear of long words), so
> lean into playful typography around long words. Include a friendly bee motif. Give me: a full
> wordmark, a compact version for small screens, and a single bee app-icon/favicon. Warm,
> premium, cheeky — not corporate.

---

## Prompt 2 — Login / Sign-up

> Using the established design system, design the **login / sign-up screen**. Fields: email,
> password, and username. A prominent "Continue with Google" button. Toggle between sign-in and
> sign-up. Friendly validation. A small bee peeking in for charm. Mobile-first. Buttons disabled
> until fields are valid.

---

## Prompt 3 — Home

> Using the established design system, design the **Home screen**. Elements: a profile summary
> card (the player's tinted bee avatar, username, and lifetime stats — wins, win rate, best
> words-per-minute, best streak), a big primary **Play** button, a secondary "Play with friends"
> link (shares a room link), and an app-language switcher (EN/ES/SV). Warm and inviting, with the
> isometric world hinted in the background.

---

## Prompt 4 — Profile / Settings

> Using the established design system, design the **Profile / Settings screen**. The player can
> edit their **display name** and pick their **avatar color** from a warm palette (the bee shape
> itself is fixed). Show a live preview of the tinted bee. Below, show the full lifetime stats:
> wins/losses, win rate, current and longest win streak, longest round (consecutive correct
> words), longest word, words correct, accuracy %, best and average WPM, total crowns.

---

## Prompt 5 — Sound unlock gate

> Using the established design system, design a friendly full-screen **"Tap to enable sound"**
> gate. The game is unplayable without audio, so this is a required, inviting step — a big
> tappable bee/speaker, a one-line explanation that you'll hear words spoken aloud, and a calm
> waiting state. Include an error variant: "No voice available for this language" with a gentle
> explanation.

---

## Prompt 6 — Lobby / room (the hero world screen)

> Using the established design system, design the **multiplayer lobby/room** — the immersive
> hero screen. This is a **cozy Monument-Valley-style isometric room**: warm rounded
> architecture, soft shadows, a central **podium/stage** for the active speller, and **bee-
> avatar players (each tinted a different color) arranged around it**. Some players are bots and
> some are humans — they should look equally charming. Show a **fill countdown** ("game starts in
> 0:14 — filling with bees…") during the 20-second wait, the room's language and difficulty, and
> a player list with names + crowns. Render this as a polished concept illustration of the
> isometric scene (this is the look the PixiJS world will target). Mobile and desktop framings.

---

## Prompt 7 — Gameplay (active player's turn)

> Using the established design system, design the **gameplay screen for the active player's
> turn**, as a 2D HUD overlaid on the isometric world. The player has just heard the word spoken
> (there is **no repeat button** — by design). Show: the **definition** of the word, a row of
> **blanks indicating the letter count**, a clean **text input**, a prominent **10-second
> countdown** (visually urgent but not stressful for kids), and a subtle indicator that it's
> *your* turn (your bee on the podium). Mobile keyboard-friendly.

---

## Prompt 8 — Gameplay (spectating)

> Using the established design system, design the **spectator view** (it's another player's
> turn). Everyone still hears the word and sees its definition. Show: whose turn it is (their
> tinted bee on the podium), the **definition**, **blanks for the letter count**, and the shared
> **10-second countdown**. A calm "watching" feel with the room and other bees visible.

---

## Prompt 9 — Round result

> Using the established design system, design the **round result moment**. Show who was just
> eliminated and who survived, the **round winner with a crown** on the podium (their bee
> celebrating), and updated win streaks. A short, joyful beat before the next round auto-starts.

---

## Prompt 10 — Match stats (end of game)

> Using the established design system, design the **end-of-match Stats screen** (a match is first
> to 3 crowns). Show a celebratory **match winner**, then a per-player summary card for each bee:
> **WPM (average + best)**, **streak + longest round**, **longest word**, words correct, and
> crowns. Make it shareable and satisfying — a highlight reel feel. Buttons: "Play again" and
> "Leave". Note which stats are new personal bests.

---

## Iteration tips

- After any screen: "show this in Spanish / Swedish" to check the multilingual layout.
- "Make the bee cuter / more elegant / more mischievous" to dial the mascot.
- "Tighten for a small phone screen" to verify mobile.
- Ask for **the bee mascot sheet**: idle, speaking, thinking, celebrating, eliminated — these
  become the PixiJS avatar animation states.
- Ask for a **tileset / room kit** (floor tiles, walls, podium, plants, lamps) in the isometric
  style — the building blocks for the PixiJS world.
