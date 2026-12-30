# Operit2 Skill Distiller · v1.0.8

> Make Operit2 smarter the more you use it: Hermes-style automatic post-task review that distills reusable skills.

> **Version note**: the current version is **v1.0.8**. v1.0.8 fixes five review findings: (1) credential field names are matched **case-insensitively** (`Password`/`PASSWORD` are masked too); (2) the **full title and reply are redacted before any length cut**, so a password straddling a truncation cap can no longer surface as partial plaintext in status, logs or notifications; (3) placeholders now allow only an explicit complete whitelist (`<your password>`, `***`, `your_password` ...) - prefix-plus-anything rules are gone; (4) single-quoted and double-quoted values are parsed **by their own end boundary and escapes**, so a single-quoted value containing a double quote is masked whole; (5) debug logs no longer print the review title or the silent-reply excerpt, only counts (`titleChars`, `replyChars`). v1.0.7: count-only logs, redacted IPC request fields, job.error redacted at write time. v1.0.6: quote-boundary credential parsing, complete placeholders only. v1.0.5: country-code phones, quoted keys, Chinese keyword assignments, platforms/requiresTools scan, count-only keyword log. v1.0.4: format-validation field-only logs, status/notification title redaction. v1.0.3: field-only rejection logs + log redaction. v1.0.2: metadata scan, local-only writes, disabled hint. v1.0.0/v1.0.1 not listed.


**This is the English-only repository** (documentation only). Every downloadable file — the plugin `.toolpkg`, the companion `SKILL.md`, the install guides and the Curator workflow — is attached to the release of the main repository:

**Release: https://github.com/OMOX563/operit-skill-distiller/releases/tag/v1.0.8**

| Item | Value |
| --- | --- |
| This repo (English docs) | https://github.com/OMOX563/operit-skill-distiller-en |
| Main repo (source + releases) | https://github.com/OMOX563/operit-skill-distiller |
| Latest release | https://github.com/OMOX563/operit-skill-distiller/releases/tag/v1.0.8 |
| Plugin artifact | [`skill_distiller-v1.0.8.toolpkg`](https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/skill_distiller-v1.0.8.toolpkg) |
| Companion Skill | [`SKILL.md`](https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/SKILL.md) (`skill_creator`) |
| Curator workflow | [`skill-library-weekly-curator.json`](https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/skill-library-weekly-curator.json) |
| Install guide | [`INSTALL.md`](INSTALL.md) (this repo) |
| Operit2 market | Search **Skill Distiller** in the Operit2 plugin store (entry ID: `package-com-operit2-skill-distiller-artifact-1-0-0`) |

### Release assets (main repo, tag `v1.0.8`)

| Asset | Direct download |
| --- | --- |
| Plugin `.toolpkg` | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/skill_distiller-v1.0.8.toolpkg |
| Companion Skill `SKILL.md` | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/SKILL.md |
| Curator workflow JSON | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/skill-library-weekly-curator.json |
| Install guide (English) | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/INSTALL.en.md |
| Install guide (Chinese) | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/INSTALL.md |

## ⚠️ The plugin and its companion Skill are tightly coupled — install all of them

This is **not** a "drop in one toolpkg and you're done" plugin. The plugin and the companion Skill are one package:

| Component | File / source | Required | If missing |
| --- | --- | --- | --- |
| Plugin `com.operit2.skill_distiller` (subpackage `skill_distiller`) | [`skill_distiller-v1.0.8.toolpkg`](https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/skill_distiller-v1.0.8.toolpkg) | **Required** | Nothing works |
| Companion Skill `skill_creator` | [`SKILL.md`](https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/SKILL.md) | **Required (tightly coupled)** | The subagent falls back to the plugin's short built-in rules: the review flow is incomplete and the quality of distilled/maintained skills drops noticeably |
| Official subagent plugin `com.operit.subagents ≥ 0.1.7` | Plugin store / package manager | **Required** | No review subagent can be spawned; jobs end as `failed` |
| Curator workflow | [`skill-library-weekly-curator.json`](https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.8/skill-library-weekly-curator.json) | Recommended | You can still trigger curation manually or let the AI tidy the library; it just won't run weekly |

