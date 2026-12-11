# ProcrastinatorsStudy

An AI tutor skill for **Full-Mark Study OS** — an anti-procrastination, visual, Socratic exam mastery engine that guides students to 100% mastery through micro-sprints, hard-boundary definitions, and spaced active recall.

## Features

- **Zero-Junk Definitions** — Exact terminology with A1-level English, hard boundaries (includes + excludes)
- **Visual-First Learning** — ASCII/Mermaid diagrams before text, max 7 nodes per view
- **Socratic Active Recall** — Four rotating drill modes: Cloze Diagram, Step Trace, Broken Link, Strict Probe
- **Stateful Notebook** — Persistent `study-notebook/` with MINDMAP, GLOSSARY, PROGRESS, WEAKSPOTS
- **Spaced Interleaving** — Surprise reviews every 3 units, automatic re-testing of weak spots
- **Chapter Gates & Final Exam** — Relentless `/grill-me` stress testing, 100% accuracy required for completion

## Quick Start

```bash
# In a chat with an AI that supports skill loading
> study
```

The tutor will:
1. Ingest your source material line-by-line into a Mind Map
2. Show the syllabus overview
3. Calibrate with a 3-question diagnostic (optional)
4. Guide you through 5-stage mastery engine, one micro-unit per turn

## Student Commands

| Command | Action |
|---------|--------|
| `compare [term]` | Zero-junk definition + neighbor contrast table |
| `map` | Full ASCII Mind Map with 0–5 scores |
| `progress` | Chapter progress bars + WEAKSPOTS |
| `grill me [topic]` | Chapter Gate stress test |
| `weakspots` | Drill only missed/confused concepts |
| `harder` / `easier` | Adjust difficulty without dropping facts |
| `just tell me` | Reveal answer immediately, re-test in 2 turns |
| `exam` | Full mixed mock exam |
| `save` / `resume` | Persist/restore session state |

## Installation

Copy `skills/ProcrastinatorsStudy/SKILL.md` into your agent's skills directory, or load it directly in supported environments.

## License

MIT License — see [LICENSE](LICENSE) for details.

## Topics

`agent-skills` `skill-md` `ai-tutor` `study` `active-recall` `socratic-tutor` `ste100` `mermaid`