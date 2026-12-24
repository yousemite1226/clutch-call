# CLUTCH CALL — Project Guidelines for Agents

## 1. Project Overview

**CLUTCH CALL** is a self-contained, single-file HTML5 Canvas aim-trainer booth game (`index.html`) created for esports events. It is designed for fast, zero-friction booth queue turnover: a fan walks up, picks a drill, plays a 60-second round with a dynamic combo-driven soundtrack, logs their initials on the local leaderboard, and hands over to the next player in line.

---

## 2. Architecture & Tech Stack

- **Single-File Architecture**: The complete game lives entirely within `index.html` (~47 KB). This includes markup, styling (`<style>`), Canvas 2D game loop, WebAudio sound synthesizer, and state machine (`<script>`).
- **Zero External Dependencies**: No npm packages, frameworks, build steps, CDN links, web fonts, image assets, or audio files. All visuals are Canvas 2D; all sound is synthesized via WebAudio.
- **Persistence**: Leaderboards persist in browser `localStorage` (top 8 entries per mode and duration).

---

## 3. Seven Game Modes

1. **FLICK (`flick`)**: Single target; snap and click; reaction time measured per hit.
2. **SIXSHOT (`grid6`)**: Six small orbs at once (gridshot-style); split time recorded.
3. **TRIPLE (`grid3`)**: Three orbs; new orbs spawn close to surviving orbs.
4. **DUO (`grid2`)**: Two orbs; clean left/right switching.
5. **TRACKING (`tracking`)**: Moving orb with randomized pace; hold fire on target.
6. **REACTION (`reaction`)**: Wait for green, click fast; early click = -100.
7. **CLUTCH CALL (`call`)**: Friend-or-foe: red drones +100, orange interceptors +150, purple armored hexes 2 taps +250, gold intel +300, blue teammates -200 and combo reset. Final 10s = Clutch Time, double points.

---

## 4. Booth Flow

Attract screen → 3-2-1 countdown → 45/60/90s run (combo multiplier up to x5, WebAudio tempo 100→148 BPM with layered instruments, +8 BPM in Clutch Time) → result rank + aim report → initials entry → Play Again / Next Player. Operator panel: duration, fullscreen, clear leaderboard. Keys: Space start, P/Esc pause, F fullscreen, M mute.

---

## 5. Conventions

1. Keep everything in `index.html`; no external files, bundlers, or build configs.
2. No external assets or dependencies; inline only.
3. Touch + mouse via pointer events; touch targets at least 44px.
4. Colorblind-safe distinct target shapes; descriptive `aria-label`s on interactive controls.
5. Do not modify gameplay balance, scoring, spawn curves, hitboxes, or timing unless explicitly instructed.

---

## 6. Smoke Test

Open `index.html` in a browser; click each of the 7 mode buttons; start a run; verify combo/music layers, pause/resume, Clutch Time double points, result report, initials save, Play Again / Next Player reset, operator panel; zero console errors.
