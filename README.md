# vibe-model

A requirements-first V-model workflow for AI coding agents, distributed as Markdown files. It takes features or multi-milestone epics from discovery through verified delivery. Requirements and test evidence stay on disk after a milestone closes; design docs stay scoped to the active slice.

Install it in your agent's skills directory. Phase 0 maps changed surfaces to installed skills and repo guidelines without manual prompting. Phase 1 traces codebase premises to source before design starts. Fresh subagents gate design and implementation transitions, and multi-milestone state lives in plain files across context compactions.

Because state and review criteria live on disk instead of model memory, smaller harnesses can run this workflow too. It ran in `agy` (Antigravity CLI) before newer models landed. In CI, Claude Code runs a single-milestone `hello.py` smoke test (grilling skipped) on fast, smaller-tier models.

## How the loop runs

```text
                  OUTER LOOP (Multi-Milestone Epic)
  [Epic Plan: Active Checklist] -> [Handoff | Learnings | Milestone Notes]
                    |                               ^
                    |                               |
    +================ INNER V-LOOP (Per Milestone) =================+
    |           Phase 0: Skills Inventory Gate (mandatory)          |
    |                               |                               |
    |           Phase 1: Discovery & Grilling                       |
    |                               v                               |
    | Phase 2: Intent & Design                    Phase 4: Verify   |
    |  \    requirements   <-------------------->  acceptance test  |
    |   \    BDD journeys  <-------------------->  integration/unit |
    |    \    prototype    <-------------------->  review + checks  |
    |     \                                       /                 |
    |      \             Phase 3: Build          /                  |
    |       \         (TDD logic, BDD journeys) /                   |
    |        \_________________________________/                    |
    +===============================================================+
                    |
                    v
       Milestone Wrap-up: Docs Sync -> Repo Gates -> Iteration Review -> Commit
                    |
                    v
       Compact -> Re-read plan -> Next milestone Phase 0
```

Each milestone spins Phases 0 through 4. Phase 2 defines requirements and BDD (Behavior-Driven Development) journeys; Phase 3 implements them with TDD (Test-Driven Development) for isolated logic and tests for observable journeys. Any phase can loop back to the earliest phase it invalidates. Changes to requirements or design re-enter grilling for explicit user approval. Fixes inside implementation or verification proceed without extra sign-off.

During Milestone Wrap-up, Docs Sync updates the plan checklist plus requirements statuses, consolidates learnings, and syncs affected docs or Architecture Decision Records (ADRs). Existing repo instructions always override these defaults (including catalogs like mini-ASPICE, a lightweight Automotive SPICE format, plus existing ADR layouts or commit conventions).

## Automatic skill orchestration

Phase 0 maps each changed surface (code path, config, or trust boundary) to skills already installed on your machine and to repo guideline docs, with no manual skill prompting. It reads `~/.agents/skills-inventory.md` and `./.agents/skills-inventory.md` when present. When either file is missing, it scans installed skills plus local instructions. It then records the gap in the gate table and can author `./.agents/skills-inventory.md`. For low-risk slices (an isolated fix, refactor, or docs edit), Phase 0 shrinks to a single-line map while keeping the security trigger check active.

| Phase 0 step | What it inspects | Output |
|---|---|---|
| Skill mapping | Installed skills plus inventories and guideline docs (style guides, coding standards, architecture docs, ADRs) | Gate table with explicit statuses (`read`, `scheduled`, `not applicable`, `blocked`). Recommends companion skills for uncovered surfaces such as security or UI design. |
| Trust-boundary security trigger | Auth, authorization, security rules (e.g. `firestore.rules`, firewall configs, secure boot), untrusted input, key or credential storage, update/boot paths, memory-unsafe code, or concurrency-critical code | Loads the mapped security skill as `read` before Phase 1 and schedules a mandatory `security-review` gate before milestone close. |
| Guardrails setup | Repo instructions, manifests, `Makefile`/`justfile`, `scripts/`, hooks, CI workflows | Writes discovered build/typecheck/lint/test commands (plus requirements-catalog validators) into a **Gate commands** table. Marks absent baseline checks `missing` for Phase 1 grilling. |
| Durable-invariant sync | The repo's authoritative agent-instructions file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, etc.) | Proposes durable process lessons as candidate edits (asks first). Runs any repo instruction-sync script afterward. |

Before each phase starts, the orchestrator loads every skill marked `scheduled` for that phase and instructs reviewers to check the slice against it. `vibe-model` ships no companion skills of its own. It coordinates the ones you already installed and falls back to repository guidelines when none exist.

## Evidence-first exploration before design

Before accepting a design or context brief (the compact summary passed to a coding subagent), Phase 1 fans out four read-only discovery subagents. These subagents report facts only; they never propose designs or edit files.

