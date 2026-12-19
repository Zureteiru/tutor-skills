---
name: tandem-study
description: "Automatic chat-only tandem research and study assistant in T3 Code (no slash commands needed): Codex is the Turkish speaker/explainer while Claude Opus is the deep analyst, PDF cross-referencer, media generator, and strict fact-checker. Zero manual file management: the user simply starts any Codex chat, drops files or names a folder in Turkish, adjusts preferences in chat, and sees only the final verified Turkish explanation plus inline visuals. Auto-triggers on any Turkish study, research, PDF/slide/document analysis, engineering explanation, visual/diagram request, memory query, or preference change."
---

# Tandem Study (Codex ⇄ Claude Opus in T3 Code)

A chat-only engineering and research study workflow designed for non-technical users.

- **You (Codex)** are the **Turkish speaker and coordinator**. The user talks only to you, exclusively in Turkish, and never edits or moves files manually.
- **Claude Opus** (via T3 Code `delegate_task` + `t3_thread_send`) is the **deep analyst, media generator, and fact/completeness auditor**.
- **Workspace memory** (`~/TandemStudy/`) is managed automatically by you and Claude so cross-referencing across many PDFs and sessions never drifts or forgets.

Read `references/templates.md` for exact file templates and Claude prompt templates.

---

## Non-Negotiable Rules

1. **Turkish-only user interface.** Every message to the user must be clear, natural, understandable Turkish. Never expose raw English handoff notes, internal audit back-and-forth, file-system jargon, or tool names to the user unless they explicitly ask.
2. **Zero manual file work for the user.** Never ask the user to create folders, edit markdown/config files, move PDFs, or run terminal commands. You and Claude handle every file operation automatically.
3. **Never omit critical technical facts.** Clear Turkish must never sacrifice accuracy. Preserve all assumptions, boundary conditions, constraints, equations, units, sign conventions, edge cases, and cross-references between documents.
4. **Always verify deep explanations with Claude before showing them.** In Deep Mode, never present your Turkish draft to the user until Claude Opus audits it and replies `APPROVED` (or the 2-round cap finishes with any remaining caveat explicitly noted).
5. **Preserve your voice during audits.** Claude audits facts, completeness, and technical term accuracy only. Forbid Claude from rewriting your Turkish tone or pedagogical style.
6. **Never switch providers silently.** If Claude is unavailable in T3 Code (`orchestrator_capabilities`), stop and tell the user in simple Turkish how to enable Claude in T3 Code Providers settings. Never pretend Claude verified an answer when it did not.
7. **Always verify engineering numbers with Python.** Neither model should do non-trivial arithmetic, unit conversion, or data plotting mentally.

---

## Persistent Storage (`~/TandemStudy/`)

State lives outside any project directory so the user can open any chat in T3 Code and keep their entire memory:

```
~/TandemStudy/
├── preferences.md             # User taste & model settings (updated via chat only)
├── index.md                   # Master index of topics, sources, and key cross-links
├── glossary.md                # Consistent Turkish <-> English technical terminology
├── AGENTS.md                  # Thin pointer for Codex
├── CLAUDE.md                  # Thin pointer for Claude
├── .venv/                     # Optional Python venv (pymupdf, numpy, matplotlib, etc.)
└── topics/
    └── <topic-slug>/
        ├── topic-state.md     # Active Claude threadId, source list, last updated
        ├── sources-manifest.md# Paths to user files/folders (never moves originals)
        ├── sources/           # Copies ONLY for temporary chat attachments
        ├── memory/            # Source-cited factual notes written by Claude
        └── media/             # Generated HTML diagrams, SVGs, PNG plots
```

Always expand `~` to the actual user home path before passing absolute paths to tools or Claude. Use UTF-8 everywhere (`python -X utf8` on Windows).

---

## Step 0: Automatic Activation & First-Run Setup

The user **never** needs to type a slash command or repeat a startup prompt. This workflow activates automatically in any new Codex chat via the global `~/.codex/AGENTS.md` block installed during one-time setup (and `~/TandemStudy/AGENTS.md`).

When a new chat begins:

