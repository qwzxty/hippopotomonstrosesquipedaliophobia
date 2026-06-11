# Spelling Bee — v1 Spec

Single source of truth for **Claude Design** (mockups) and **Claude Code** (build). Keep
this updated as decisions change.

Project: **hippopotomonstrosesquipedaliophobia.gg** — a collection of word games built by a
dad and his 12-year-old son. Fun first. Multi-language from day one: **English, Spanish,
Swedish**.

Spelling Bee is the **first game**. It clones the gameplay of the Roblox game
*"Spelling Bee"* by Bean's Can
(<https://www.roblox.com/games/17590362521/Spelling-Bee>).

> **v1 review applied** — son's feedback folded in: no repeat, spectators hear + see
> definition, 10s timer, accents must match, sound is mandatory, no "create room" (always-on
> rooms), bots fill empty seats, accounts with email/password + Google login.

---

## 1. Game concept

A multiplayer, turn-based spelling competition. On your turn a narrator **says a word out
loud, once**; everyone hears it and sees its definition. The active player **types the
correct spelling before a 10-second timer runs out**. Spell it wrong (or run out of time) and
you're **eliminated from the round**. Last player standing **wins the round** — earns a crown
and grows a win streak.

Core loop:

```
hear word (once)  →  active player types spelling  →  within 10s  →  right: survive, next player
                                                                  →  wrong/timeout: eliminated
last player standing → wins round → crown + streak++
```

---

## 2. Rules (authoritative)

- **Seats per room**: target **MAX_PLAYERS** humans + bots (default **8** — tunable). Min **1**
  human to begin a fill countdown; bots guarantee a full room.
- **Turn-based, sequential**: exactly one player acts at a time, in a fixed turn order.
- Each active player gets **their own word**.
- **The word is spoken once. No repeat, no slower replay.** (Removed by design.)
- **Everyone** — active player *and* spectators — **hears the word (TTS)** and **sees the
  definition**. Spectators also see **blanks** (letter count). Nobody sees the spelling; that's
  what the active player must produce.
- **Timer per turn: 10 seconds.** On expiry the client auto-submits the current input; a
  server hard deadline (+2s grace) covers disconnects (counts as failed).
- **Validation** (server-side, authoritative): trim + Unicode-normalize + case-insensitive.
  **Accents/diacritics MUST match exactly** (é ≠ e, å/ä/ö are distinct). This is a hard rule.
- **Correct** → survive, turn passes to next non-eliminated player.
- **Wrong / timeout** → eliminated from the round.
- **Round ends** when one player remains → winner: `crowns++`, `winStreak++`; everyone else
  `winStreak = 0`. A new round auto-starts after a short result screen.
- **Sound is mandatory.** The game is unplayable muted. There is **no mute toggle**; instead an
  audio-unlock gate (see §4) ensures sound is on before play.

---

## 3. Difficulty modes

Eight word-difficulty tiers, chosen at the room level (matches Bean's Can):

`beginner · novice · moderate · advanced · expert · genius · master · randomiser`

- Each non-randomiser mode draws from its own tier pool, per language.
- `randomiser` draws from all tiers.
- v1: difficulty changes the **word pool only** (timer stays 10s).

---

## 4. Sound (mandatory) & languages

### Sound is a hard requirement
- The game cannot be played without audio. No mute control.
- Browsers block autoplay until a user gesture, so on entry the client shows a **"Tap to enable
  sound"** unlock step that (a) resumes the audio/speech context and (b) verifies a voice for
  the room language exists. Play is blocked until this passes.
- If **no TTS voice** is available for the room language (esp. **Swedish `sv-SE`** on some
  Android/Linux), the client must surface a clear blocker / fallback message — never fail
  silently. (Pre-generated audio in a later version removes this risk.)

### Languages
- UI strings localized: **en, es, sv** (i18n layer, separate from word data).
- Word data is **per language**, native sets (not translations), each with native definitions.
- Active language is a **room-level** setting; TTS voice matches it (`en-*`, `es-*`, `sv-SE`).

---

## 5. Screens & flow

```
Landing / Login  (email + password + username, or Google)
        ▼
   Home  ("Play", profile w/ crowns + streak, app-language switch)
        ▼
   Tap to enable sound  (audio-unlock gate — required)
        ▼
   Auto-join a room  (matchmaker places you; NO "create room" step)
        ▼
   Room fills  (humans join for 20s; bots top up to MAX_PLAYERS; round starts)
        ▼
   Gameplay (per turn)
     • everyone: hears the word once + sees definition + countdown
     • active player: text input (no repeat)
     • spectators: blanks (letter count) + whose turn
        ▼
   Round Result  (eliminations, winner + crown, updated streaks)
        ▼
   more rounds… first to N crowns wins the MATCH
        ▼
   Match Stats  (WPM, streak, per-player match summary — persisted to profile)
        ▼
   (new match) ──► back to room fill
```

| Screen | Key elements |
|---|---|
| **Login / Sign-up** | Email, password, username; "Continue with Google"; validation |
| **Home** | Profile summary (avatar, username, lifetime stats — wins, win rate, best WPM, best streak), big **Play**, "play with friends" link, app-language switch |
| **Profile / Settings** | Edit display name + **avatar color** (appearance fixed in v1), view full lifetime stats |
| **Sound unlock** | "Tap to enable sound", voice-availability check, blocker if missing |
| **Room / Lobby** | Players + bots with avatars (colored), fill countdown (during the 20s window), room language + difficulty, who's host |
| **Gameplay (active)** | Definition, letter-count hint, countdown (10s), text input, current-turn indicator. **No repeat button.** |
| **Gameplay (spectating)** | Active player's avatar, definition, blanks, countdown |
| **Round Result** | Winner + crown, per-player outcome, updated streaks, auto-advance to next round |
| **Match Stats** | End-of-match summary per player: WPM (avg + best), longest round, longest word, words correct, win/streak; persisted to profiles; play-again / leave |

---

## 6. Architecture

```
Frontend   React + Vite + TypeScript (strict) + Tailwind   → Cloudflare Pages
Auth       email/password + username + Google              → Supabase Auth
Profiles   persistent users + crowns + streaks             → Supabase Postgres
Realtime   PartyKit (Cloudflare Durable Objects)           → 1 room = 1 party (WebSocket)
Matchmaker PartyKit singleton party                        → places players into open rooms
Bots       server-simulated players                        → fill seats, play automatically
World      PixiJS (2.5D isometric, WebGL)                  → lobby/room scene + avatars
Audio      Web Speech API (speechSynthesis), client-side   → v1 (mandatory)
Avatars    bee/bug creature, fixed shape, tinted by color   → Supabase profile (color + name)
Word data  per-language JSON, tiered { word, definition, tier }
```

- **Auth** = **Supabase Auth** (DECIDED): accounts with **email + password + username** and
  **Google social login**. Supabase issues a **JWT** the PartyKit room verifies (shared JWT
  secret / JWKS) to authenticate the socket and bind the connection to a user id. Profiles
  (avatar, crowns, best streak, history) persist in **Supabase Postgres**, protected by Row
  Level Security.
- **No "create room."** Rooms are always-on. The **matchmaker** (a singleton PartyKit party)
  places each joining human into a room that is in its open/filling window with a free human
  seat; if none exists, it allocates a fresh room id. Clients connect to the returned room.
- **Bots** (NEW): server-simulated players that fill empty seats so the game always feels full.
  See §8.
- The **room is authoritative**: roster (humans + bots), turn order, current word (sent to all
  for spectator audio — see caveat), 10s timer, validation, elimination, streaks.
- Turn-based = low bandwidth, latency-forgiving; the server reacts to submissions + per-turn
  timeouts + scheduled bot actions.

### TTS / anti-cheat reality (accepted for v1)

Because **everyone hears the word** and Web Speech voices **text**, the **word string is
broadcast to every client** so each can speak it. That text is visible in devtools → **v1 is
fully trust-based / cheatable**. Acceptable for friends-and-family play. The later
**pre-generated-audio** version (cloud TTS → MP3 on Cloudflare R2) ships audio instead of text
and removes the cheat vector. The UI must never *render* the spelling — audio + definition +
blanks only.

---

## 7. Matchmaking & room lifecycle

```
human requests Play
      ▼
matchmaker: find a room in "filling" phase with a free human seat
      → found:   return its roomId
      → none:    allocate a new roomId  (rooms exist on demand; no explicit create)
      ▼
client connects to room party (with auth JWT)
      ▼
room: on FIRST human, start a 20s FILL_COUNTDOWN
      • more humans may join during the window (up to MAX_PLAYERS)
      ▼
at 20s: fill remaining seats with bots up to MAX_PLAYERS  →  start round 1
      ▼
in-progress rooms are closed to new humans; late joiners → next open room (or replace a bot
next round if a seat frees) — exact policy in Open Questions
```

- `FILL_COUNTDOWN_MS = 20000`, `MAX_PLAYERS = 8` (both tunable constants).
- **Playing together (dad + son)** = **shipping in v1**. Matchmaking is automatic (the default
  Play button), but a **shareable room link / code** resolves directly to a room id so
  friends/family join the same room (still no "create" button — the id just spins up if new).
  A shared room link bypasses the matchmaker and connects straight to that room party.

---

## 8. Bots

Bots keep rooms full and the game lively when humans are scarce.

- Added at the end of the 20s fill window: `botCount = MAX_PLAYERS - humansPresent`.
- Each bot has: a preset name + avatar (flagged `isBot`), and a **skill** = base probability of
  spelling a word correctly.
- On a bot's turn the server: (a) waits a randomized human-like delay **< 10s**, then
  (b) decides correct/incorrect by rolling against an **effective accuracy** =
  `botSkill` adjusted down for harder tiers. Incorrect → eliminated, like a human.
- Bots must be **beatable and varied** — mix skill levels so some bots are easy, some tough; a
  human should be able to win, and bots should sometimes win too.
- Bots occupy turn order and elimination exactly like humans. They do not need client messages;
  the room schedules their actions.
- UI may show a subtle bot indicator (TBD with design) — or keep them indistinguishable for
  fun. State carries `isBot` either way.

---

## 9. Realtime protocol

Small rooms → server broadcasts a full `roomState` snapshot on every change. The word +
definition ride along in a broadcast `turnStarted` because **all clients need them** (everyone
hears + sees the definition); the spelling is simply never rendered.

### Shared types

```ts
type Lang = 'en' | 'es' | 'sv'
type DifficultyMode =
  | 'beginner' | 'novice' | 'moderate' | 'advanced'
  | 'expert' | 'genius' | 'master' | 'randomiser'
type RoomPhase = 'filling' | 'in_round' | 'round_result' | 'match_over'

interface Avatar { color: string }   // appearance is FIXED in v1; only color is customizable

interface Player {
  id: string
  userId: string | null    // null for bots
  name: string             // username (humans) or bot name
  avatar: Avatar
  isBot: boolean
  isHost: boolean
  connected: boolean
  crowns: number           // round wins this match
  winStreak: number        // current consecutive round wins
  roundStreak: number      // consecutive correct words in the CURRENT round (feeds "longest round")
  eliminatedThisRound: boolean
}

interface TurnState {
  activePlayerId: string
  turnIndex: number
  wordLength: number       // blanks for spectators
  deadline: number         // epoch ms; 10s countdown target
}

interface AnswerResult {
  playerId: string
  submitted: string
  correct: boolean
  correctSpelling: string  // revealed after the attempt
  eliminated: boolean
  typingMs: number         // first keystroke → submit, client-measured
  wpm: number | null       // (wordLength / 5) / minutes; null when wrong/timeout
}

// End-of-match per-player summary (wire DTO; humans also persisted to Supabase, see §15).
// Identity is NOT duplicated here — join on playerId into roomState.players to get
// name / avatar / isBot / "is me". The server maps playerId → userId internally for persistence.
interface PlayerMatchStats {
  playerId: string         // FK into roomState.players[]
  crowns: number           // round wins this match
  bestWpm: number | null   // fastest correctly-spelled word this match
  avgWpm: number | null    // across correct words this match
  longestRoundStreak: number   // most consecutive correct words in one round
  longestWord: string      // longest word correctly spelled this match
  wordsCorrect: number
  wordsWrong: number
}

interface RoomState {
  phase: RoomPhase
  lang: Lang
  difficulty: DifficultyMode
  maxPlayers: number
  fillDeadline: number | null  // set during 'filling'
  players: Player[]
  turnOrder: string[]
  turn: TurnState | null
  roundNumber: number
  matchNumber: number
  winsToWinMatch: number       // crowns needed to win the match (default 3)
  lastResult: AnswerResult | null
  winnerId: string | null      // round winner in 'round_result'; match winner in 'match_over'
}
```

### Client → Server

```ts
type ClientMessage =
  | { t: 'submitAnswer'; text: string; typingMs: number } // active human; typingMs = 1st keystroke → submit
  | { t: 'setLanguage'; lang: Lang }                    // host only, during 'filling'
  | { t: 'setDifficulty'; mode: DifficultyMode }        // host only, during 'filling'
// Identity (userId, username, avatar) comes from the authenticated connection, not a message.
// No 'join' / 'startGame' / 'repeat' — join is the connection; start is automatic at fill end.
```

### Server → Client

```ts
type ServerMessage =
  | { t: 'roomState'; state: RoomState }                // broadcast on any change
  | { t: 'turnStarted'; activePlayerId: string;         // broadcast (all hear + see definition)
       word: string; definition: string; wordLength: number; deadline: number }
  | { t: 'answerResult'; result: AnswerResult }         // broadcast
  | { t: 'roundEnded'; winnerId: string }               // broadcast
  | { t: 'matchEnded'; winnerId: string;                // broadcast at match end → Stats screen
       stats: PlayerMatchStats[] }
  | { t: 'error'; code: string; message: string }
```

### Turn lifecycle (server)

1. **Fill**: first human connect → `phase='filling'`, `fillDeadline = now + 20s`. Humans may
   join until then.
2. At `fillDeadline`: add bots to reach `maxPlayers`; build `turnOrder`; `phase='in_round'`;
   `roundNumber++`.
3. **Turn**: pick an unused word from `(lang, difficulty)`; set `turn`; broadcast `roomState` +
   `turnStarted` (everyone speaks it via TTS, shows definition; spectators show blanks); arm a
   server timeout at `deadline + grace`. If the active player is a **bot**, schedule its
   simulated submission instead.
4. **Submit** (human `submitAnswer` with `typingMs`, client auto-submit at deadline, or bot
   action) → validate → `AnswerResult` (compute `wpm` for correct words) → broadcast
   `answerResult` + `roomState`. On **correct**: `roundStreak++`, accumulate the player's
   match stats (wordsCorrect, typing time/chars for WPM, longestWord, longestRoundStreak). On
   **wrong/timeout**: wordsWrong++, eliminate (its `roundStreak` is frozen for the
   longest-round stat, then reset).
5. Advance to next non-eliminated player → step 3.
6. One player left → round winner: `crowns++`, `winStreak++`; others `winStreak=0`. Set
   `phase='round_result'`; broadcast `roundEnded` + `roomState`.
   - If the winner's `crowns >= winsToWinMatch` → **match over**: `phase='match_over'`, build
     `PlayerMatchStats[]`, **persist human stats to Supabase** (§15), broadcast `matchEnded`
     (clients show the Stats screen). After a delay start a new match: `matchNumber++`, reset
     crowns/streaks, return to `filling`.
   - Else auto-start the next round → step 3.

---

## 10. Word data model

```ts
interface WordEntry {
  word: string                // canonical spelling, with diacritics
  definition: string          // native-language definition, voiced + shown
  tier: DifficultyMode        // excludes 'randomiser'
  pronunciationHint?: string  // optional TTS override
}
// per language: words/en.json, words/es.json, words/sv.json
```

- **Sourcing** (the real bottleneck): tiered words **with native definitions** per language.
  EN: SCOWL / dwyl/english-words + open dictionary defs. ES: open RAE-derived lists. SV:
  SAOL-based / `svenska-ordlista`. Curating tiers + definitions = ongoing job for the son.
- v1 can ship small hand-curated pools per tier per language and grow.

---

## 11. Out of scope for v1 (later)

- Pre-generated audio (cloud TTS → R2) for quality + real anti-cheat.
- Global leaderboards, ranked matchmaking, public room browser.
- In-game chat, emotes, reactions.
- Other Spelling Bee modes (long-word boss, NYT hex) and other games (Wordle, Anagram,
  Hangman) — separate specs later.

---

## 12. Resolved decisions (from v1 review)

- ❌ No repeat / no slower. Word spoken **once**.
- 👂 Spectators **hear** the word and **see** the definition (blanks for letter count).
- ⏱️ Turn timer = **10s**.
- ✅ Accents/diacritics **must match**.
- 🔊 Sound **mandatory**, no mute; audio-unlock gate on entry.
- 🚪 **No create room** — always-on rooms, players auto-join.
- 🤖 **Bots** fill seats: 20s after the first human, top up to `MAX_PLAYERS`.
- 🔐 **Accounts**: email + password + username, plus **Google** social login.

## 13. Decided here

- 🔐 **Auth/profiles** = **Supabase** (Auth + Postgres).
- 🔗 **Play-together** = **shareable room link/code ships in v1**.
- 👥 **MAX_PLAYERS = 8**.

## 14. Open questions (still to decide)

1. **Match length** — `winsToWinMatch` (crowns to win a match → triggers Stats screen). Default
   **3**. Confirm, or prefer 2 (shorter) / 5 (longer)?
2. **Late-joiner policy** — humans arriving after a room starts: next open room only, or replace
   a bot at the next round boundary?
3. **Bot visibility** — show a bot badge, or keep bots indistinguishable?
4. **Definition** — always shown/voiced (current), confirm (no opt-out)?
5. **Word reuse** — unique within a round (current), or never-repeat per session?

---

## 15. Stats & persistence

### Words-per-minute (WPM)
- Measured **per correctly spelled word**: the client records `typingMs` = time from the
  **first keystroke** to **submit**, and sends it with `submitAnswer`.
- `wpm = (wordLength / 5) / (typingMs / 60000)` (standard "5 chars = 1 word").
- Wrong/timeout words contribute **no** WPM sample.
- Match aggregates: `avgWpm` over correct words, `bestWpm` = fastest single correct word.
- Client-reported timing is spoofable → consistent with v1's trust-based model; pre-gen-audio
  version can tighten this later.

### End-of-match Stats screen (per player — `PlayerMatchStats`)
Shown when a match ends (first to `winsToWinMatch` crowns):
- **WPM** (average + best this match)
- **Streak** (round-win streak + longest round = most consecutive correct words)
- Longest word, words correct, words wrong, crowns.

### Persistent per-player stats (Supabase Postgres)
Updated at each **match end** (counts also tick during play). `profiles` holds identity;
`player_stats` holds lifetime aggregates. Both protected by Row Level Security.

```sql
-- identity / customization
profiles (
  user_id        uuid primary key references auth.users,
  username       text unique not null,
  display_name   text,
  avatar_color   text not null default '#6c5ce7',   -- appearance fixed in v1
  created_at     timestamptz default now()
)

-- lifetime aggregates (one row per user)
player_stats (
  user_id              uuid primary key references auth.users,
  matches_played       int  default 0,
  wins                 int  default 0,   -- matches won
  losses               int  default 0,   -- matches played but not won
  current_win_streak   int  default 0,   -- consecutive match wins
  longest_win_streak   int  default 0,
  longest_round_streak int  default 0,   -- best single-round correct streak ever
  longest_word         text default '',
  words_correct        int  default 0,
  words_wrong          int  default 0,
  crowns_total         int  default 0,   -- lifetime round wins
  correct_chars        int  default 0,   -- for exact avg WPM
  correct_typing_ms    bigint default 0, -- for exact avg WPM
  best_wpm             real default 0,
  updated_at           timestamptz default now()
)
```

**Derived (computed, not stored):**
- `accuracy = words_correct / (words_correct + words_wrong)` — the correct/wrong ratio.
- `win_rate = wins / matches_played`.
- `avg_wpm = (correct_chars / 5) / (correct_typing_ms / 60000)` — exact lifetime average.

**Requested stats → where they live:**
- Wins/Losses → `wins` / `losses`.
- Win streak → `current_win_streak` + `longest_win_streak`.
- Longest word streak (longest round) → `longest_round_streak`.
- Longest word → `longest_word`.
- Number correctly spelled → `words_correct`.
- Correct/wrong ratio → derived `accuracy`.

**Suggested extra natural stats (low complexity, included above):**
- `matches_played` and derived `win_rate`.
- `crowns_total` (lifetime round wins — the headline "trophy" number).
- `best_wpm` and derived lifetime `avg_wpm`.
- `words_wrong` (needed for accuracy anyway; also a fun honesty stat).

Deliberately **skipped** to avoid complexity: total play-time, per-language breakdowns,
per-difficulty breakdowns, historical match log (all are later-version candidates).