**Installing the plugin without `skill_creator` counts as an incomplete installation.** The plugin defaults to `SKILL_DISTILLER_SKILL_NAME=skill_creator` so the subagent loads it first, and the injected system prompt repeats the maintenance rules.

## What is this (vibecoding notice)

This project is a **vibecoding product**: requirements, mechanism design, API alignment, on-device verification and documentation were produced by the user and an AI working as a pair on a phone (code, tests and docs written by the AI, trade-offs decided by the user). There is no conventional engineering process and no commercial-grade SLA.

The mechanism imitates **Hermes Agent's skill distillation**: task ends → spawn a background subagent to review → AI makes an explicit value judgment → **look up before writing, maintain before creating** (complete / fix / trim / merge an existing skill first, only then create a new one) → notify when a skill was written. It is re-implemented on Operit2 as a ToolPkg plugin (runtime hooks + official subagent plugin + plugin-owned skill library + space-file sync + a Curator workflow).

## Quick start

1. Make sure the official subagent plugin `com.operit.subagents ≥ 0.1.7` is installed and enabled.
2. Install the meta skill `skill_creator`: put `SKILL.md` at `<skills_dir>/skill_creator/SKILL.md` and set `visible true` (**do not skip**).
3. Import `skill_distiller-v1.0.8.toolpkg` (release asset) and enable `com.operit2.skill_distiller`.
4. Verify: `skill_distill_status` returns `config`; the toolbox shows **经验沉淀技能库 (Distilled Skill Library)**.
5. Optional but recommended: import the Curator workflow, review its nodes, enable it (runs every Sunday 04:00).

> Prefer to let the AI do it? Hand the whole of [`INSTALL.md`](INSTALL.md) to Operit2's AI and say "install this following the guide". Every step is written as `operit_editor` / `workflow` commands the model can run directly.

## What's in v1.0.8