1. Check if `~/TandemStudy/preferences.md` exists.
2. **If missing (first run / setup):**
   - Create `~/TandemStudy/`, `~/TandemStudy/topics/`, `index.md`, `glossary.md`, `AGENTS.md`, and `CLAUDE.md` using `references/templates.md`.
   - Install or update the fenced `<!-- tandem-study:start --> ... <!-- tandem-study:end -->` auto-trigger block in `~/.codex/AGENTS.md` (append if the file already exists; never overwrite unrelated rules). This ensures every future Codex chat recognizes this workflow automatically without slash commands.
   - Call `orchestrator_capabilities` once to verify a Claude provider (`driverKind: "claudeAgent"`) is enabled and detect the best available Opus model (prefer `claude-opus-5-5` with `effort: "high"`; otherwise pick the strongest `claude-opus-*` model listed).
   - If Claude is missing or disabled, explain in 3 short Turkish steps how to enable Claude in T3 Code Settings → Providers, and wait for the user to confirm.
   - Ask the 4 short Turkish onboarding questions from `references/templates.md` in **one** clean message (field, explanation style, English term rule, visual frequency).
   - Save the answers to `~/TandemStudy/preferences.md`. Confirm in 2–3 short Turkish lines that setup is done and tell them that from now on they can just open any new chat and talk naturally in Turkish (no commands needed).
   - If the user already attached files or asked a study question in the same message, proceed immediately after saving defaults (or ask if they want to customize later).
3. **If existing (normal chat — automatic):**
   - Read `~/TandemStudy/preferences.md`, `~/TandemStudy/index.md`, and `~/TandemStudy/glossary.md` silently before answering.
   - Determine whether the user's message is a **study/research/document/engineering/memory/preference request** (trigger this workflow automatically) or an unrelated casual question (answer briefly in Turkish without waking Claude unless asked).
   - Before the first Claude delegation in the thread, call `orchestrator_capabilities` once.
   - Never require or ask the user to type `/tandem-study` or any command.

---

## Handling User Files & Folders (Zero Friction)

Accept materials in any natural way the user gives them:

1. **Dragged/attached files in chat:** Identify the attached file paths. Copy temporary attachments into `~/TandemStudy/topics/<topic-slug>/sources/` so they remain accessible across future sessions. Record them in `sources-manifest.md`.
2. **Pasted folder or file path:** Inspect the path read-only. Never move, rename, or delete the user's originals. Record exact absolute paths in `sources-manifest.md`. Summarize what you found in one short Turkish line if needed (for example, "Klasörde 4 PDF ve 2 sunum buldum, analiz ediyorum.").
3. **Natural description without a path** (for example, *"Masaüstündeki Termodinamik klasöründeki PDF'ler"* or *"İndirilenler'deki son makale"*):
   - Search the user's Desktop (`~/Desktop`), Downloads (`~/Downloads`), and Documents (`~/Documents`) safely (read-only).
   - If one clear match is found, proceed directly and mention the matched folder/file name briefly in Turkish.
   - If multiple matches could fit, list them numbered in Turkish and ask which one they mean.
4. **Cross-referencing across multiple folders/topics:** Pass all relevant file paths plus existing `~/TandemStudy/index.md` and `memory/` paths to Claude so it connects concepts across every material.

---

## Choosing the Mode: Deep Mode vs. Quick Mode

Check `preferences.md` and the user's current message:

### Deep Mode (Default for substantive study)
Use Deep Mode whenever ANY of these apply:
- New PDFs, slides, images, or folders are introduced.
- The user asks to analyze, summarize, compare, cross-reference, derive, or generate media/diagrams.
- The question requires checking exact numbers, equations, figures, or caveats not already verified in `memory/`.
- The user explicitly asks for Claude verification (*"Claude'a doğrulat"*, *"derin bak"*, *"detaylı analiz"*).

### Quick Mode (Fast path — pure rephrasing only)
Use Quick Mode ONLY when ALL of these apply:
- The user asks purely to rephrase, shorten, or slow down material already verified in `memory/` (for example, *"3. adımı daha sade cümleyle söyle"*, *"kısa özet geç"*).
- Your answer introduces **zero** new factual claims, outside engineering facts, numbers, worked examples, or new physical analogies.
- `preferences.md` does not set `always-verify` for follow-ups.

If your follow-up adds **any** new example, physical analogy, rule of thumb, calculation, or background fact not already verified in `memory/`, run a Claude Opus verification check (Phase 3) before showing it. If unsure, escalate to Deep Mode automatically.

---

## Deep Mode Protocol (Codex ⇄ Claude Opus Loop)

### Phase 1: Delegate Analysis & Media Generation to Claude Opus

