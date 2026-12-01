# claude-hooks

A personal, portable collection of [Claude Code](https://code.claude.com)
hooks and skills, bundled as a single installable plugin. Install once per
machine; each hook lives as a self-contained module under `core/`, each skill
under `skills/`.

## Modules

| Module | Event | Status | Purpose |
| --- | --- | --- | --- |
| [`lint`](core/lint/README.md) | PostToolUse | ✅ active | Lint/format-check files by extension (md, json/yaml, js/ts, sh, html, py) |
| [`bash-guard`](core/bash-guard/README.md) | PreToolUse | ✅ active | Block dangerous shell commands (rm -rf, disk destruction, secret leaks) + style nudges (grep→rg, find→fd, cat→Read, …) |
| [`git-guard`](core/git-guard/README.md) | PreToolUse | ✅ active | Block direct work on main/master (edits, commits, pushes) + force push + --no-verify + agent-initiated PR merges (`gh pr merge`, `gh api` PUT merge, `git merge` / `git pull <other>` / `git rebase` on main). Within one command line, earlier `cd` / `git checkout` / `git switch` segments decide where the later ones are judged, so `git checkout main && git merge feat && git push` is blocked |
| [`tdd-guard`](core/tdd-guard/README.md) | PreToolUse | 🚧 placeholder | (developed elsewhere — slot reserved) |
| [`context`](core/context/README.md) | SessionStart + UserPromptSubmit | ✅ active | Inject dynamic project context — git state (SessionStart), current time, and opt-in keyword→doc providers: `keyword-docs` + named instances `msg-format` / `db-schema` / `domain-docs` (UserPromptSubmit). Indexes layer project / user-designated / plugin-bundled, so docs work from any cwd and can ship with the plugin |
| [`send-event`](core/send-event/README.md) | all 9 events | ✅ active | Forward every hook event to the local observability collector (never blocks) |
| [`obs-lazy-start`](core/obs-lazy-start/README.md) | SessionStart | ✅ active | Spawn the collector (detached) if it isn't already running |
| [`observability`](core/observability/README.md) | _(server)_ | ✅ active | Collector server: receives, stores (SQLite), redacts & streams hook events to a dashboard |

## Adapters

The guards' rules live in runtime-neutral cores (`core/bash-guard/decide.mjs`,
`core/git-guard/decide.mjs`) that know nothing about a harness. Each adapter is
thin I/O around them, so a rule fixed once is fixed everywhere.

