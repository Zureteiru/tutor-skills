# tutor-skills

Agent skills I use to self-study with Claude Code, Gemini/Antigravity and Codex.
Each folder is a standalone skill (`SKILL.md` + `references/`).

| Skill | What it does |
|---|---|
| [`engineering-tutor`](engineering-tutor/SKILL.md) | 1-on-1 mastery tutor for engineering dynamics (Hibbeler) and heat transfer (Çengel). Diagnoses your level, builds a concept roadmap, teaches each method worked-example-first, critiques photos of handwritten solutions, checks every number with Python + `pint`, drills assumptions and offers parameter sims. |
| [`sigma`](sigma/SKILL.md) | General Socratic tutor for any topic, based on Bloom's 2-Sigma mastery learning: Socratic questions, 80% mastery gate, misconception tracking, spaced repetition, HTML dashboards and concept maps. |
| [`tandem-study`](tandem-study/SKILL.md) | Chat-only Codex ⇄ Claude Opus study and research assistant for T3 Code. Claude Opus analyzes PDFs, cross-references persistent memory, generates visuals, and audits accuracy; Codex explains everything in clear Turkish and handles all files/settings purely through chat. Includes copy-paste setup prompts in [`tandem-study/PROMPTS.md`](tandem-study/PROMPTS.md). |

## Install

Copy (or junction/symlink) a skill folder into your agent's skills folder:

- Claude Code: `~/.claude/skills/<skill>/`
- Codex: `~/.agents/skills/<skill>/`
- Gemini/Antigravity: `~/.gemini/config/skills/<skill>/`

Then run `/engineering-tutor`, `/sigma`, or `/tandem-study` (for `tandem-study`, see [`tandem-study/PROMPTS.md`](tandem-study/PROMPTS.md) for zero-setup Turkish copy-paste prompts).

## State

Progress is stored outside the skill, so several agents can share it:

- `~/study/engineering-tutor/<topic>/`
- `~/study/sigma/<topic>/`
- `~/TandemStudy/` (preferences, glossary, memory index, topics, media)

Both skills read an optional `~/study/engineering-tutor/HANDOFF.md` with rules for using two agents on the same topic (one active agent per topic, `session.md` as the only memory). If the file does not exist, the skills work alone as normal.

`engineering-tutor` uses a Python venv at `~/study/engineering-tutor/.venv` with `numpy`, `scipy`, `matplotlib`, `pint` and `pymupdf`.

## Credits

- `sigma` is a modified copy of [Sigma](https://github.com/sanyuan0704/sanyuan-skills/tree/main/skills/sigma) by sanyuan0704 (MIT, see [`sigma/LICENSE`](sigma/LICENSE)). Changes: state pinned to `~/study/sigma/` and multi-agent (Claude ⇄ Gemini) rules.
- `engineering-tutor` is derived from Sigma (MIT, see [`engineering-tutor/LICENSE-sigma`](engineering-tutor/LICENSE-sigma)). Its evaluation rules are based on ideas from Jane Street's `socratic-tutor`.
