# tutor-skills

Agent skills I use to self-study with Claude Code, Gemini/Antigravity and Codex.
Each folder is a standalone skill (`SKILL.md` + `references/`).

| Skill | What it does |
|---|---|
| [`engineering-tutor`](engineering-tutor/SKILL.md) | 1-on-1 mastery tutor for engineering dynamics (Hibbeler) and heat transfer (Çengel). Diagnoses your level, builds a concept roadmap, teaches each method worked-example-first, critiques photos of handwritten solutions, checks every number with Python + `pint`, drills assumptions and offers parameter sims. |
| [`exam-tutor`](exam-tutor/SKILL.md) | Exam-driven tutor for **any subject and any timeframe**. Builds a dated plan from the exam date, format and target score (topic triage, phases, dated score checkpoints), teaches each method with a ladder (tiny → standard → faded → unaided), repairs every failed check in the same session, and runs timed practice and full mocks with a partial-credit rubric. |
| [`sigma`](sigma/SKILL.md) | General Socratic tutor for any topic, based on Bloom's 2-Sigma mastery learning: Socratic questions, 80% mastery gate, misconception tracking, spaced repetition, HTML dashboards and concept maps. |
| [`tandem-study`](tandem-study/SKILL.md) | Chat-only Codex ⇄ Claude Opus study and research assistant for T3 Code (no slash commands needed). Claude Opus analyzes PDFs, cross-references persistent memory, generates visuals, and audits accuracy; Codex explains everything in clear Turkish and handles all files/settings purely through chat. Drop [`tandem-study/KURULUM.md`](tandem-study/KURULUM.md) into a Codex chat and say `uygula`. |

## Install

Copy (or junction/symlink) a skill folder into your agent's skills folder:

- Claude Code: `~/.claude/skills/<skill>/`
- Codex: `~/.agents/skills/<skill>/`
- Gemini/Antigravity: `~/.gemini/config/skills/<skill>/`

Then run `/exam-tutor`, `/engineering-tutor` or `/sigma`, or just ask to be tutored on a topic. For `tandem-study`, drop [`tandem-study/KURULUM.md`](tandem-study/KURULUM.md) into a Codex chat and say `uygula` (or paste [`tandem-study/PROMPTS.md`](tandem-study/PROMPTS.md)) once — after that, every new Codex chat auto-activates with no slash commands.

## State

Progress is stored outside the skill, so several agents can share it:

- `~/study/engineering-tutor/<topic>/`
- `~/study/sigma/<topic>/`
- `~/study/exam-tutor/` (plan, profile, one folder per topic)
- `~/TandemStudy/` (preferences, glossary, memory index, topics, media)

Both skills read an optional `~/study/engineering-tutor/HANDOFF.md` with rules for using two agents on the same topic (one active agent per topic, `session.md` as the only memory). If the file does not exist, the skills work alone as normal.

`engineering-tutor` uses a Python venv at `~/study/engineering-tutor/.venv` with `numpy`, `scipy`, `matplotlib`, `pint` and `pymupdf`.

## Credits

- `sigma` is a modified copy of [Sigma](https://github.com/sanyuan0704/sanyuan-skills/tree/main/skills/sigma) by sanyuan0704 (MIT, see [`sigma/LICENSE`](sigma/LICENSE)). Changes: state pinned to `~/study/sigma/` and multi-agent (Claude ⇄ Gemini) rules.
- `exam-tutor` is derived from Sigma (MIT, see [`exam-tutor/LICENSE-sigma`](exam-tutor/LICENSE-sigma)) and from `engineering-tutor`.
- `engineering-tutor` is derived from Sigma (MIT, see [`engineering-tutor/LICENSE-sigma`](engineering-tutor/LICENSE-sigma)). Its evaluation rules are based on ideas from Jane Street's `socratic-tutor`.
