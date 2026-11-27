# ☢️ Welcome to the MELTDOWN Wiki

**MELTDOWN** (`meltdown-terminal`) is a stressful, fast-typing survival game that runs entirely in your terminal. You are the last operator on a failing space station—clear incoming alarms before their timers expire, manage your **Stress** and **Hull** meters, survive **3 Boss Fights**, and climb the **Endless Dread** leaderboard.

- **PyPI:** https://pypi.org/project/meltdown-terminal/
- **GitHub:** https://github.com/codest0411/meltdown
- **Current Version:** `v2.3.0`

---

## 📦 Installation & Launch

### Recommended (`pipx`)
```bash
pipx install meltdown-terminal
meltdown
```

### Standard (`pip`)
```bash
pip install meltdown-terminal
meltdown
```

### Run as a Python Module (Windows / Any OS)
```bash
python -m meltdown
```

> **Windows Note:** `windows-curses` is installed automatically. If `meltdown.exe` is blocked by Windows Application Control or `Scripts/` is not on `PATH`, run `python -m meltdown` (or add `function meltdown { python -m meltdown @args }` to your PowerShell `$PROFILE`).

### CLI Flags
| Command | Action |
|---|---|
| `meltdown` | Launch the game |
| `meltdown --help` | Show controls, save path, and troubleshooting |
| `meltdown --version` | Show installed package version |

---

## 🎛️ Controls

| Key | Action |
|---|---|
| `Letters` / `Numbers` | Type your answer |
| `Enter` | Submit answer |
| `Backspace` | Delete character |
| `Esc` | Open Pause Menu (or go back in menus) |
| `Tab` | Switch active player (`P1` / `P2` in Co-op mode) |
| `Up` / `Down` | Navigate menus |
| `Ctrl + C` | Quit immediately |

---

## 🧠 All 10 Alarm Types

Answers are **case-insensitive** and can be submitted in **any order**.

| Alarm | How to Solve | Example |
|---|---|---|
| `TYPE` | Type the word shown | `REACTOR` → `reactor` |
| `REVERSE` | Type the word backwards | `CORE` → `eroc` |
| `SOLVE` | Calculate the math expression | `14 * 8` → `112` |
| `UNSCRAMBLE` | Rearrange the letters into the real word | `TCRAOER` → `reactor` |
| `MEMORIZE` | Remember the digits before they turn into `*****` | `48213` → `48213` |
| `SEQUENCE` | Find the next number in the arithmetic pattern | `4, 7, 10, 13, ?` → `16` |
| `BINARY` | Convert binary to decimal | `10110` → `22` |
| `MORSE` | Decode the Morse code word | `.-  .-.  -.-.` → `arc` |
| `DECODE` | Identify the word from two differently-corrupted versions | `R#CT$R \| R$@CT#R` → `reactor` |
| `SEQ LOCK` | Remember the `U/D/L/R` sequence before it hides | `UDLRU` → `udlru` |

> Words, math operands, sequence steps, binary bit-lengths, and memory lengths **scale up in difficulty** as you reach higher levels, and recent prompts are tracked so they don't repeat across rounds.

---

## 📈 Levels, Bosses & Endless Mode

| Stage | Name | New Mechanics |
|---|---|---|
| Level 1 | **Boot Sequence** | `TYPE` |
| Level 2 | **Coolant Leak** | + `REVERSE` (+ Story Choice) |
| Level 3 | **Pressure Spike** | + `SOLVE`, `SEQUENCE` |
| **Boss 1** | **THE SENTINEL** | 3 phases, 2 boss codes/phase, distraction alarms |
| Level 4 | **Solar Flare** | + `UNSCRAMBLE`, `BINARY`, **Display Glitches** (+ Story Choice) |
| Level 5 | **Blackout** | + `MEMORIZE`, `MORSE` |
| **Boss 2** | **THE GUARDIAN** | 4 phases, periodic **Stress Attacks** |
| Level 6 | **Core Breach** | + `DECODE`, **Alarm Surges** (up to 3 at once) (+ Story Choice) |
| Level 7 | **Total Meltdown** | All 10 alarm types at maximum speed |
| **Boss 3** | **THE CORE** | 5 phases, 3 boss codes/phase, stress attacks |
| ∞ | **Endless Dread 1..∞** | Continuous scaling until hull reaches `0%` or stress reaches `100%` |

