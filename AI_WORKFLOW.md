# Best AI-Powered Workflow Story — CLUTCH CALL

**Project:** [CLUTCH CALL — 60-Second Booth Rush](https://devpost.com/software/clutch-call-60-second-booth-rush)
(Category 3, Event Mini Game) · [Play it](https://yousemite1226.github.io/clutch-call/) ·
[Repo](https://github.com/yousemite1226/clutch-call) · [Demo video](https://youtu.be/teuxN3_E7fA)

## The constraint that shaped the workflow

A booth game has one job: a fan walks up, understands it in five seconds, plays
for sixty, and hands over to the next person in line. That meant the deliverable
had to be a **single self-contained HTML file** — no build step, no assets, no
network — that runs offline on any booth laptop or touchscreen. Every workflow
decision below served that constraint: if a change couldn't be verified inside
one file, it didn't ship.

## How AI accelerated the build

The game was built in an AI-assisted loop with a human playtester making the
calls that matter:

1. **Design from the queue, not the screen.** We started from Aimlabs-style
   drills esports fans already know (flick, gridshot, tracking, reaction) and
   added a signature friend-or-foe mode, CLUTCH CALL. AI drafted the seven-mode
   structure and the shared scoring spine (combo multiplier to ×5, double-point
   Clutch Time in the final 10 seconds, S–D rank, aim report, initials
   leaderboard); the human cut anything that slowed booth turnover.

2. **The soundtrack is a system, not a file.** The combo-driven music engine —
   a WebAudio lookahead step scheduler that starts at 100 BPM with a bare kick
   and stacks hats, bassline, arp and claps up to 148 BPM as your combo climbs,
   then collapses back to one slow kick when you break it — was designed and
   tuned through AI iteration against a simple test: *can the queue hear how
   the run is going?*

3. **Automated playthroughs as the QA department.** Instead of manual testing,
   scripted browser playthroughs clicked real targets, sampled tempo tiers
   (100 → 148 BPM at combo 32, back to 100 on a miss), and measured target
   movement. That caught real bugs a human would have missed: a tracking orb
   that pinned itself in corners (fixed with waypoint steering and randomized
   pace), and multi-target modes that spawned orbs too far apart for a fast
   flick rhythm (fixed with adjacent spawning, tighter for DUO than TRIPLE).

4. **Human playtesting set the difficulty.** The rule from the playtester was
   blunt: *difficulty low, fun first — generous hit detection, dense rewards,
   failure never interrupts the run.* Friendly fire costs points and combo,
   but never ends your sixty seconds. Every balance change went back through
   the automated playthroughs before it stayed.

## Where JetBrains Junie came in

We redeemed the hackathon's **All Products Pack** and **AI Ultimate** licenses
and brought **Junie CLI (26.9.7)** onto the finished project for the pass AI
agents are best at: reading the whole codebase cold and making it legible and
accessible.

- Junie read the single-file game and authored the project guidelines in
  [`.junie/AGENTS.md`](.junie/AGENTS.md) — architecture, the seven modes, the
  booth state machine, single-file conventions, and a step-by-step smoke-test
  procedure. That file is now the contract any future contributor (human or
  agent) works against.
- Junie then made an **accessibility pass** over `index.html`: descriptive
  `aria-label`s on every interactive control — mode buttons, start/flow
  buttons, HUD controls, initials entry, operator panel — and verified the
  embedded script still parses.
- We diffed Junie's changes line by line before accepting them: **only
  accessibility attributes changed** — zero gameplay, scoring, timing or
  visual changes. That verification step is the workflow in miniature: AI
  proposes, evidence disposes.

## What we'd tell another team

- **Give the agent a contract first.** `.junie/AGENTS.md` (single file, no
  dependencies, don't touch balance) is what made Junie's pass safe to accept.
- **Automate the boring verification.** Scripted playthroughs found the corner-
  pinned orb and the spawn-distance problem; no amount of staring at code did.
- **Keep a human on the fun.** AI can tune numbers all day; "is the queue
  having a good time?" is still a playtest question.

*Built solo for the Cloud9 x JetBrains: Sky's The Limit Hackathon 2026.
JetBrains tools used: Junie CLI + AI Ultimate (All Products Pack redeemed).
Evidence: `.junie/AGENTS.md` in this repo and the accessibility commit history.*
