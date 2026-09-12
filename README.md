# 📟 TERMINAL_VOTE

### A Raw Neo-Brutalist Voting Engine for Social Games

**TERMINAL_VOTE** is a lightweight, browser-based secret voting system designed for social deduction and party games. It provides a shared-device voting flow where each player can privately submit two different targets before the system calculates the final verdict.

The interface uses a **Neo-Brutalist terminal aesthetic** with high-contrast Neo-Green/Black colors, CRT scanlines, monospace typography, and industrial-style controls.

## Features

* **Secret Voting** — Each player receives a private voting screen before submitting their ballot.
* **Two-Target Voting** — Players select a primary and secondary target.
* **Anti-Duplicate Logic** — Prevents a player from selecting the same target twice.
* **Privacy Screen** — Prompts players to pass the device to the correct voter before revealing the ballot.
* **Dynamic Scoring** — Every submitted target receives one point.
* **Tie Handling** — Results automatically include tied candidates according to the ranking logic.
* **CRT Terminal UI** — Scanline overlay and industrial terminal styling.
* **Mobile Ready** — Responsive viewport and flexible interface.
* **Zero Backend Required** — Voting state is handled directly in the browser.
* **Zero Database Required** — No account or database setup is needed.
* **Fast & Lightweight** — Minimal client-side implementation.

---

## How It Works

```text
SYSTEM BOOT
     │
     ▼
ENTER PLAYER COUNT
     │
     ▼
ENTER PLAYER NAMES
     │
     ▼
PRIVATE VOTING SCREEN
     │
     ▼
PLAYER SELECTS
PRIMARY + SECONDARY TARGET
     │
     ▼
DUPLICATE VALIDATION
     │
     ├── SAME TARGET ──► ERROR
     │
     └── VALID ─────────► SUBMIT
                              │
                              ▼
                       NEXT PLAYER
                              │
                              ▼
                        FINAL VERDICT
```

The application starts by collecting the number of players and their names. Each player then receives a private ballot and selects two different players. After all ballots are submitted, votes are counted and the final results are displayed.

---

## Voting Logic

Each voter can select:

```text
PRIMARY_TARGET
       +
SECONDARY_TARGET
       ↓
     2 POINTS
```

A voter **cannot select the same player twice**.

```javascript
if (val1 === val2) {
    // Reject duplicate selection
}
```

Once a valid ballot is submitted, the system moves to the next player.

---

## Result System

After voting is complete:

1. Every player starts with `0` points.
2. Each primary vote adds `1` point.
3. Each secondary vote adds `1` point.
4. Players are sorted by score.
5. The highest-ranked results are displayed.
6. Tied candidates are included according to the result-selection logic.

```text
FINAL_VERDICT

PLAYER_A          08 PTS
PLAYER_B          06 PTS
PLAYER_C          06 PTS
```

The winner card is visually highlighted using the Neo-Green terminal style.

---

## Design

TERMINAL_VOTE follows a deliberately raw **Neo-Brutalist / CRT terminal** design language.

### Visual Characteristics

* Neo-Green on Black
* High-contrast UI
* Thick borders
* Monospace typography
* CRT scanlines
* Terminal-style labels
* Industrial button controls
* Minimal animations
* Error states using high-contrast red

The application uses **Space Mono** typography and a custom green/black visual system.

---

## Tech Stack

| Technology   | Purpose                      |
| ------------ | ---------------------------- |
| HTML5        | Application structure        |
| CSS3         | Neo-Brutalist interface      |
| JavaScript   | Voting and application logic |
| Tailwind CSS | Utility-based styling        |
| Space Mono   | Terminal typography          |

The current implementation loads Tailwind CSS and Space Mono from external CDNs.

---

## Project Structure

```text
TERMINAL_VOTE/
│
├── index.html
└── README.md
```

The current implementation is contained in a single HTML file with embedded CSS and JavaScript.

---

## Running Locally

Because the application is browser-based, no backend setup is required.

### Option 1 — Open Directly

Open:

```text
index.html
```

in a modern web browser.

### Option 2 — Local Server

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

---

## Privacy Model

TERMINAL_VOTE is designed around a **shared-device privacy flow**.

Before every ballot, the interface displays:

```text
! SECURE !

PASS DEVICE TO:
PLAYER_NAME

ENCRYPTION ACTIVE. NO PEEKING.
```

The voter must explicitly open their ballot before the voting options are shown.

> **Important:** The current implementation provides a privacy-oriented UI flow, not cryptographic encryption. Do not interpret the "ENCRYPTION ACTIVE" message as actual encryption.

---

## Limitations

* Voting data exists only in the current browser session.
* There is no persistent database.
* There is no authentication system.
* There is no server-side ballot storage.
* The privacy mechanism relies on players not viewing another player's ballot.
* Player names should be unique for reliable operation.
* External CDN resources are used for Tailwind CSS and Space Mono.

---

## Use Cases

TERMINAL_VOTE can be used for:

* Mafia / Werewolf
* Social deduction games
* Party games
* Classroom voting activities
* Group decision games
* Secret nomination systems
* Quick local voting sessions

---

## Future Improvements

* Persistent game sessions
* Room codes
* Multiplayer networking
* Real-time voting
* Cryptographically private ballots
* QR-code player joining
* Configurable voting rules
* Custom game modes
* Exportable results
* Sound effects and terminal animations
* Offline PWA support

---

## Philosophy

```text
NO ACCOUNTS.
NO DATABASE.
NO COMPLEX SETUP.

JUST:

PLAYERS
   ↓
VOTES
   ↓
SCORES
   ↓
FINAL VERDICT
```

**No AI slop. No unnecessary complexity. Just a fast terminal-style voting engine for social games.**

---

## License

Add your preferred open-source license to the repository if you intend to distribute the project publicly.

---

### TERMINAL_VOTE

**INITIALIZE → VOTE → CALCULATE → VERDICT**