| Adapter | Target | Status | Purpose |
| --- | --- | --- | --- |
| _(built in)_ | Claude Code | ✅ active | `core/*/…​.mjs` — stdin event → `permissionDecision` JSON |
| [`opencode`](adapters/opencode/README.md) | [opencode](https://opencode.ai) | ✅ active | One plugin: bash-guard + git-guard via `tool.execute.before` throw, repeat-retry suppression, and session/tool observation into the same collector (tagged `runtime: "opencode"`). `install.mjs` also links every `skills/<name>` into `~/.config/opencode/skills/` so opencode's `skill` tool reads the same skills. Plus `backfill.mjs` — imports pre-install history (sessions, tool calls, per-step tokens) from `opencode.db` with its original timestamps. Install: [`docs/opencode.md`](docs/opencode.md) |

## Skills

User-invoked procedural skills (not hooks). Live under `skills/<name>/SKILL.md`
and are auto-discovered by the plugin loader; `adapters/opencode/install.mjs`
links the same folders into opencode's skills directory.

| Skill | Invoke | Status | Purpose |
| --- | --- | --- | --- |
| [`agentic-coding-git-workflow`](skills/agentic-coding-git-workflow/README.md) | `/claude-hooks:agentic-coding-git-workflow [setup <topic> [worktree-path] \| finish \| cleanup]` | ✅ active | Personal branch→PR→cleanup flow in one skill: update main → feat branch + worktree at `<main>/../worktrees/<repo>-<topic>` or a path you name (`setup`), commit → check the PR is still open → sync main → push → PR (`finish`), then remove worktree → update main after merge (`cleanup`). The happy-path for what `git-guard` enforces; runs on opencode too. |
| [`svg-diagram`](skills/svg-diagram/SKILL.md) | `/claude-hooks:svg-diagram [스펙.json] [--style KEY]` | ✅ active | Explanatory diagrams as data → generator → SVG instead of hand-placed coordinates: the spec (JSON) holds structure only (cells, order, links), `gen.mjs` computes boxes / routes / labels from the font size, and colors / strokes / fonts are CSS tokens so one of ten styles (incl. `doc`, which follows the host document's tokens) is swapped in by class. Four generators (boxflow · gridmap · sequence · swimlane); a diagram kind without a generator gets its generator first. Outputs an SVG fragment for token-based HTML / Artifact pages, a self-contained preview HTML, or a standalone `.svg` — script 0, external requests 0. |
| [`html-doc`](skills/html-doc/SKILL.md) | `/claude-hooks:html-doc [소스.md \| 주제] [--artifact]` | ✅ active | Design docs / reports as one self-contained HTML page in the mockup-page look (v4: clean-room blue-gray paper, one litho-yellow accent for highlights · badges · markers, heavy system-gothic display titles, big numbers; light and new dark values, AA contrast): authored problem → approach with short text and figures by default, plus md-render (sentences kept as-is, `--derived` footer), general-output and mockup modes. Mockup mode ("시안 만들어줘") lays 8–12 structurally different screen options side by side under one axis line, each with a product reference, the same scenes drawn at real 1440×900 px and shrunk by CSS alone (`tan(atan2(100cqw, 1440px))`), a `:target` 100% view, a comparison table and a reference list (`patterns/mockup.html`, `check.mjs --mockup [--min-opts N]`). Head is four lines — coordinate line (category › subcategory › this doc + related docs) → title → subtitle → meta; the table of contents stays visible (sticky left rail at ≥ 1100 px, a `details` fold below). Figures come from `svg-diagram` (`--style doc`, CSS via `--css --style doc --solid`). `template.html` fixes tokens, type scale (title ≥ 4× body), light/dark, print CSS; `check.mjs` enforces external requests 0 · script 0 · dashes 0 · head order · TOC anchors · duplicate ids · dark tokens in both places. |
| [`arch-map`](skills/arch-map/SKILL.md) | `/claude-hooks:arch-map [레포 경로 \| 스펙.json \| 평가만]` (model-invoked too) | ✅ active | Repo-agnostic architecture analysis → clickable call map (one self-contained HTML page): people → entry points → units (modules · packages · services) → external systems, one arrow per call verified in code. `deps.mjs` prints the unit-to-unit import table (Java · Kotlin · TS · JS · Python: sizes, mutual pairs, biggest files); a spec (JSON: hand-placed boxes, calls, badges, flows, details) goes through `gen.mjs`, whose grid router draws every call as its own line (16px apart, one bend per point, bridges at crossings, hub units as badges) and fills `template.html`; `check.mjs` verifies data consistency, zero shared bend points and zero overlapping lines. Clicking a box opens its details and inner structure; clicking an entry point with a flow numbers the call order. Also covers reading call facts as `file:line`, an adversarial architecture review procedure with a report format, headless-Chrome checks and `--artifact` export. |
| [`analysis-flow`](skills/analysis-flow/SKILL.md) | `/claude-hooks:analysis-flow [업무 설명 \| 지금까지 \| 스펙.json] [--shape lane\|flow] [--style KEY]` | ✅ active | Data-analysis process → flow diagram via `svg-diagram`: collects steps from a written task description or from this session's tool calls (SQL · `curl` · `rg`/`awk` on logs · read CSV/JSON), keeps them in a steps table (number · name · source · full query/command · condition · result · next), asks only the empty cells one question at a time, then writes a `swimlane` spec (lanes = source kinds DB · server log · API · file · calc/judgement · result; default) or a `boxflow` spec (source · query · result rows per box). Renders with style `product` by default, and `appendix.mjs` (dependency-free) appends each step's full query/command under the figure — script 0, external requests 0. Optionally pushes the steps table + SVG as one AKG doc (`akg push <type>/<id> <topic>.akg.md --create`; type asked, default `unclassified`; a schema that refuses the md body answers 400 `validation_failed`, shown as-is). |
| [`squash-import`](skills/squash-import/SKILL.md) | `/claude-hooks:squash-import [<topic>] [--from external/main] [--to samsung/main] [--since <sha>]` | ✅ active | Carry one remote's changes into another as a single squash commit + PR (default `external/main` → `samsung/main`): finds the last imported point by tree match (fallbacks: local ref `refs/squash-import/<remote>/<branch>`, then `--since`), applies only `<last>..<from>` with `git apply --3way` on a `feat/<topic>` worktree branched from `<to>`, writes the PR title / body / commit message as a feature list that passes a scrub check (source remote · host · owner names, `#N`, SHAs: 0 hits), pushes, opens the PR. Files the destination repo fills in on its own (in-house slots, listed per repo in the skill) keep the destination side on conflict and are left out of the tree-match check. Merging stays human — `git-guard` blocks agent-initiated PR merges and pushes to main. |
| [`setup`](skills/setup/SKILL.md) | `/claude-hooks:setup [claude \| opencode \| env \| akg \| check]` | ✅ active | First-time install on a new machine: one fixed checkout → Claude Code (marketplace or `--plugin-dir`) → opencode (`install.mjs`: plugin stub + skill links) → environment variables (`OBS_*` · `CLAUDE_HOOKS_OC_*` · `AKG_*`) → AKG CLI + server + token → a check table. User-invoked only. |
| [`akg-push`](skills/akg-push/SKILL.md) | `/claude-hooks:akg-push [<type>/<id>] [file]` | ✅ active | Push local knowledge into the AKG server via the `akg` CLI: a new md doc or a doc edit (`akg push <type>/<id> <file.md\|file.json> [--create] [--rev <rev>] [--note …] [--dry-run]`; `--create` with a `.md` lands inactive, with a `.json` lands with the file's `status` (the skill writes `"inactive"`), `--rev` stops on 409 instead of overwriting a newer edit), a slot proposal (`akg propose`), a table catalog (`akg catalog-push`). Starts with how a program connects directly — one `Authorization: Bearer` header, token from the `users.yml` agent line or the Keycloak `fdc-voc-agent-a2a` service account, CSRF only on cookie sessions — then one command + check per kind, and what 401 / 403 / 409 mean. Agent-written slots land `inferred`; a human promotes them in the AKG UI. |
| [`akg-absorb`](skills/akg-absorb/SKILL.md) | `/claude-hooks:akg-absorb [<type>/<id> …]` | ✅ active | Melt knowledge from non-first-class AKG docs (voc · manual · unclassified · analysis records …) into the two first-class types: finds active docs whose `absorbed` rev is missing or behind (`akg list --stale-absorbed`, AKG #89; a local `~/.claude/akg-absorbed.json` before #89), splits each into table / column meaning → `db-schema` slot proposals (`akg propose`, text and evidence carried over from the current slot) and rules / criteria / terms → `## 도메인 지식` pieces of the closest `domain-skill` (`akg push --rev`, a source line per piece, diff shown and agreed first; a new inactive knowledge-only draft when none is close), then marks the source with `akg absorb-mark --rev <read rev>`. Promotion stays human. |
| [`akg-mermaid`](skills/akg-mermaid/SKILL.md) | `/claude-hooks:akg-mermaid [문서.md]` (model-invoked too) | ✅ active | Agent guide for `mermaid` fenced diagrams inside AKG md docs (skill · domain · voc …), which the AKG reading view draws since AKG #78 while the text stays text for the BE / LLM: when to draw (flow · branch · request/response · state) and to say the same in prose, where the fence goes, the diagram kinds the bundled mermaid 11.17.2 draws (flowchart TD/LR · sequenceDiagram · stateDiagram-v2 · erDiagram first), what AKG's `securityLevel: "strict"` + `htmlLabels: false` setup does to `click` (a link click breaks the figure), HTML labels, `style`/`classDef`, `%%{init}%%`, `[[ ]]`, a size cap (8 nodes · 10 arrows, from the 720px reading column) and how to read "도식 N 줄" / "N 줄" errors. `check.mjs` (no install) draws every fence with AKG's own `mermaid.min.js` and settings in headless Chrome and reports `FAIL` lines with document line numbers plus width/height and syntax warnings, before `akg push`. |
| [`fdc-chart`](skills/fdc-chart/SKILL.md) | `/claude-hooks:fdc-chart [에이전트.md …]` (model-invoked too) | ✅ active | Agent guide for the ```` ```chart ```` fence (BE #203 · contract v1.33) that sits next to the `sql` fence in an FDC agent md query item, so the BE attaches a `chart` to that query's result tables for the chat graph card and drawer: when to draw (sensor trace · event counts · parameter correlation · sensor × time; one graph per query item), the grammar (`key = value` lines like the map fence, the eight keys `kind` · `x` · `y` · `series` · `facet` · `value` · `bins` · `title` with required keys and defaults, column names = SQL select columns case-insensitive, several columns comma-separated, alias your expressions so the column check runs), a table for picking one of the nine kinds (line · step · area · bar · stacked-bar · scatter · histogram · heatmap · box), many sensors (`series = snsr_id` · `series = snsr_id, chamber_id` · `facet = snsr_type_cd` · wide `y`), three samples that pass BE `scripts/check-flow` (trace line + facet · event bar · heatmap), the six `CHART_*` codes with real check-flow lines, the rejection text `이름: 그래프 펜스 오류로 거부 — N 번째 줄 CODE 사유` and a fix for each, AKG's save check (same codes, pending its PR), and how the card and drawer will look (pending the FE PR). |
| [`fdc-agent-md`](skills/fdc-agent-md/SKILL.md) | `/claude-hooks:fdc-agent-md [에이전트.md …]` (model-invoked too) | ✅ active | One skill for FDC agent md (AKG `domain-skill` md): a "three jobs" table up front (write a new agent md · migrate an old md · fix and check) pointing at the sections to follow; in-house setup (`FDC_BE` · JDK 21 · AKG checkout · headless Chrome · `AKG_SERVER`/`AKG_TOKEN`) and what to do when one is missing (a node one-liner over AKG's `src/flow/agent-md.mjs` in place of check-flow, AKG's save check); the whole md frame (the five `##` sections, data items, md name `^[a-z][a-z0-9-]*$`, `role` main vs sub such as `eqp-scope`, a copyable blank template that passes check-flow) and the one-`## 데이터`-section rule with its rejection text (same in BE and AKG; check-flow `FILE:1 MD …`); AKG registration (`domain-skill` envelope, inactive draft → admin activate, sub before main, `akg push` commands or the raw API with `If-Match` / CSRF, `scripts/reload.sh` and the BE load warnings); a numbered old-md migration procedure around `scripts/convert-ask-to-flow` with an old ↔ new mapping table, a hand-fix table from the 2026-10-28 local migration plus the converter's limits, and a worked sample; then the executable `mermaid` flow fence under `## 데이터`, which the BE compiles into the run graph: where the fence goes, the four node shapes (input `id([글])` = bind name · query `id[글]` = `### id` SQL item · map `id{{글}}` = `### id` map item · flow `id[[글]]` = registered md or subgraph id) plus `subgraph id [글]` … `end`, the edges (`-->` · `-.->` optional input) and allowed caller → callee pairs (a map node stands where a query does; only names the node right before emits flow in, so a later query draws its own `eqp-scope -->` edge), condition labels (always double-quoted: `\|"col in ('a', 'b')"\|`), where every `:var` gets its value (input · caller query column · caller flow · caller map, `duration` · `eqp-scope`), the map node (BE #194 · AKG #88: a ```` ```map ```` fence of `name = expr` lines to rename and compute, a Java expression subset, evaluation rules, `$eqp.index` · `$eqp.size` · `$eqp[n].name` across equipment, two worked samples, three common mistakes), a writing order, the BE check `scripts/check-flow` (same checks as registration: `FILE:LINE CODE MESSAGE` / `OK FILE`, exit 0 · 1 · 2) and AKG drawing check (akg-mermaid `check.mjs`), when the BE rejects a md with flow errors (on read vs on load), how AKG refuses the same errors on save (400 `validation_failed` · 400 `flow_rejected` · `flowWarnings[]` · 409 `data_id_conflict`), every `FlowError` code with a fix (the ten `MAP_*` codes included, their lines md lines), five good samples and common mistakes. Where akg-mermaid's label rules clash with the BE grammar, the BE grammar wins. |
| [`fdc-answer-debug`](skills/fdc-answer-debug/SKILL.md) | `/claude-hooks:fdc-answer-debug [messageId … \| 질문 묶음.jsonl]` (model-invoked too) | ✅ active | Guide for a verification agent (Claude Code · opencode) that checks FDC BE answers: environment (`FDC_URL` · `FDC_AGENT_TOKEN` = agent password · optional `FDC_LINE`) and the two 401 messages; sending one question or a JSONL batch to `POST /api/fdc/v1/agent/answer` and reading `ok` · `reason` · `detail` · `messageId` · `tables[]`; reading that answer's raw debug record with `GET /api/fdc/v1/agent/trace/{messageId}` (BE contract v1.44, own calls only, 404 `not_found` · 400 `invalid_message_id`) and `jq` recipes for step order, flow planning (candidates · scores · `emptyReason`), query verdicts (`arrived` · `blocked` · `failed`), argument sources (`card` · `table` · `pasted` · `llm`), LLM calls with the `<data>` · `<unmet>` blocks and `query_table` runs, and step exceptions; what the record does not carry yet (full SQL and exception chain of a failed query); a per-reason table (`input_required` · `query_failed` · `no_source` · `verdict_failed` · `no_query` · `run_failed` · wrong answer) of where to look and what to do; one `POST /api/fdc/v1/agent/report` per batch with `질문 — 까닭(messageId)` failures. `reference/trace.md` holds every `TraceResponse` field with its BE comment. |
| [`akg-pull`](skills/akg-pull/SKILL.md) | `/claude-hooks:akg-pull` | 🚧 placeholder | Slot for pulling AKG docs into the local mirror `~/.claude/akg/<type>/` via `akg sync` (the same mirror `core/context`'s hub mode reads). Takes over from the retired `keyword-docs-prune` / `db-schema-docs`. |

## Layout

```text
claude-hooks/
├── .claude-plugin/
│   ├── plugin.json        # plugin manifest
│   └── marketplace.json   # this repo doubles as a 1-plugin marketplace
├── hooks/
│   └── hooks.json         # central wiring: every hook, grouped by event
├── core/<module>/         # one self-contained module per hook
│   └── decide.mjs         # (guards) runtime-neutral rules, shared by every adapter
├── adapters/<target>/     # one folder per non-Claude-Code harness (opencode)
├── skills/<name>/         # one self-contained skill (SKILL.md) per workflow
├── docs/                  # design docs + install manuals (docs/opencode.md)
├── global/CLAUDE.md       # user-wide rules, copied to ~/.claude/CLAUDE.md
├── lib/hook-io.mjs        # shared stdin/decision helpers
├── lib/shell-lex.mjs      # shared quote-aware argv lexer (git-guard, bash-guard)
└── README.md
```

Adding a hook = create `core/<name>/`, then add one entry to `hooks/hooks.json`.
Modules reference their own bundled files via `${CLAUDE_PLUGIN_ROOT}` and never
touch the user's project config.

## Requirements

- **Node.js** on `PATH` (hooks are written as `.mjs`).
- Per-module tools — see each module's README. Currently:
  - `lint` → `npm i -g markdownlint-cli2 prettier eslint html-validate` (+ `shellcheck`/`shfmt` static binaries, + `ruff` for Python)

Missing per-module tools cause that hook to **fail open** (it logs a note and
does nothing), so a partial install never breaks your session.

## Install

### Local (development / single machine)

```bash
claude --plugin-dir /path/to/claude-hooks
# reload after edits within a session:
/reload-plugins
```

### Via marketplace (other machines)

Push this repo to GitHub, then on each machine:

```bash
/plugin marketplace add <owner>/claude-hooks
/plugin install claude-hooks@claude-hooks
```

> The `source` in `.claude-plugin/marketplace.json` is `"./"` because this repo
> _is_ the plugin (relative paths resolve against the cloned marketplace repo,
> so this works once it's on GitHub). Alternatives per plugin entry:
>
> - subfolder of a repo → `{ "source": "git-subdir", "url": "owner/repo", "path": "sub/dir" }`
> - another GitHub repo, optionally pinned → `{ "source": "github", "repo": "owner/repo", "ref": "v1.0.0" }`
>
> A single marketplace may mix these, so it can catalog plugins from several repos.

### Global rules

`global/CLAUDE.md` holds the user-wide rules that apply in every repo. Claude
Code reads them from `~/.claude/CLAUDE.md`. The plugin install leaves that file
alone, so copy it on each machine:

```bash
cp global/CLAUDE.md ~/.claude/CLAUDE.md
```

## Notes on hook semantics

Captured from `claude-hooks-syntax.md` / `claude-hooks-10-patterns.md`:

- **Exit codes:** `exit 2` = blocking (stderr fed back to Claude); any other
  non-zero = _fail open_. Never mix `exit 2` with stdout JSON.
- **PostToolUse can't undo** an edit — it runs after the tool. The `exit 2` +
  imperative-stderr pattern turns errors into a correction loop instead.
- `decision:"block"` means **opposite things per event** (PostToolUse: stop the
  loop; Stop: keep going). The lint hook therefore uses `exit 2`, not
  `decision:block`.
