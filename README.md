# CLUTCH CALL — 60-Second Booth Rush

A one-minute, zero-sign-up aim game built for an esports event booth: a fan walks up,
picks a drill, plays one loud round to a beat that speeds up with their combo, puts
their initials on the local leaderboard, and the next person in line steps up.

**▶ Play:** open `index.html` in any modern browser — it is a single self-contained file
(no build step, no network, no assets). Or serve the folder with any static host.

![Attract screen with seven modes](screenshots/14-attract-7modes.png)
![SIXSHOT mode](screenshots/15-sixshot.png)
![TRACKING mode](screenshots/16-tracking.png)
![Aim report](screenshots/17-aim-report.png)

## Seven modes, one booth loop

| Mode | Drill |
|---|---|
| 🎯 **FLICK** | One target at a time — snap the crosshair onto it and click. Targets shrink and expire faster as the clock runs down. |
| 🔴 **SIXSHOT** | Six small orbs on screen at once (gridshot-style). Every hit instantly respawns a new orb. |
| 🟢 **TRIPLE** | Three orbs at once; new orbs spawn next to a surviving one for short, fast flicks. |
| 🔵 **DUO** | Two orbs spawning close together — clean left/right switching. |
| 🧲 **TRACKING** | Hold fire and keep the crosshair glued to a moving orb that roams the whole arena, randomly drifting slow, cruising, then bursting fast. |
| ⚡ **REACTION** | Wait for the green target, then click as fast as you can. Clicking early costs 100 points. |
| 🔻 **CLUTCH CALL** | Friend-or-foe: tag red enemy drones (+100), fast orange diamonds (+150), two-tap purple hexes (+250) and vanishing gold intel stars (+300) — but spare the blue teammates, or lose 200 points and your combo. |

Every mode shares the same scoring spine: chaining hits builds a combo multiplier
(up to ×5), the final 10 seconds are **Clutch Time** (double points, screen pulsing),
and each run ends with an S/A/B/C/D rank plus an **aim report** — accuracy, average
reaction / split time, best combo and hit count — and a 3-letter initials entry for
the persistent booth leaderboard (top 8 per mode and run length, stored locally).

## Combo rhythm music

The soundtrack is synthesized live with WebAudio — no audio files. A beat loop runs
while you play and is driven by your combo: it starts at **100 BPM** with a bare kick
drum, and every combo tier (8 / 16 / 24 / 32 hits) raises the tempo by 12 BPM up to
**148 BPM** while stacking a new layer — offbeat hats, then a bassline, then an arp
and backbeat claps, then full 16th-note hats. Clutch Time adds a final +8 BPM push.
Break the combo and the music instantly drops back to the slow single kick, so a
streak — and losing it — is audible across the booth. Beat dots and the current BPM
pulse in the HUD next to the combo counter.

## Built for a booth queue

- **Attract screen** teaches the game with four picture cards in large type and a
  one-tap mode picker; demo targets drift behind it. No staff explanation needed.
- **Flow:** attract → 3-2-1 countdown → 60-second run → rank + aim report →
  leaderboard → "Play again" / "Next player" for instant turnover.
- **Operator panel** (⚙️): run length 45/60/90s, fullscreen, clear leaderboard.
- **Mouse or touch**, large targets, custom crosshair with hitmarker, keyboard
  shortcuts (Space start/restart, P pause, F fullscreen, M mute).
- **Colorblind-safe**: every target type has a distinct shape and symbol, not just color.
- **Offline & portable**: one HTML file; leaderboard persists in `localStorage`.

## Tech

Vanilla HTML/CSS/JavaScript + Canvas 2D for rendering and WebAudio for all sound
effects and the combo-driven music engine (lookahead step scheduler, synthesized
kick/hats/claps/bass/arp). No frameworks, no dependencies, no external requests —
the whole game is `index.html` (~47 KB). State machine:
`attract → countdown → playing → result`, with pause and operator modes.

## JetBrains tooling

We redeemed the hackathon's All Products Pack and AI Ultimate licenses and used
**Junie CLI (26.9.7)** on this project. Junie read the single-file game, authored
the project guidelines in [`.junie/AGENTS.md`](.junie/AGENTS.md) (architecture,
the seven modes, booth flow, single-file conventions, smoke-test procedure), and
made an accessibility pass over `index.html` — descriptive `aria-label`s on every
interactive control (mode buttons, start/flow buttons, HUD, initials entry,
operator panel) — then verified the embedded script still parses. We diffed the
result line by line before accepting it: only accessibility attributes changed,
zero gameplay, scoring, timing or visual changes. The `.junie/` directory is
committed in this repo as evidence; see also
[`AI_WORKFLOW.md`](AI_WORKFLOW.md) for the full workflow record.

## Verification

Automated headless-Chromium playthroughs drive real pointer clicks on real targets:
all seven modes, combo/multiplier and tempo tiers (100 → 148 BPM, dropping back on a
miss), orb respawn counts and spawn distances, tracking-orb movement sampling,
Clutch Time double points, initials save to the leaderboard, pause/resume — with zero
console errors. The game was also playtested by hand and signed off as final.
Touch feel on physical booth hardware is still to be confirmed.

## License

MIT — see [LICENSE](LICENSE).
