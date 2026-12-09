# Wylth AI Operating System

A personalized AI Operating System for building **mutual fund-first WealthTech platforms**. Turns your AI assistant into a thought partner that helps you think, decide, and ship AI-driven workflow automation for Mutual Fund Distributors.

> **Built on the AIS-OS starter kit** — free, MIT-licensed. The structure mirrors how Nate Herk designed AI OS for the AI Automation Society. This kit personalizes itself to **Wylth** via `/onboard` and evolves through `/level-up`, `/audit`, `/grill-me`, `/link`, and `/3d-brain`.

---

## The Litmus Test

> **"While you're not at your desk, your Wylth AIOS observes one real-world event and produces an output that's faster and more accurate than what you'd produce yourself."**

Every design decision rolls up to that test. If a layer, skill, or template doesn't contribute to it, it doesn't ship.

---

## How You'll Know It's Working

Three felt **success indicators** tell you the AI OS is actually changing how you work:

**1. Team-reaches-out:**
> *"A teammate messages you with a question. You realize your AI OS would answer it better, faster, and with exact sources — even if you were awake and free. So you ask your AI OS too. That's the moment you stop being a bottleneck for your own knowledge."*

**2. Context-switching reduction:**
> *"You stop opening new tabs. You stop launching the desktop app. When something new lands, your first move is to ask the AI OS, not to open six things. The default surface for thought work shifts. Silent. Compounding."*

**3. Knowledge-leaves-your-head:**
> *"You stop trying to remember business facts. You don't rehearse what you decided last quarter or what your customer said in that meeting. You trust the retrieval. The AI OS holds the truth, you hold the questions."*

**Personal foundation → company AI-readiness.** Once these indicators show up for one person, the same data architecture powers everything else. Custom dashboards on the data you already collect. Automations on top of the connections you already wired. Team rollout where everyone has theirs. *A company where every operator runs a personal AI OS is a company that's actually AI-ready.*

---

## Two Frameworks

The kit teaches two complementary frameworks. **Three Ms first, Four Cs second.** Without the brain rewire, the architecture is just a folder structure.

### The Three Ms — operator brain (how you think)

| M      | One-liner   |
|----------|-------------|
| **Mindset** | Default Shift, Function Breakdown, Curiosity Rule. *To what extent can AI be leveraged here?* |
| **Method** | Find Constraint → EAD (Eliminate, Automate, Delegate) → Map Process → Pick Autonomy Level → Tie to KPI. |
| **Machine** | Lego Principle, Validation Chain, Bike Method, Intern Rule, Kill Switch. *Boring is beautiful. Workflows beat agents.* |

Full breakdown in `references/3ms-framework.md`. The `/level-up` skill walks you through all three weekly.

> *The Three Ms of AI™ is a trademark of Nate Herk. © 2026 Nate Herk.*

### The Four Cs — architecture (what you build)

| # | Layer        | One-liner                                        | "This layer is in place" test                                                                 |
|---|--------------|------------------------------------------------|------------------------------------------------------------------------------------------|
| 1 | **Context**  | Knows your business                                | Fresh assistant session answers "what does Wylth do and who uses it?" without browsing    |
| 2 | **Connections** | Reaches your stuff                             | "What's my pipeline and what tasks are due?" → live data, no paste                          |
| 3 | **Capabilities** | Knows how to do the work                        | A short phrase triggers a multi-step workflow that produces an artifact                   |
| 4 | **Cadence**  | Runs without being asked                         | Laptop closed. A brief lands in the inbox. A teammate messages it and gets a real answer    |

**Brand line:** Context. Connections. Capabilities. Cadence.

> *The Four Cs of an AI OS™ is a trademark of Nate Herk. © 2026 Nate Herk.*

Dependency graph: Context is non-skippable. Connections + Capabilities can build in parallel. Cadence is last — don't automate workflows that don't work manually.

---

## What Ships — 6 Skills

| Skill        | Type                       | When to run                                                                                 |
|------------|----------------------------|---------------------------------------------------------------------------------------------|
| `/onboard`   | Setup wizard (one-time)    | Day 1, immediately after clone. 7-question interview. Generates the Day-1 file set and fills the shared `CLAUDE.md` and `AGENTS.md` manuals. |
| `/grill-me`  | Saved context interview    | Any time you want to unpack a plan or add more context. Asks one question at a time and saves every answer to `brainstorms/`. |
| `/audit`     | Evidence-based check       | After setup, after a meaningful fix, and weekly while building. Checks routing, freshness, and Claude/Codex compatibility, scores verified reliability, and automatically saves a dated report. |
| `/link`      | Routing helper             | When adding a project, file, folder, or important source. Adds the smallest useful manual/index route and checks it resolves. |
| `/level-up`  | Recurring thinking skill   | Day 14, then weekly. Three Ms interview (Mindset → Method → Machine). One run = one shipped artifact. |
| `/3d-brain`  | Interactive knowledge explorer | Choose your brain's name and categories. Builds a local 3D globe from your selected files, with search, note reading, Cinema, and a branching growth replay. |

