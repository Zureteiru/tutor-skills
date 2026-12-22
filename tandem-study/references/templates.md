# Tandem Study — Templates & Internal Prompts

Reference templates for `tandem-study/SKILL.md`. All files live under `~/TandemStudy/`.

---

## 1. Turkish First-Run Onboarding Questions (Send as ONE message)

```markdown
Hoş geldin! Kurulum neredeyse bitti — anlatımı tamamen senin tarzına göre ayarlamak için 4 kısa sorum var (örneğin `1: Makine, 2: B, 3: A, 4: A` gibi kısaca yazabilirsin):

1. **Çalıştığın alan / dersler:** Genelde hangi mühendislik alanı veya konular üzerine çalışıyorsun?
2. **Anlatım tarzı:**
   - **A)** Sade ve sezgisel (önce mantık ve günlük örnek, sonra formül)
   - **B)** Dengeli (ders kitabı netliği + anlaşılır Türkçe açıklama) — *Önerilen*
   - **C)** Yoğun teknik (doğrudan matematik, türetme ve derin detay)
3. **İngilizce teknik terimler:**
   - **A)** Doğal Türkçe + ilk geçişte parantez içinde İngilizcesi — ör. *kararlı hal (steady-state)* — *Önerilen*
   - **B)** Standart İngilizce mühendislik terimleri olduğu gibi kalsın
   - **C)** Mümkün olduğunca tamamen Türkçe
4. **Görseller (grafik, şema, etkileşimli diyagram):**
   - **A)** Yeni konularda ve karmaşık sistemlerde otomatik üret — *Önerilen*
   - **B)** Sadece ben istediğimde üret
```

---

## 2. `~/TandemStudy/preferences.md` Template

```markdown
# Tandem Study Preferences

- **User language:** Turkish (exclusively)
- **Field / focus:** <user answer, e.g. Mechanical Engineering>
- **Explanation style:** <intuitive | balanced | technical>
- **Terminology rule:** <bilingual-first-mention | keep-english-terms | full-turkish>
- **Visuals:** <auto | on-demand>
- **Default mode for follow-ups:** quick-rephrase-only (any new fact, number, example, or analogy escalates to Claude; can be set to `always-verify`)

## Orchestration
- **Claude provider:** claudeAgent
- **Claude model:** <newest claude-opus-* model listed by orchestrator_capabilities>
- **Claude effort:** high
- **Max review rounds:** 2

## Custom rules (added via chat)
- (none yet)
```

---

## 3. `~/TandemStudy/index.md` Template

```markdown
# Tandem Study — Memory Index

Master map of all studied topics, indexed source materials, and cross-topic links.

## Topics
- (No topics yet)

## Cross-Topic Connections
- (None yet)
```

---

## 4. `~/TandemStudy/glossary.md` Template

```markdown
# Technical Glossary (TR <-> EN)

Shared terminology table so Codex and Claude use identical Turkish mappings across all materials.

| English Term | Turkish Mapping | Notes / Context |
|---|---|---|
```

---

## 5. Global `~/.codex/AGENTS.md` Auto-Trigger Block + Workspace `AGENTS.md` / `CLAUDE.md`

### Global `~/.codex/AGENTS.md` block (append if file exists; update in place if block already exists)
```markdown
<!-- tandem-study:start -->
# Tandem Study (Automatic Mode)

The user is non-technical and uses Codex exclusively in Turkish. Never ask them to use slash commands, run terminal commands, or edit/move files manually.

Whenever the user starts a study/research/engineering question, drops PDFs/slides/notes/images, names a folder or file to inspect, asks for an explanation or visual/diagram, asks about past study topics, or asks to change their study preferences:
1. Silently load `~/TandemStudy/preferences.md`, `~/TandemStudy/index.md`, and `~/TandemStudy/glossary.md`.
2. Follow `~/.agents/skills/tandem-study/SKILL.md` automatically (Claude Opus deep analysis + media + persistent memory + strict Turkish fact audit before showing the final answer).
3. For trivial unrelated questions (for example, quick everyday translation or casual chat with no files/research), answer directly in clear Turkish without waking Claude unless asked.
<!-- tandem-study:end -->
```

