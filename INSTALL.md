# Install Guide · Operit2 Skill Distiller v1.0.10

This document is both human documentation and an **install script for the model**: every step is written as `operit_editor` / `workflow` commands that Operit2's AI can execute directly.

**Recommended use**: hand the whole document (or the URL below) to Operit2's AI and say "install this following the guide". Ask it to go step by step and report the result of each step.

- Install guide (English, this repo): https://raw.githubusercontent.com/OMOX563/operit-skill-distiller-en/main/INSTALL.md (release asset: https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.10/INSTALL.en.md)
- Main repo (source + releases): https://github.com/OMOX563/operit-skill-distiller
- Latest release: https://github.com/OMOX563/operit-skill-distiller/releases/tag/v1.0.10

## 0. What you need (all of it)

| Component | Where to get it | Required |
| --- | --- | --- |
| Plugin `skill_distiller-v1.0.10.toolpkg` | Release: https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.10/skill_distiller-v1.0.10.toolpkg (or the Operit2 market, see 0.3) | **Required** |
| Companion Skill `SKILL.md` (`skill_creator`) | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.10/SKILL.md | **Required (tightly coupled with the plugin)** |
| Official subagent plugin `com.operit.subagents ≥ 0.1.7` | Plugin store / package manager | **Required** |
| Curator workflow `workflows/skill-library-weekly-curator.json` | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.10/skill-library-weekly-curator.json | Recommended (weekly curation) |

- Project home: https://github.com/OMOX563/operit-skill-distiller
- All releases: https://github.com/OMOX563/operit-skill-distiller/releases

### 0.1 Download the files

Humans: open the release page in a browser and download `skill_distiller-v1.0.10.toolpkg` and `SKILL.md` to the phone (e.g. `/sdcard/Download/`).

Models: use the terminal:

```bash
curl -L -o /sdcard/Download/skill_distiller-v1.0.10.toolpkg \
  https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.10/skill_distiller-v1.0.10.toolpkg
curl -L -o /sdcard/Download/SKILL.md \
  https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.10/SKILL.md
curl -L -o /sdcard/Download/skill-library-weekly-curator.json \
  https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.0.10/skill-library-weekly-curator.json
```

> If GitHub is hard to reach from the phone, download on any machine that can reach GitHub and copy the files over. Installing from the market (0.3) only gives you the plugin — **the Skill still has to be installed in step 1**.

### 0.2 Tight-coupling warning (important)

The plugin and the companion Skill are **tightly coupled**. Without `skill_creator` the subagent falls back to the plugin's condensed built-in rules, which counts as an **incomplete installation**. Always do step 1.

### 0.3 Installing from the Operit2 plugin store (plugin only)

- Search: **Skill Distiller** (Chinese name **经验沉淀器**)
- Entry ID: `package-com-operit2-skill-distiller-artifact-1-0-0`
- Author: OMOX563
- Tagline: Make Operit2 smarter the more you use it: Hermes-style automatic post-task review that distills reusable skills.