- Plugin: `com.operit2.skill_distiller` v1.0.8 (`installation_scope: space`, API `2.0.1`, subpackage `skill_distiller` exposes 12 model tools and 9 environment variables)
- Companion Skill: `skill_creator` (subagent review flow + the "proactive distillation" judgment and maintenance rules for the main AI)
- Workflow: `技能库每周整理（Curator）` — manual trigger + weekly Sunday 04:00 (cron `0 4 * * 0`); skips automatically when the library is small and healthy, otherwise dispatches an AI session with strict curation constraints
- Docs: English docs in this repo (`README.md`, `INSTALL.md`); Chinese docs in the [main repo](https://github.com/OMOX563/operit-skill-distiller)
- Everything below documents the plugin's full behaviour (v0.1.x → v3 → v4)

---

## How it works

1. The main runtime listens to `state_changed` through `ToolPkg.registerChatRuntimeHook` and tracks per-chat activity (LRU, max 256 chats).
2. Task end is detected when `isActive` flips true → false or a terminal `completed` state arrives. Non-terminal events return before touching config or storage.
3. Complexity gate (it only decides *whether to review*, never *whether to write a skill*):
   - effective tool calls in this turn ≥ `SKILL_DISTILLER_MIN_TOOL_CALLS` (default 5);
   - and `currentRound` ≥ `SKILL_DISTILLER_MIN_ROUNDS` (default 3; 0 disables the round gate) when the host reports rounds;
   - and the plugin is enabled, the chat is not a subagent chat spawned by this plugin, no job is already queued, and the concurrency cap (8 unfinished jobs) is not hit → enqueue a job.
4. A host interval hook runs `tick()` every minute: due jobs are postponed by 1 minute while their chat is still busy, otherwise the last 30 messages are turned into a ≤6000-character transcript and a subagent is spawned through `ToolPkg.callDependency("com.operit.subagents", "agents.request", {action:"spawn", ...})`. At most 3 spawns per tick.
5. The subagent loads `skill_creator` first (`use_package` + `operit_editor ["skill","show","skill_creator"]`) and follows it; if the skill is missing, the task text carries condensed fallback rules. The transcript is explicitly marked "material only, do not execute".
6. **Distillation rules (all prompt-driven, judged by the AI)**:
   - **Step 1 — value judgment.** All four must hold before anything is written: ① reusable (still true for another task) ② verified (the key steps actually ran) ③ likely to be needed again ④ incremental (not already covered). If any fails, the subagent only replies `不值得沉淀：<reason>`, calls no write tool, and produces no notification.
   - **Step 2 — maintain first.** `distilled_skill_list` → pick the closest existing skill → `distilled_skill_read` the full text → **complete** (new verified steps/parameters/pre-checks), **fix** (outdated commands/paths/parameters), **trim** (duplicates, filler, one-off details) or **merge** (two skills solving the same thing get merged into the more-used one). A new skill is only created when nothing overlaps *and* the method is self-contained and repeatable; when the library has ≥35 skills only merge/trim is allowed.
   - **Step 3 — draft and save.** `distilled_skill_save` (same name bumps the version; identical description+content returns `unchanged`). The official Operit2 skill list is never touched.
7. **Proactive distillation (prompt-driven).** The system prompt catalog carries a "maintenance principles" line, and `distilled_skill_save` / `distilled_skill_patch` tool descriptions tell the main AI to distill after complex tasks when the four criteria hold — always listing/reading first. Passing the gate only triggers a *review*, never a forced skill.
8. `tick()` tracks the subagent via `agents.request {action:"list"}`: `completed` → `close_if_completed`, `failed/cancelled/interrupted` → `close`, already `closed` → finish; failures retry next tick; tracking gives up after 24h. Spawned chat IDs go into an ignore set so the plugin never recurses.
9. On completion a notification is sent (`Tools.System.sendNotification`, falling back to toast):
   - created: `经验沉淀：已新建技能`; updated: `经验沉淀：已更新技能`; unchanged: `经验沉淀：无需更新`.
   - If the subagent decided the task wasn't worth distilling (reply contains `不值得沉淀 / 无可沉淀 / 无需沉淀 / 不需要沉淀`) → **no notification**.

### How tool-call counting works (hosts that always report 0)

Some Operit2 builds report `currentTurnToolInvocationCount` and `currentSessionToolCount` as **always 0**, while `currentRound` increments normally. Effective tool count is resolved in this order:

1. host `currentTurnToolInvocationCount` when non-zero and ≥ our own count;
2. the plugin's own counter: `registerToolLifecycleHook` listens to `tool_execution_started` and accumulates per `eventPayload.runtimeContext.chatId` (started only, LRU 256 chats, reset on task end and on the next turn);
3. `currentRound` as a lower-bound proxy when both above are 0 and round > 0.

`skill_distill_status` reports the effective `toolCount`, and logs print `tools=…/source(host|counted|round|none), host=…, counted=…, round=…`. No need to set `SKILL_DISTILLER_MIN_TOOL_CALLS=0` to work around this.

## Hermes-style maintenance pipeline

- **Value judgment first**: complex ≠ worth distilling. Anything less than "reusable + verified + likely to recur + incremental" leaves no trace.
- **Look up before writing**: `distilled_skill_list` first; partial overlap means edit the existing skill, don't create a new one.
- **Read before updating**: `distilled_skill_read(name)`, then make an incremental edit (fill gaps, fix stale content, trim filler, merge duplicates).
- **Versioning & idempotency**: same-name saves bump the version; identical content returns `unchanged`.
- **Validation**: name `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`; description non-empty ≤300 chars; content non-empty ≤6000 chars (legacy 8000-char entries stay readable until rewritten); max 40 skills.
- **Skimmable reminders**: created / updated / unchanged push action + skill id + version; "not worth distilling" stays silent.
- **Skills are reusable by the AI**: `registerSystemPromptComposeHook` appends a compact catalog of **enabled** skills (≤12 entries, ≤1600 chars) to the system prompt; when the scenario matches, the model calls `distilled_skill_read` and follows the full text. Toggle a skill off in the library UI to drop it from the prompt immediately — note that disabling only stops the automatic injection: the model can still find and read that skill on its own with `distilled_skill_search` / `distilled_skill_read`; archive or delete it to retire it completely.

## Capabilities (v3 + v4)

- **Review input is richer**: `tool_execution_started/result` events are collected per chat into a tool-call evidence pack (last 30 calls, truncated args/results, ✓/✗ marks) stored in `job.evidence` (≤4000 chars) and embedded in the subagent task; `distilled_chat_page({page, limit})` pages further back through the parent chat.
- **Completion check**: `state=="error"` ends are never queued; before spawning, the transcript must contain a non-empty assistant reply after the last user message, otherwise the job is marked `skipped` (`no final assistant reply`).
- **Three entry points**: automatic `state_changed` trigger, manual `skill_distill_now`, and the main AI calling `distilled_skill_patch/save` itself.
- **Patch first**: `distilled_skill_patch({name, old, new, description?, category?, tags?})` replaces one unique occurrence (`new=""` deletes). `distilled_skill_save` is for creation or full rewrites only. Every update snapshots the previous version into `history` (2 versions per skill, ≤200KB global).
- **Rollback**: `distilled_skill_restore({name, version})` restores a snapshot as a new version; the UI detail page has a "restore this version" button.
- **L2 attachments**: `distilled_skill_file_write/delete` manage `references/`, `templates/`, `scripts/`, `assets/` (≤3000 chars per file, ≤8 files, ≤6000 chars total by default). `distilled_skill_read({name, path})` loads one.
- **Metadata & search**: `category`, `tags`; `distilled_skill_search({query?, tags?, category?, include_archived?, include_unavailable?, limit?})` scores id/tags/description/body/attachments and returns snippets.
- **Safety & quality lint** (pure functions): **blockers** — private key headers, `sk-/ghp_/AKIA/xox-/Bearer` tokens, plaintext password/token/secret/api_key assignments (placeholders allowed; since v1.0.8 also Chinese keywords 密码/口令/密钥/令牌), mainland China phone numbers, ID numbers, prompt-injection phrases; **the same rules also scan the catalog-visible metadata — skill name (id), `tags`, `category` and attachment paths (`path`)** (since v1.0.3, the field name is included in the blocker; since v1.0.8 also platforms and requiresTools); **log redaction** (since v1.0.3): every log field (including the in-memory lines from `skill_distill_status`) is passed through the same rules and credentials/phone/ID numbers become `[redacted]`, and a safety rejection only logs the offending field names plus the reason — never the skill name or path value; **v1.0.4**: log redaction also covers plaintext credential assignments (`password=…`, `token: …`, `密码是…` — keyword kept, value replaced by `[redacted]`); *format-validation* rejections (invalid skill name, body too long, unparsable platforms/requires_tools) log only `field` + `reason`, never the raw name; `skill_distill_status` redacts each job's `title`, `error`, `result` (reply summary) and `skill` summary before returning, and the completion notification title/body are redacted as well; **v1.0.5**: redaction also covers country-code phone numbers (`+86`/`86`), quoted JSON credentials (`"password":"…"`) and Chinese keywords (密码/口令/密钥/令牌 + 是/为/colon/equals); **warnings** — missing "when to use / steps / verification" sections, PR/issue/date/email/TODO traces, similarity ≥55% with an existing skill.
- **Usage stats & archive**: `distilled_skill_read` by the main AI increments `usage.reads`; `distilled_skill_archive({name, archived})` archives/restores (archived skills leave the catalog and default search).
- **Observability**: `skill_distill_status({include_logs?, log_limit?})` returns `skipStats` plus the last ≤200 in-memory log lines.
- **Candidate skills from user input**: `registerPromptInputHook` extracts ≤12 keywords from the user message and matches them against id/description/tags/attachment paths; the top 3 are listed as "candidate skills" right above the catalog.
- **Conditional activation**: optional `platforms` and `requires_tools` fields filter the catalog and default search by current platform and the `availableTools` reported in the prompt-compose payload (unknown context = no filtering; `include_unavailable=true` bypasses).
- **Batch read**: `distilled_skill_read({names:"a,b,c"})` (≤5) returns a light bundle plus a `missing` list and counts reads per skill.
- **Outcome feedback**: when the main model reads skills in a chat, the next task end records success/failure into `usage.outcomes`; `suspicious` flags skills whose failure ≥ success (≥1). Subagent review reads never count.
- **Tunable budgets**: `SKILL_DISTILLER_MAX_CONTENT_CHARS` (1000–12000, default 6000), `SKILL_DISTILLER_MAX_FILES_TOTAL_CHARS` (500–12000, default 6000), `SKILL_DISTILLER_MAX_HISTORY` (0–5, default 2). A global 200KB history cap always applies.
- **Space sync (cross-device)**: skill content (without `usage`) lives in `<ToolPkg.getSpaceDataDir()>/skill-library.json` and rides Operit2's space file sync; queue state and per-device `usage` stay in `<ToolPkg.getLocalDataDir()>/skill-distiller.preferences.json`. Merge: per skill, larger `updatedAt` wins (then `version`, then canonical JSON); deletes propagate via 30-day tombstones (≤100); unions over 40 keep the newest; writes force a merge first; reads refresh every 15s; usage-only changes never rewrite the space file; if the shared file cannot be read (or is unparseable) the plugin keeps changes local-only and waits for a successful read+merge before pushing; missing space dir or `Tools.Files` degrades to local-only.
- **Not included**: write approval queues, automatic merging/garbage collection (that's the Curator workflow's job), import/export.

## Logs

All logs are single-line structured records in the host package log (`operit_editor args: ["log","package"]`, filter `[skill_distiller]`):

```
[skill_distiller] 2026-12-28 17:05:12 INFO  trigger  queued | chat=chat-1 job=chat-1:… delayMin=3 due=… counted=6 host=0 minRounds=3 minTools=5 reason=completed round=9 source=counted tools=6
```

Categories: `boot config store trigger tick spawn subagent notify library prompt ipc sync`. Set `SKILL_DISTILLER_DEBUG=true` for raw `state_changed` fields, tool counting, polling, IPC and prompt injection.

## Environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `SKILL_DISTILLER_ENABLED` | `true` | Auto-distill after tasks finish |
| `SKILL_DISTILLER_DELAY_MINUTES` | `3` | Wait this many minutes after a task ends (0–120) |
| `SKILL_DISTILLER_MIN_TOOL_CALLS` | `5` | Effective tool calls required this turn (0–100) |
| `SKILL_DISTILLER_MIN_ROUNDS` | `3` | Model rounds required (0 disables; 0–50). Setting only MIN_TOOL_CALLS to 0 still requires this to be 0 for 1–2 round chats |
| `SKILL_DISTILLER_SKILL_NAME` | `skill_creator` | Meta skill the subagent loads first |
| `SKILL_DISTILLER_DEBUG` | `false` | Verbose DEBUG logs for troubleshooting |
| `SKILL_DISTILLER_MAX_CONTENT_CHARS` | `6000` | Max body chars per skill (1000–12000) |
| `SKILL_DISTILLER_MAX_FILES_TOTAL_CHARS` | `6000` | Max total attachment chars per skill (500–12000) |
| `SKILL_DISTILLER_MAX_HISTORY` | `2` | Snapshots kept per skill for rollback (0–5; 200KB global cap) |

## Model tools (subpackage `skill_distiller`)

| Tool | Parameters | Behaviour |
| --- | --- | --- |
| `skill_distill_now` | `delay_minutes?` | Queue an immediate distillation for the current chat |
| `skill_distill_status` | `include_logs?`, `log_limit?` | Config, active jobs, recent results, `skipStats`, optional logs |
| `distilled_skill_list` | — | List the library (category/tags/platforms/requiresTools/archived/reads/outcomes/suspicious/fileCount/historyCount) |
| `distilled_skill_read` | `name?`, `path?`, `names?` | Read a skill, an attachment, or up to 5 skills at once |
| `distilled_skill_search` | `query?`, `tags?`, `category?`, `include_archived?`, `include_unavailable?`, `limit?` | Scored search with snippets |
| `distilled_skill_save` | `name`, `description`, `content`, `category?`, `tags?`, `platforms?`, `requires_tools?` | Create or fully rewrite a skill |
| `distilled_skill_patch` | `name`, `old`, `new`, `description?`, `category?`, `tags?`, `platforms?`, `requires_tools?` | Unique single-occurrence replacement (default way to update) |
| `distilled_skill_file_write` | `name`, `path`, `content` | Write/overwrite an attachment |
| `distilled_skill_file_delete` | `name`, `path` | Delete an attachment |
| `distilled_skill_restore` | `name`, `version` | Restore a historical version as a new version |
| `distilled_skill_archive` | `name`, `archived` | Archive / restore |
| `distilled_chat_page` | `page?`, `limit?` | Page through older messages of the parent chat |

## UI: toolbox → 经验沉淀技能库 (Distilled Skill Library)

List (id, version, enabled, description, updated time), enable/disable per skill, detail page with body, source chat, category/tags, read count and last used, attachments, history with "restore this version", archive toggle, two-step delete, "outcomes" card marking suspicious skills, and platform/tool requirement badges.

## Data & multi-device sync

- Device-local preferences: `<ToolPkg.getLocalDataDir()>/skill-distiller.preferences.json` — queue, ignore set, device id, and per-device usage.
- Shared space file: `<ToolPkg.getSpaceDataDir()>/skill-library.json` — skill content only, synced between nodes in the same space.
- Merge semantics: last-writer-wins per skill (`updatedAt` → `version` → canonical JSON), 30-day tombstones for deletions, union capped at 40 skills, `push-blocked` guard against accidental deletions, `sync overflow` warning instead of silent drops.
- Only the device that actually ran the chat triggers distillation; queue/logs/usage are local.

## Upgrade notes (from older versions that wrote to the official skill list)

Skills distilled by older versions live in Operit2's official skill list and are **not** migrated or deleted automatically. Delete them in the skill page or run `operit_editor args: ["skill","delete","<id>"]`. New distillations go to the plugin library only.

## Build & test

```bash
npm install
npm run build        # tsc → dist/*.js
npm test             # 54 tests: pure logic, logging, lint/safety, search/activation/feedback/budgets/space merge, service behaviour with a mocked host
node scripts/check.mjs   # VM sandbox registration check (UI route, toolbox entry, hooks, METADATA, env, defaults, guards)
python3 scripts/pack.py  # → dist/skill_distiller.toolpkg
```

## Known limitations (highlights)

- Safety scanning and quality warnings are regex/word-list heuristics, not semantic models.
- Similarity (Jaccard token sets) at 55% is only a hint to merge; weak text can slip through.
- The prompt-input hook and `availableTools` filtering have not been verified on every host build; when context is missing, no filtering happens (fail open).
- Space sync edge cases: concurrent edits on two devices keep the newest `updatedAt`; libraries whose union exceeds 40 keep the newest 40; tombstones expire after 30 days.
- If the plugin's runtime is killed, un-flushed read records are lost; overdue jobs (>60 min) are marked `expired`.
- `currentRound` is a proxy, not an exact tool count: multi-round text-only chats may pass the gate (the subagent then judges "nothing to distill").
- Subagents inherit the parent chat's model and enabled packages; if `operit_editor` is disabled the subagent will report a failure in its reply.

## License / credits

Mechanism inspired by Hermes Agent's skill distillation. Built for the Operit2 ToolPkg platform (API 2.0.1) and the official `com.operit.subagents` plugin.