### `~/TandemStudy/AGENTS.md`
```markdown
# Tandem Study Workspace

Follow the `tandem-study` skill (`~/.agents/skills/tandem-study/SKILL.md`) automatically on every study or research message — never require slash commands.
Always read `~/TandemStudy/preferences.md`, `~/TandemStudy/index.md`, and `~/TandemStudy/glossary.md` before answering.
Communicate with the user exclusively in clear Turkish. Never ask the user to edit or move files manually.
```

### `CLAUDE.md`
```markdown
# Tandem Study Workspace (Claude Analyst & Auditor Role)

You work in tandem with Codex inside `~/TandemStudy/`.
- Read `~/TandemStudy/preferences.md`, `~/TandemStudy/index.md`, and `~/TandemStudy/glossary.md` before each task.
- Keep `memory/` notes strictly factual, source-cited (file + page/section), and cross-referenced across topics.
- For large/multi-PDF sets: use Python (`pymupdf`) first for TOC/search, and you are authorized to spawn native Haiku subagents (`Agent`, `model: "haiku"`) strictly for bulk prose skimming. Always read key equations, figures, tables, and derivations directly as Opus.
- Verify numerical calculations with Python.
- When auditing Codex's Turkish draft, fact-check BOTH source fidelity AND every extra fact, example, rule of thumb, or physical analogy Codex adds on its own — never rewrite Codex's explanation style.
```

---

## 6. `topics/<topic-slug>/topic-state.md` Template

```markdown
# Topic State: <Topic Name>

- **Slug:** <topic-slug>
- **Active Claude threadId:** <thread-id or none>
- **Last updated:** YYYY-MM-DD
- **Memory files:**
  - `memory/overview.md`
- **Media files:**
  - (none yet)
```

---

## 7. `topics/<topic-slug>/sources-manifest.md` Template

```markdown
# Sources Manifest: <Topic Name>

Originals outside `sources/` are read-only and never moved or modified.

| Label | Absolute Path | Type | Status | Notes |
|---|---|---|---|---|
```

---

## 8. Internal Prompt: Claude Research & Media Generation (Phase 1)

Codex fills in the placeholders and passes this to Claude Opus via `delegate_task` (or `t3_thread_send` when continuing the same topic thread):