Flow: plugin store → search and install "Skill Distiller" → enable `com.operit2.skill_distiller` → **go back to step 1 and install `skill_creator`** → verify in step 4.
(The store ships only the plugin `.toolpkg`; the companion Skill is installed from this repository's `SKILL.md` in step 1.)

## 1. Install the meta skill `skill_creator`

Have Operit2's AI use `operit_editor`:

1. `args: ["skill","dir"]` → returns `<skills_dir>`
2. Terminal: `mkdir -p "<skills_dir>/skill_creator" && cp "/sdcard/Download/SKILL.md" "<skills_dir>/skill_creator/SKILL.md"`
3. `args: ["skill","visible","skill_creator","true"]`
4. `args: ["skill","list"]` → `skill_creator` is listed with `visible: true`; `args: ["skill","errors"]` reports nothing

> `args: ["skill","create","skill_creator","<description>","@<body file without frontmatter>"]` also works but does not set visibility — still run `visible ... true` afterwards. Without `skill_creator` the plugin still runs using its built-in fallback rules, but with lower quality.

## 2. Install the plugin `com.operit2.skill_distiller`

> **Installation scope**: the manifest declares `installation_scope: "space"`, so the plugin body is distributed with the space (after import you can "move to space", or pick space during import). A `device`-scoped package from older versions cannot be moved to space (`only supports device installation scope`) — overwrite it with the new package. Scope only affects where the package body lives: queue state and usage stats stay in `plugin_data/device`, while the skill library is synced through the space file `plugin_data/space/.../skill-library.json`.

Have the AI run:

```
args: ["package","import","/sdcard/Download/skill_distiller-v1.0.10.toolpkg"]
args: ["package","enable","com.operit2.skill_distiller"]
args: ["package","list"]                                  # confirm enabled: true
args: ["package","show","com.operit2.skill_distiller"]    # see subpackage skill_distiller and tool names
```

Tool names are `skill_distiller:skill_distill_now`, `skill_distiller:skill_distill_status`, `skill_distiller:distilled_skill_list`, `skill_distiller:distilled_skill_read`, `skill_distiller:distilled_skill_save`, and so on.

After enabling, the toolbox gains **经验沉淀技能库 (Distilled Skill Library)** — a Compose DSL page similar to the worldbook manager.

> If another node in the same space (e.g. a Linux headless node) does not pick up the package body, `package import` the same `.toolpkg` once more on the phone to re-trigger space file sync.

## 3. Configuration (Operit2 unified environment variables)

Package manager → Skill Distiller → environment variables (the subpackage declares 9 keys; fill values to override defaults):

| Variable | Default | Meaning |
| --- | --- | --- |
| `SKILL_DISTILLER_ENABLED` | `true` | Auto-distill after tasks |
| `SKILL_DISTILLER_DELAY_MINUTES` | `3` | Minutes to wait after a task ends (0–120) |
| `SKILL_DISTILLER_MIN_TOOL_CALLS` | `5` | Effective tool calls required to count as a complex task (0–100). Effective count = max(host turn count, plugin's own `tool_execution_started` count), falling back to `currentRound` when both are 0 |
| `SKILL_DISTILLER_MIN_ROUNDS` | `3` | Model rounds required (0–50); `0` disables the round gate |
| `SKILL_DISTILLER_SKILL_NAME` | `skill_creator` | Meta skill the subagent loads first |
| `SKILL_DISTILLER_DEBUG` | `false` | Verbose DEBUG logs (raw events, tool counts, polling, IPC, prompt injection, input keywords) |
| `SKILL_DISTILLER_MAX_CONTENT_CHARS` | `6000` | Max body chars per skill (1000–12000) |
| `SKILL_DISTILLER_MAX_FILES_TOTAL_CHARS` | `6000` | Max total attachment chars per skill (500–12000) |
| `SKILL_DISTILLER_MAX_HISTORY` | `2` | Snapshots kept per skill for rollback (0–5; 200KB global cap) |

Values are re-read on every tick (~1 minute), so saving takes effect immediately.

**Where skills live**: distilled skills go into the plugin's own library (`library` in the same preferences file; browse in toolbox → Distilled Skill Library) and **never** into Operit2's official skill list.

**Multi-device**: skill content (without usage stats) is written to `<space plugin data dir>/skill-library.json` and carried by Operit2's space file sync to other devices; queue state and usage stats stay in `<device local plugin data dir>/skill-distiller.preferences.json`. New devices pull on first open / on foreground / at most every 15s; writes merge with the space file first (newest `updatedAt` wins); deletions propagate through 30-day tombstones. Without a space directory or `Tools.Files` the plugin degrades to local-only.

## 4. Verify

0. Scope check: "plugin details → installation scope" should show **space**; `client.log` no longer mentions `only supports device installation scope`; other nodes see the package and the shared `skill-library.json`.
1. Ask the AI to call `skill_distill_status` (or `operit_editor args: ["package","exec","skill_distiller:skill_distill_status","{}"]`) → returns `config` (enabled/delayMinutes/minToolCalls/skillName), `active`, `recent`.
2. Run a task that needs ≥5 tool calls, then wait N minutes:
   - the subagent panel shows `经验沉淀 · <title>`;
   - `skill_distill_status` shows a job with `status: "spawned"`;
   - when the subagent finishes, `recent` shows `status: "done"` with the skill result (created/updated/unchanged + id + version);
   - a notification appears (`经验沉淀：已新建技能 / 已更新技能 / 无需更新`);
   - the new skill appears in the toolbox library (`distilled_skill_list` too).
   - **When it shouldn't distill**: the subagent replies `不值得沉淀：<reason>` with no notification and no library change — that is the value judgment working, not a failure.
3. Manual trigger: tell the AI "summarize what we just did into a skill" — it calls `skill_distill_now` and no delay is needed (works even with `SKILL_DISTILLER_ENABLED=false`).
4. Proactive distillation: after a complex task the main AI may call `distilled_skill_patch/save` itself when the four criteria hold.
5. Legacy cleanup: skills written to the official skill list by older versions are not migrated; delete them in the skill page or via `operit_editor args: ["skill","delete","<id>"]`. Keep `skill_creator` itself.

## 5. Browse & manage: toolbox → 经验沉淀技能库

- List: id, version, enabled, description, updated time; refresh button.
- Toggle: enable/disable prompt injection per skill. Disabling only stops the automatic injection into the system prompt (the skill leaves the prompt catalog), but **the model can still search and read it on purpose with `distilled_skill_search` / `distilled_skill_read`**; archive or delete to retire it completely.
- Detail: trigger description, full body, source chat, updated time, category/tags, read count, attachments, history versions ("restore this version"), archive toggle, two-step delete, outcome feedback card with a "suspicious" badge, platform/tool requirement badges.
- Candidate skills: each user turn adds a line "候选技能（与本次提问相关）" above the catalog; ask the AI to read several at once with `distilled_skill_read({names:"a,b"})` (≤5).
- Content rules: body ≤6000 chars default; attachments ≤3000 chars per file, ≤8 files, ≤6000 chars total default; history 2 snapshots default; safety blockers and quality warnings are returned in the tool result. The safety scan also covers the skill name, tags, category and attachment paths (the same rules as the body); logs redact those values to `[redacted]` and a rejection logs only fields + reason; format-validation rejections (e.g. an invalid skill name) log only `field` + `reason`, and the job title / error / reply summary returned by `skill_distill_status` are redacted (v1.0.4); platforms and requiresTools are scanned too, and debug logs record only the keyword count (v1.0.5).

## 6. Troubleshooting

- `skill_distill_status` `active/recent[].error` reasons: `Subagent concurrency limit reached` (retries at 1/2/3 min, up to 4), dependency not enabled/too old, `queue full` (8 unfinished jobs), `already queued`, `ignored chat` (subagent chat), `rounds N < M`, `missed due time beyond grace window` (app was killed >60 min).
- Threshold too strict/loose: adjust `SKILL_DISTILLER_MIN_TOOL_CALLS` / `SKILL_DISTILLER_MIN_ROUNDS`; disable auto with `SKILL_DISTILLER_ENABLED=false` (manual trigger still works).
- Library cluttered: make sure you run the new package + new `SKILL.md` (older prompts forced saves without value judgment). Delete or disable junk entries in the library page.
- Logs: `operit_editor args: ["log","package"]`, filter `[skill_distiller]`; or `skill_distill_status({include_logs:true, log_limit:50})`. Set `SKILL_DISTILLER_DEBUG=true` for raw events.
- Safety rejection: `saved:false` with an error starting with 内容未通过安全检查 — replace credentials with `<placeholder>` and remove prompt-injection phrases (applies to name/tags/category/attachment paths too).
- Space sync not working: confirm both devices share the space with file sync on; look for `sync pushed/pulled` in the logs; `space-read-failed` / `space-write-failed` mean the host file API/permission failed (changes stay local-only; `push-skipped-local-only` means a failed read blocked the push until a later read+merge succeeds); `space-corrupt` means the shared file is unparseable (push is paused, local data kept — delete the shared file to resync).
- A skill missing from the catalog: check disabled/archived/`platforms`/`requires_tools` (disabled only stops auto-injection — the model can still search/read it); `distilled_skill_search({query, include_unavailable:"true"})` or `distilled_skill_list` bypass the filter.

## 7. Optional but recommended: import the "weekly library curation (Curator)" workflow

File: `workflows/skill-library-weekly-curator.json` (download it to the phone, e.g. `/sdcard/Download/skill-library-weekly-curator.json`).

Have the AI use the `workflow` tools:

```
workflow:import_workflow { "json": "<full content of that JSON file>" }
workflow:list                                   # find the imported workflow ID (enabled=false, that's expected)
# review nodes: manual trigger + cron 0 4 * * 0 (Sunday 04:00); preflight (jsCode) calls skill_distiller:distilled_skill_list,
# counts active/archived/suspicious skills, decides whether curation is needed and builds the instruction prompt;
# ex_should → cond_run → ex_prompt → start_svc → new_chat → send_ai dispatch the AI session when it is.
workflow:save { "json": "<the full workflow JSON with enabled=true and its revision preserved>" }
workflow:run  { "id": "<workflow ID>" }
```

Or do it in the UI: Workflow plugin → Import workflow → pick the JSON → review nodes → enable → run.

Verification: a manual run should return `SUCCESS`; with fewer than 5 active skills and no suspicious/failing ones, `preflight` returns `shouldRun=false` and the AI dispatch nodes show `skipped` — that is a **normal skip** (no extra chat created). Once the library grows or a skill looks suspicious, it dispatches an AI session in the "workflow" chat group with strict constraints (only `skill_distiller` list/read/search/patch/save/archive, patch first, archive instead of delete, at most 3 items) and reports back in 2–5 lines.

The workflow is optional: the plugin works without it, and you can always ask the AI to tidy the library or trigger the workflow manually.

## 8. Update & uninstall

- **Update the plugin**: download the new `.toolpkg` from the release, `package import` it, `package enable com.operit2.skill_distiller`.
- **Update the Skill**: overwrite `<skills_dir>/skill_creator/SKILL.md` with the new file, then `operit_editor args: ["skill","visible","skill_creator","true"]`; check `args: ["skill","errors"]`.
- **Uninstall**: `operit_editor args: ["package","disable","com.operit2.skill_distiller"]` (or delete the package). Library data lives in `<ToolPkg.getLocalDataDir()>/skill-distiller.preferences.json` and `<ToolPkg.getSpaceDataDir()>/skill-library.json`; remove manually if needed. Distilled skills use the plugin's own format, so removing the plugin never touches Operit2's official skill list.

## 9. One-page cheat sheet

| I want to… | How |
| --- | --- |
| See config / queue / skip stats | `skill_distill_status` |
| Distill the current chat right now | "summarize what we just did into a skill" (`skill_distill_now`) |
| Browse distilled skills | Toolbox → Distilled Skill Library, or `distilled_skill_list` |
| Stop injecting a skill | toggle it off in the library page (or `distilled_skill_archive`) |
| Let the AI reuse past experience | just ask — the catalog and candidate skills are in the system prompt |
| Tune the gate | package env `SKILL_DISTILLER_MIN_TOOL_CALLS` / `SKILL_DISTILLER_MIN_ROUNDS` (hot-reloaded every tick) |
| Debug | `skill_distill_status({include_logs:true})`, then `SKILL_DISTILLER_DEBUG=true` |