---

## Quick Start

### See your AI OS in 3D

Turn your growing collection of notes, projects, and assistant memories into one place you can explore. See which ideas connect, search for something you remember, open the original note, and spot knowledge that needs attention.

Run `/3d-brain` in Claude Code. It asks what to call your brain and which categories to show, with suggested source folders. Then it creates `apps/3d-brain/` using the included application template.

Requires Node.js 22 or newer. The renderer is prebuilt, so the app runs with `node serve.mjs` without installing dependencies.

### First-time setup

1. **Clone the repo** to a working folder on your machine.
2. **Open it in Claude Code.** Run `/onboard`. Answer the 7 questions honestly. Voice samples must be pasted, not described. Takes ~15 minutes. Day-1 file set drops at the end.
3. **Use it for a week.** Bring real questions. Make real decisions. Ask your assistant to record meaningful decisions in `decisions/log.md`.
4. **Day 7:** run `/audit`. Read the Four-Cs gap report. Pick one gap to close.
5. **Day 14:** run `/level-up`. The Three Ms interview surfaces one automation worth building. Build it.
6. **As you grow:** use `/grill-me` to capture new context, `/link` new sources, use `/level-up` for one improvement, and rerun `/audit` to verify it.

---

## Repo Layout

```
Wylth-AIOS/
├── README.md
├── CLAUDE.md                        ← Shared operating manual for Claude Code
├── AGENTS.md                        ← Matching operating manual for Codex
├── EXPANSIONS.md                    ← What to add as you grow
├── LICENSE
├── .gitignore
├── aios-intake.md                   ← Source-of-truth for /onboard. Edit + re-run any time.
├── connections.md                   ← Registry of every system your AIOS can reach
├── context/                         ← About you, your business, your priorities (filled by /onboard)
│   ├── about-me.md                  ← Platform personality & operating principles
│   ├── about-business.md            ← Business model, products, target market
│   ├── customer-pain-points.md      ← MFD customer's daily pains, goals, language
│   ├── unsure-facts.md              ← Unconfirmed facts about Wylth (never claim in content)
│   └── priorities.md                ← 90-day priorities
├── references/
│   ├── 3ms-framework.md             ← The operator brain
│   ├── voice.md                     ← Voice samples for distributor content
│   └── reel-playbook.md             ← Reel format rules and three-hook framework
├── decisions/
│   └── log.md                       ← Append-only record of decisions and why
├── audits/
│   └── today.md                     ← Current audit state (gitignored)
├── outputs/                         ← Generated content like reel scripts (gitignored)
│   ├── reel-client-service-always-on.md
│   └── reel-monday-befor/          ← Reel output folder (gitignored)
├── scripts/
│   └── sync-codex-skills.sh         ← Regenerates the Codex skill copies
├── prompts/                         ← Prompt collections (gitignored)
│   ├── file-analysis.md
│   ├── knowledge-updation.md
│   ├── onboarding.md
│   └── test-questions.md
├── archives/                        ← Old stuff. Don't delete. Move here.
├── .claude/
│   └── skills/
│       ├── onboard/SKILL.md
│       ├── audit/SKILL.md
│       ├── level-up/SKILL.md
│       ├── grill-me/SKILL.md
│       ├── 3d-brain/               ← Skill, portable app template, docs, validation scripts
│       └── link/SKILL.md
├── .agents/
│   └── skills/                      ← Codex copies of all six skills and supporting files
└── sec-brain/                       ← Secondary brain backup (gitignored)
```

See `EXPANSIONS.md` for what to add as you grow (`projects/`, `templates/`, `scripts/`, `.claude/agents/`, sub-OS folders, etc.).

---

## License + Attribution

MIT License. © 2026 Nate Herk.

The Three Ms of AI™ and The Four Cs of an AI OS™ are trademarks of Nate Herk. Both frameworks ship in this repo with attribution. Use freely; don't repackage as your own.

The companion masterclass video walks you through the kit step by step.