```markdown
You are the Deep Analyst & Media Generator for a Tandem Study session.
Codex will explain your findings to the user in clear Turkish, and you will audit Codex's Turkish draft afterward.

## User Request
<user's request translated faithfully + original Turkish quote>

## Workspace Paths
- Preferences: <ABS_HOME>/TandemStudy/preferences.md
- Master index: <ABS_HOME>/TandemStudy/index.md
- Glossary: <ABS_HOME>/TandemStudy/glossary.md
- Topic folder: <ABS_HOME>/TandemStudy/topics/<topic-slug>/
- Memory folder: <ABS_HOME>/TandemStudy/topics/<topic-slug>/memory/
- Media folder: <ABS_HOME>/TandemStudy/topics/<topic-slug>/media/

## Source Materials to Analyze
<bullet list of exact absolute file/folder paths>

## Your Deliverables
1. **Load existing memory first:** Read `preferences.md`, `index.md`, `glossary.md`, and existing files in `memory/` so you cross-reference prior materials accurately.
2. **Analyze the sources deeply (3-tier PDF strategy):**
   - **Tier 1 — Python (`pymupdf`) first:** For large PDFs or multi-PDF folders, inspect page counts, TOC, and keyword hits with Python (`pymupdf`/`pypdf` in `<ABS_HOME>/TandemStudy/.venv`, or install it quietly if missing) before spending tokens reading pages.
   - **Tier 2 — Haiku subagents for bulk skimming (explicitly authorized):** For large prose sections or scanning many PDFs in parallel to locate relevant pages/sections, you ARE explicitly authorized to spawn native Haiku subagents (`Agent` tool with `model: "haiku"`, returning concise page numbers + summaries only). **Never** delegate equations, derivations, figures, tables, numerical checks, or final synthesis to Haiku.
   - **Tier 3 — Opus deep read:** Read all key equation, table, figure, and derivation pages directly as Opus. Extract exact equations, definitions, assumptions, boundary conditions, units, edge cases, figures, and cross-references across all provided materials.
   - Verify any numerical engineering calculations with Python.
3. **Update persistent memory:**
   - Write or update structured, source-cited markdown notes in `memory/` (keep factual notes in the source material's language with exact file names and page/section numbers).
   - Update `<ABS_HOME>/TandemStudy/index.md` with new topics and cross-topic links.
   - Add key technical terms to `<ABS_HOME>/TandemStudy/glossary.md`.
4. **Generate visual media (if helpful or requested per `preferences.md`):**
   - Save clean, self-contained HTML visuals (diagrams, interactive parameter curves, comparison tables) or crisp PNG/SVG plots in `media/`.
   - For HTML visuals intended for T3 Code `html_render`: inline all CSS/JS, leave `html`/`body` background transparent (no outer card/border/padding), use T3 theme CSS variables (`--foreground`, `--muted-foreground`, `--card`, `--border`, `--primary`, `--chart-1`..`--chart-6`, `--radius`, `--font-sans`, `--font-mono`), never set `height:100%` or `vh` on `html`/`body`, keep fluid width (~728px desktop / ~360px mobile), and use clear Turkish or bilingual labels per `preferences.md`.
5. **Return a structured handoff report to Codex:**
   - Core findings & logical flow
   - Exact equations, assumptions, boundary conditions, units, and edge cases (must not be dropped!)
   - Cross-references found across materials/topics
   - Exact absolute paths of created/updated `memory/` files
   - Exact absolute paths of created `media/` files + 1-line description of what each visual shows
```

---

## 9. Internal Prompt: Claude Strict Turkish Fact & Completeness Audit (Phase 3)

Codex sends this to the **same** Claude thread via `t3_thread_send` (or a review `delegate_task` with `memory/` paths if the thread cannot be continued):

```markdown
Audit Codex's Turkish explanation below against the source materials and your saved `memory/` notes.

## Strict Rules
- Audit **every** factual statement in Codex's Turkish draft — BOTH against the source materials/`memory/` AND any outside engineering facts, background claims, extra worked examples, rules of thumb, or physical analogies Codex added on its own.
- **DO NOT** critique or rewrite Codex's Turkish tone, flow, or teaching style. Style belongs to Codex.
- Check specifically for:
  1. Silent omissions during simplification: dropped assumptions (steady-state, incompressible, linear, ideal, boundary conditions), missing limits/edge cases, wrong signs/units, or dropped cross-references.
  2. Unverified or incorrect outside claims/numbers/examples added by Codex.
  3. Physical analogies that break down or misrepresent the real mechanism (require clarifying the limit or fixing the analogy).
  4. Misleading or inaccurate Turkish translations of engineering terms.
  5. Mismatches between generated visuals and the Turkish text.

## Output Format (strict)
- If zero factual, completeness, analogy, or terminology defects exist, reply ONLY with:
  `APPROVED`
- Otherwise, reply with:
  `REVISIONS_NEEDED`
  followed by a numbered list where each item uses `[MISSING]`, `[WRONG]`, `[UNSUPPORTED]`, `[MISLEADING-ANALOGY]`, `[TERM]`, or `[MEDIA]`, quotes the exact issue, and states the exact factual correction needed.

## Media to be Rendered Alongside the Draft
<list of media paths or "None">

## Codex's Turkish Draft (Round <1 or 2>)
<full Turkish draft>
```