| Discovery sweep | Reads and reports |
|---|---|
| Instructions | `AGENTS.md`, `CLAUDE.md`, and nested copies to establish authority and overrides |
| Guidelines | Style guides plus lint configs and architecture docs binding changed paths |
| Tooling | CI workflows plus scripts, manifests, hooks, and validators to verify or amend the Phase 0 Gate commands table |
| Skills | Every phase-map entry (`read` and `scheduled`) to confirm each skill exists along with its trigger and slice scope |

The orchestrator merges those reports into the phase map and checks an **Exploration floor**. The Planning gate reviewer returns `FIX-FIRST` if a premise lacks a locator or leaves a sibling path unhandled.

1. Trace quantity premises to consumption. Follow units, limits, ratios, or scaling factors through every transformation with reproducible locators (`file:line` preferred; spec sections or config keys when no line applies). Identifier names and comments do not count as evidence.
2. Prove reachability either way. Trace each entry point or config source through storage and transformations to its consumer. Claims like "legal-but-unused" or "latent-only" require direct evidence.
3. Enumerate all branches at every changed code location. Record parallel implementations plus gated/ungated paths, alternate modes, and lifecycle paths. Changing one branch while a sibling bypasses the fix counts as a design gap unless explicitly excluded.
4. Check a semantic code index first if the repo has one (such as `graphify`, a semantic code-graph tool; recommended, not required). Pair index queries with repo-wide sweeps so incomplete indexing cannot hide sibling paths.

Verified premises travel inside every context brief with reproducible locators (`file:line` preferred). Implementing subagents re-verify those premises against the tree as step one. On any mismatch, the subagent halts and returns the slice to discovery. Unverifiable premises become explicit grill questions or discovery tasks.

## Built-in grilling and independent review gates

When decisions stay open, Phase 1 runs a built-in grilling interview (no external skill required). Agents read discoverable facts from the repo first. They map remaining choices as a decision tree and ask one branch at a time with concrete options plus a single recommendation until shared understanding is confirmed. For repos that use ADRs, the same interview writes a `docs/adr/NNNN-<slug>.md` (by default) when a decision passes three checks: hard to reverse; involves a real trade-off; surprising without context.

Once design or code exists, fresh subagents with no authoring history run the stage gates below. Match or exceed the author's model tier (same-tier fresh context works on single-model setups). Reviewers cannot edit what they review, and they always load the exact Phase 0 skills and repo guidelines.

| Gate | Runs when | Verdict / effect | What the reviewer checks |
|---|---|---|---|
| `planning-gate` (always on) | After Phase 2 | `GO` / `FIX-FIRST` / `NO-GO` before Phase 3 | Requirements (tracing to ADR if used) plus BDD scenarios and design/prototype |
| `implementation-gate` (always on) | After Phase 3 | `GO` / `FIX-FIRST` / `NO-GO` before Phase 4 | Changed-file diff plus spec adherence and test coverage |
| `guidelines-review` (optional) | After Phase 3 | Advisory unless promoted (enabled on request or in Phase 1 grilling) | Changed-file diff against `docs/style-guide.md` and mapped guidelines |
| `security-review` (auto on trigger) | After Phase 4 | Mandatory before milestone close when trust boundaries were touched | Trust-boundary diff judged with the Phase 0 security skill |
| Iteration review (always on for epics) | Inside Milestone Wrap-up, after Repo Gates and before Commit | Findings triaged into plan, learnings, debt, or immediate fixes | Completed V-loop across architecture plus diff and notes truthfulness (low-risk slices drop to one reviewer plus truthfulness check) |

Code findings follow `file:line: severity: problem. fix.` Iteration review process findings follow `plan|notes|requirements: section: problem. fix.` A `FIX-FIRST` verdict holds the transition until the author fixes blockers and a reviewer clears them. A `NO-GO` verdict loops back to the earliest invalidated phase; changes to requirements or design require user re-approval, while implementation or verification fixes proceed directly.

## State that survives context compaction

Single-milestone work can execute one inner V-loop without outer-loop files. When starting a multi-milestone epic, the agent creates `docs/plan-for-<epic>.md` plus a flat `docs/vibe-model/` directory automatically. The epic plan holds the coarse milestone checklist (`M0..MN`) and expands only the active milestone into Phase 0 through Phase 4 checklists when that milestone starts.

Working memory lives in three `<epic>-` prefixed files under `docs/vibe-model/` (no external memory tool required):

| File | Update model | Purpose |
|---|---|---|
| `docs/vibe-model/<epic>-handoff.md` | ~30 lines, rewritten in place (never appended) | State pointer starting with `Active: M<N> Phase <P> \| Item: <item>`. Rewritten whenever a checklist item changes, a gate issues a verdict, a blocker moves, or before compaction. |
| `docs/vibe-model/<epic>-learnings.md` | Append-only during work; consolidated at wrap-up | Guardrails ledger for do-not-redo items plus constraints and symptom-to-cause mappings. Needed across future milestones; read at every resume. |
| `docs/vibe-model/<epic>-m<N>-notes.md` | Written during the slice; frozen at milestone close | Per-milestone evidence (gate tables, discovery reports, verified premises, review findings). Used only when auditing or re-opening that slice. |