---

## 🔋 Power-Ups

Power-ups spawn randomly with a cyan `[PWR ]` badge. Type the keyword to activate:

| Power-Up | Keyword | Effect |
|---|---|---|
| Freeze | `freeze` | Freezes all alarm timers and stress buildup for **5 seconds** |
| Repair | `repair` | Restores **+20% Hull** integrity |
| Calm | `calm` | Reduces **-30% Stress** |
| Clear | `clear` | Clears all active normal alarms (counts toward level quota) |

---

## ⚙️ Difficulty Modes

| Preset | Spawn Speed | Timer Length | Stress Rate | Hull Damage / Miss | Power-Up Rate |
|---|---|---|---|---|---|
| **Casual** | 50% slower | +40% more time | 40% slower | 10% | High (15%) |
| **Operator** | Normal | Normal | Normal | 15% | Normal (8%) |
| **Nightmare** | 30% faster | -25% less time | +40% faster | 20% | Rare (4%) |

---

## 👥 Game Modes

- **Solo:** Classic single-operator survival through all 7 levels, 3 bosses, and Endless Mode.
- **Co-op (2 Players):** Shared screen, hull, and stress. Press `Tab` to switch between `P1` and `P2`, each with their own input buffer, combo, and score counter.
- **Versus (2 Players):** Both players play the same 7 levels using the **same random seed**, then compare final scores.
- **Daily Challenge:** A global date-seeded 5-level gauntlet (`Operator` difficulty) with its own daily high-score record.

---

## 🎖️ Achievements (19 Commendations)

| Achievement | Requirement |
|---|---|
| **First Clear** | Clear your first level |
| **No Mistakes** | Clear a level with zero wrong answers |
| **Perfect Level** | Clear a level without taking hull damage |
| **Speed Solver** | Answer an alarm in under 1 second |
| **Combo x5 / x10 / x20** | Reach combos of 5, 10, or 20 |
| **Halfway There** | Reach Level 5 |
| **Total Meltdown** | Survive to Level 7 |
| **Endless Survivor** | Enter Endless Mode |
| **Endless Warrior** | Survive 5 Endless rounds |
| **Boss Slayer** | Defeat any boss |
| **Core Crusher** | Defeat all 3 bosses |
| **Daily Driver** | Complete a Daily Challenge |
| **Power Player** | Collect 10 power-ups in one run |
| **High Scorer / Score Legend** | Reach 5,000 or 10,000 points |
| **Nightmare Fuel** | Clear Level 1 on Nightmare difficulty |
| **Polyglot** | Answer all 10 alarm types in one run |

---

## ♿ Accessibility & Settings

Toggle anytime from **Settings** (or the `Esc` Pause Menu):
- **Sound Effects:** Terminal beep alerts on wrong answers, expiries, surges, and boss phases
- **Reduced Flashing:** Disables panic title flashing and display glitch corruption
- **Show Timer Numbers:** Displays numeric seconds remaining beside every bar
- **Colorblind Mode:** Adds `+` (safe), `~` (warning), and `!` (critical) prefixes
- **Large UI:** Adds extra spacing between alarm cards and reduces max simultaneous alarms by 1

---

## 💾 Save Data & Troubleshooting

- **Save Location:** `~/.meltdown/data.json` (stores Top-10 leaderboard, daily best, 19 achievements, settings, lifetime stats, and mid-run auto-save).
- **Custom Save Directory:** Set the `MELTDOWN_DATA_DIR` environment variable to store save data in a custom path.
- **Terminal Too Small:** Resize your terminal window to at least **80 × 24** (use **96 × 22+** for the 2-column Reactor Telemetry cockpit).