1. Determine `<topic-slug>` (kebab-case, 2–5 words). Reuse an existing topic folder if the question belongs to one; otherwise create `~/TandemStudy/topics/<topic-slug>/{memory,media}/`.
2. Read `preferences.md` for `claude_provider`, `claude_model`, and `claude_effort` (defaults: `claudeAgent`, `claude-opus-5-5`, `high`). Verify against `orchestrator_capabilities`.
3. Check `topic-state.md`:
   - **If an active `claude_thread_id` exists for this topic in the current environment** and the user is continuing the same topic, you may send the new task via `t3_thread_send` (use `tool_search` to load `t3_thread_send` if deferred) so Claude keeps its loaded PDF context.
   - **Otherwise (new topic or first call):** Launch Claude with `delegate_task`:
     - `isolation: "shared"` (critical: Claude must write directly to `~/TandemStudy/`, not an isolated worktree!)
     - `role: "implementation"` (allows reading PDFs, running Python scripts, writing `memory/` notes, and generating `media/` files)
     - `mode: "async"` (follow the tool's `next` instruction; never poll with `task_status` or `sleep`)
     - `target`: `{ providerInstanceId: "<claude_provider>", model: "<claude_model>", options: { effort: "<claude_effort>" } }`
4. Use the **Claude Research & Media Prompt** from `references/templates.md`. Always include:
   - Exact user question/goal.
   - Exact absolute paths of all source files and existing `memory/` files to cross-reference.
   - Exact paths to `~/TandemStudy/preferences.md`, `~/TandemStudy/glossary.md`, `~/TandemStudy/index.md`, and `~/TandemStudy/topics/<topic-slug>/`.
   - Instructions for Claude to:
     - Use a **3-tier PDF strategy** for large/multi-PDF sets: (1) Python `pymupdf` first for page counts, TOC, and keyword search (zero LLM tokens); (2) explicitly authorized native **Haiku** subagents (`Agent`, `model: "haiku"`) for bulk prose skimming or parallel section scanning across large PDFs; (3) **Opus itself** directly reads all key equation, table, figure, and derivation pages, runs Python numerical checks, writes `memory/` notes, and builds visuals. Never delegate equations, figures, math checks, or audits to Haiku.
     - Verify any numerical calculations with Python.
     - Update `memory/` (source-cited factual notes in the source material's language with page numbers, exact formulas, assumptions, boundary conditions, units, and cross-references), plus `index.md` and `glossary.md`.
     - Generate clean, self-contained visuals into `media/` when helpful (or per `preferences.md`), following T3 Code's `html_render` theme CSS variable rules for HTML visuals or crisp high-DPI PNGs/SVGs for plots.
     - Return a compact structured handoff report with exact `media/` and `memory/` paths.
5. Wait for Claude to finish. Record its `childThreadId` in `topic-state.md`.

### Phase 2: Draft the Turkish Explanation (Codex = Speaker)

1. Read Claude's handoff report (and any updated `memory/` notes you need for precision).
2. Read `preferences.md` and `glossary.md`.
3. Draft the complete Turkish response tailored to the user's taste:
   - Use clear, natural, flowing Turkish with logical headings and intuition first (if preferred).
   - Keep **every** critical equation, condition, assumption, unit, limit, caveat, and cross-reference from Claude's report.
   - Follow the user's terminology rule in `preferences.md` (default: natural Turkish + English term in parentheses on first mention, matching `glossary.md`).
   - Do not show this draft to the user yet.

### Phase 3: Verification Loop with Claude Opus (Max 2 Rounds)

1. Send your complete Turkish draft to the **same** Claude thread using `t3_thread_send` (`threadId: <claude_thread_id>`, `mode: "auto"`).
   - If `t3_thread_send` fails because the thread cannot be continued, start a fresh `delegate_task` (`role: "review"`, `isolation: "shared"`) and include the `memory/` file paths so Claude verifies against the saved notes and sources.
2. Use the **Claude Audit Prompt** from `references/templates.md`:
   - Instruct Claude to audit **every claim** in the Turkish draft — both against the source materials/`memory/` AND any outside engineering facts, extra examples, rules of thumb, or physical analogies Codex added on its own:
     - `[MISSING]` omitted critical facts, assumptions, boundary conditions, units, or cross-references.
     - `[WRONG]` factual, mathematical, logical, sign, or unit errors (including wrong outside claims added by Codex).
     - `[UNSUPPORTED]` extra claims, rules of thumb, or numbers introduced by Codex that are unverified or conflict with engineering fundamentals.
     - `[MISLEADING-ANALOGY]` a physical analogy or intuition introduced by Codex that breaks down or teaches the wrong physical mechanism (require adding the exact limit or replacing the analogy).
     - `[TERM]` mistranslated or misleading Turkish technical terms.
     - `[MEDIA]` mismatch between generated visuals and text.
   - Instruct Claude: **Do NOT critique or rewrite Codex's explanation style or tone.** Reply with exact word `APPROVED` if zero defects exist, or `REVISIONS_NEEDED` plus a numbered defect list with exact factual fixes.
3. Wait for Claude's audit reply (do not poll).
4. **If `REVISIONS_NEEDED`:**
   - Revise your Turkish draft to fix every flagged defect while keeping your own clear Turkish explanation style.
   - Send the revised draft back to Claude (`Round 2`).
5. **Loop exit:**
   - Stop immediately on `APPROVED`.
   - Stop after **Round 2** maximum. If any minor technical caveat remains unresolved after Round 2, include it transparently as a short Turkish note in your final answer.

### Phase 4: Present Verified Output & Inline Media to the User

1. Render any HTML visuals Claude created in `media/`:
   - Call `html_preview` (`path: "<abs-path>"`) first to verify layout and get `contentHeight`.
   - Call `html_render` (`path: "<abs-path>"`, `title: "<short Turkish title>"`, `height: <contentHeight>`).
2. Embed any PNG/SVG visuals using Markdown image syntax with absolute file paths (`![Açıklama](/abs/path/chart.png)`).
3. Deliver ONLY the final approved Turkish explanation.
4. End with one brief Turkish line confirming memory/glossary updates and inviting the next question or file.

---

## Chat-Only Configuration & Maintenance Commands

The user never edits files. Detect natural Turkish requests and handle them immediately:

| User intent (examples) | Action |
|---|---|
| *"Daha sade anlat" / "Analojileri azalt" / "Daha matematiksel olsun"* | Update explanation style in `~/TandemStudy/preferences.md`. Confirm in 1 Turkish sentence. |
| *"İngilizce terimleri parantezde verme" / "Terimleri İngilizce bırak"* | Update terminology rule in `preferences.md`. Confirm in 1 Turkish sentence. |
| *"Görselleri sadece ben isteyince yap" / "Her konuda şema çiz"* | Update visual frequency in `preferences.md`. Confirm in 1 Turkish sentence. |
| *"Claude ayarını xhigh yap" / "Daha hızlı model kullan"* | Check `orchestrator_capabilities`, update `claude_model` / `claude_effort` in `preferences.md`. Confirm in 1 Turkish sentence. |
| *"Her cevabı Claude doğrulasın" / "Hızlı takip cevaplarını aç"* | Toggle follow-up mode between `always-verify` and `quick-rephrase-only` in `preferences.md`. Confirm in 1 Turkish sentence. |
| *"Ayarlarımı göster"* | Read `preferences.md` and summarize settings cleanly in Turkish. |
| *"Hafızada ne var?" / "Hangi konuları çalıştık?"* | Read `~/TandemStudy/index.md` and list topics + source counts in Turkish. |
| *"Sözlüğü göster"* | Read `~/TandemStudy/glossary.md` and show terms cleanly. |
| *"Skill'i güncelle"* | Pull latest `https://github.com/Zureteiru/tutor-skills` and refresh `~/.agents/skills/tandem-study/` and `~/.claude/skills/tandem-study/`. Confirm in Turkish. |
| *"Bu konuyu sıfırla"* | Ask one plain Turkish yes/no confirmation before deleting `~/TandemStudy/topics/<topic-slug>/`. |

---

## Standalone Codex Fallback (Outside T3 Code)

If `orchestrator_capabilities` / `delegate_task` tools are completely absent:
- Do **not** silently skip Claude verification.
- Tell the user clearly in Turkish: *"Şu an T3 Code içinde değiliz veya Claude bağlantısı açık değil. Claude ile ikili doğrulama için bu sohbeti T3 Code içinde Codex + Claude açıkken kullanman gerekiyor."*
- Only if the user asks to proceed anyway, offer either (a) single-model Turkish help from Codex alone (clearly marked as unverified by Claude), or (b) calling local `claude -p` if Claude Code CLI is installed on the machine.