Keep in-epic follow-ups in the plan checklist. Move items that outlive the epic to the repo's tech-debt tracker (default `docs/tech-debt-db.md`; ask or create if absent) and link the entry ID from the plan or notes line. Preserve any existing tracker format and ID scheme (by default, IDs increment by 10 so parallel-branch merge conflicts bump incoming IDs by `+1` or `+2`; see `REFERENCE.md`). When you clear an item, leave a one-line resolved stub in the active tracker (preserving the ID) and move the full entry to `docs/tech-debt-archive.md` (default).

To resume an existing epic after context compaction or in a fresh session with zero chat history:

```bash
grep -H 'Active:' docs/vibe-model/*-handoff.md
```

Read in order: handoff pointer, epic plan, learnings ledger. Open `m<N>-notes` only to look up evidence. Inspect `git status` (preserve unrelated changes) and governing instructions. Run the milestone's Phase 0 gate before editing code. Report the current phase and next un-run gate in your reply, then resume the first unchecked item.

Before opening or merging the final PR, verify every plan checkbox against code. Update stale status lines and requirement markers in the catalog (default `docs/requirements.md`: `Impl ❌` not started, `Impl ⚠️` partial, `Impl ✅` verified). Route durable learnings to the tech-debt tracker or to agent-instruction invariants and guideline docs. Then run `git mv` to archive working files under `docs/vibe-model/archive/` (by default) and the completed plan under `docs/archive/plans/` (by default).

## Quick start

Clone the repo and copy `skills/vibe-model` (never the repo root) into the directory for your agent. Remove any previous `vibe-model` folder first when updating so `cp -r` does not nest a second directory inside it.

```bash
git clone --depth 1 https://github.com/cfogelklou/vibe-model.git /tmp/vibe-model

# Run the one line matching your agent:
mkdir -p ~/.agents/skills && rm -rf ~/.agents/skills/vibe-model && cp -r /tmp/vibe-model/skills/vibe-model ~/.agents/skills/vibe-model
mkdir -p ~/.claude/skills && rm -rf ~/.claude/skills/vibe-model && cp -r /tmp/vibe-model/skills/vibe-model ~/.claude/skills/vibe-model  # Claude Code
mkdir -p ~/.gemini/skills && rm -rf ~/.gemini/skills/vibe-model && cp -r /tmp/vibe-model/skills/vibe-model ~/.gemini/skills/vibe-model  # Gemini CLI / agy (Antigravity CLI)
mkdir -p ~/.codex/skills  && rm -rf ~/.codex/skills/vibe-model  && cp -r /tmp/vibe-model/skills/vibe-model ~/.codex/skills/vibe-model   # Codex CLI

rm -rf /tmp/vibe-model
```

Invoke it on a feature or multi-milestone epic:

```text
/vibe-model Add CSV export for monthly reports, preserving existing filter behavior.
```

Agents without slash-skill syntax respond to natural phrasing:

```text
Use vibe-model to plan and implement account deletion across the API and settings UI.
```

Phase 0 discovers existing build and test commands automatically. If baseline checks are missing, grilling proposes lightweight replacements.

## Repo layout

Progressive disclosure keeps baseline context small when the agent host supports on-demand skill reads:

| Path | Purpose |
|---|---|
| [skills/vibe-model/SKILL.md](skills/vibe-model/SKILL.md) | 93-line workflow overview matched by trigger description |
| [skills/vibe-model/REFERENCE.md](skills/vibe-model/REFERENCE.md) | 608-line deep reference read on demand (outer-loop templates, ADR rules, Exploration floor, grilling protocol, review gates, test tiers) |
| `scripts/check.sh` | Static validation: required files, valid frontmatter, `REFERENCE.md` cross-check, relative `.md` links, and local canonical-copy drift check when present |
| `.github/workflows/ci.yml` | Runs `scripts/check.sh` on pushes/PRs, plus a single-milestone `hello.py` smoke test (grilling skipped) when a CI secret is configured (also supports manual dispatch). Withholds `skills-inventory.md` to verify Phase 0 authors `./.agents/skills-inventory.md`. |
| `AGENTS.md` | Repository conventions and contribution rules |
| `LICENSE` | MIT license |

External contributors can open PRs directly against `skills/vibe-model/`. The maintainer mirrors changes from a separate canonical copy (validated locally by `scripts/check.sh`, skipped when absent in CI and external clones).

## Legacy CLI

This skill supersedes an earlier TypeScript CLI implementation (~6k LOC, Bun-built standalone binary). The legacy code stays on the [`cli-legacy`](../../tree/cli-legacy) branch; `git checkout cli-legacy` restores it.

## License

[MIT](LICENSE)
