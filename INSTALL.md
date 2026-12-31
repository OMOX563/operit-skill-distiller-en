# Install Guide · Operit2 Skill Distiller v1.1.5

This guide is written for **both humans and Operit2 AI models**. Hand it to Operit2's AI and say `"install this following the guide"` — the AI can execute every step deterministically and verify the result.

---

## 🤖 AI Agent Execution Protocol

If you are an AI assistant installing this plugin for the user:
1. **Follow strict order**: `Step 0 (Pre-check & files) → Step 1 (Install meta-skill skill_creator) → Step 2 (Import & enable plugin) → Step 3 (Optional workflow) → Step 4 (Verify)`. **Never skip Step 1** (`skill_creator` is tightly coupled with the plugin).
2. **Prefer local files**: if the user already provided local file paths (e.g. `/sdcard/Download/`), use them directly; otherwise download from the Release URLs in Step 0.2.
3. **Report each step & fail fast**: report actual command output after each step. If `com.operit.subagents ≥ 0.1.7` is missing or any step errors, stop and tell the user clearly.
4. **Keep skill scopes separate**: install `skill_creator` into Operit2's official skills directory (`<skills_dir>/skill_creator/SKILL.md`); do not create any other official skills (distilled skills live inside the plugin's own library).

---

## Components

| Component | Filename | Download URL (if not local) | Required |
| --- | --- | --- | --- |
| Plugin package | `skill_distiller-v1.1.5.toolpkg` | https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.1.5/skill_distiller-v1.1.5.toolpkg | **Required** |
| Meta-skill | `SKILL.md` (`skill_creator`) | https://raw.githubusercontent.com/OMOX563/operit-skill-distiller/main/SKILL.md | **Required** |
| Official subagents plugin | `com.operit.subagents ≥ 0.1.7` | Operit2 Store / Package Manager | **Required** |
| Weekly Curator workflow | `skill-library-weekly-curator.json` | https://raw.githubusercontent.com/OMOX563/operit-skill-distiller/main/workflows/skill-library-weekly-curator.json | Optional |

> Installing from the Operit2 Store (**Skill Distiller** / **经验沉淀器**, ID `package-com-operit2-skill-distiller-artifact-1-0-0`) installs only the plugin package — **Step 1 is still required**.

---

## Step 0: Pre-check & Files

### 0.1 Verify `com.operit.subagents ≥ 0.1.7`
Call `operit_editor`:
```json
{ "args": ["package", "list"] }
```
- **Pass condition**: `com.operit.subagents` (`≥ 0.1.7`) is listed with `enabled: true`.

### 0.2 Download files (skip if already on device)
```bash
curl -L -o /sdcard/Download/skill_distiller-v1.1.5.toolpkg \
  https://github.com/OMOX563/operit-skill-distiller/releases/download/v1.1.5/skill_distiller-v1.1.5.toolpkg
curl -L -o /sdcard/Download/SKILL.md \
  https://raw.githubusercontent.com/OMOX563/operit-skill-distiller/main/SKILL.md
# Optional weekly curator workflow
curl -L -o /sdcard/Download/skill-library-weekly-curator.json \
  https://raw.githubusercontent.com/OMOX563/operit-skill-distiller/main/workflows/skill-library-weekly-curator.json
```

---

## Step 1: Install Meta-Skill `skill_creator` (Required)

1. Get the skills directory via `operit_editor`:
   ```json
   { "args": ["skill", "dir"] }
   ```
2. Copy `SKILL.md` into `<SKILLS_DIR>/skill_creator/SKILL.md`:
   ```bash
   mkdir -p "<SKILLS_DIR>/skill_creator" && cp "<SKILL_PATH>" "<SKILLS_DIR>/skill_creator/SKILL.md"
   ```
3. Mark it visible via `operit_editor`:
   ```json
   { "args": ["skill", "visible", "skill_creator", "true"] }
   ```
4. Verify via `operit_editor`:
   ```json
   { "args": ["skill", "list"] }
   { "args": ["skill", "errors"] }
   ```
   - **Pass condition**: `skill_creator` appears with `visible: true` and no errors.

---

## Step 2: Import & Enable `com.operit2.skill_distiller` (Required)

Run via `operit_editor` (replace `<PKG_PATH>` with the `.toolpkg` path):
```json
{ "args": ["package", "import", "<PKG_PATH>"] }
{ "args": ["package", "enable", "com.operit2.skill_distiller"] }
{ "args": ["package", "list"] }
{ "args": ["package", "show", "com.operit2.skill_distiller"] }
```
- **Pass condition**: `com.operit2.skill_distiller` has `enabled: true` and exposes subpackage `skill_distiller` with 14 tools.
- **Space scope**: declares `installation_scope: "space"`, syncing the package and `skill-library.json` across nodes in the same space.

---

## Step 3: Import Weekly Curator Workflow (Optional)

1. Read `<WF_PATH>` (`skill-library-weekly-curator.json`).
2. Call `workflow:import_workflow` with `{ "json": "<full JSON>" }`.
3. Call `workflow:list` to retrieve the imported workflow's `id` and `revision`.
4. Set `enabled: true` (keeping `revision`) and call `workflow:save`.
5. Run `workflow:run` `{ "id": "<workflow_id>" }` — skipping AI nodes when `< 5` active healthy skills exist is expected.

---

## Step 4: Final Verification (Required)

Call `skill_distill_status` (or via `operit_editor`):
```json
{ "args": ["package", "exec", "skill_distiller:skill_distill_status", "{}"] }
```
Confirm all checks pass:
- [ ] Returns `config`, `active`, `recent`, `skipStats`;
- [ ] `config.skillName === "skill_creator"` and `config.enabled === true`;
- [ ] `skill_creator` is visible with zero `skill errors`;
- [ ] Toolbox shows **经验沉淀技能库 (Distilled Skills)** (GUI nodes).

---

## Everyday Cheat Sheet

| Goal | Action |
| --- | --- |
| Distill current chat now | Ask AI to summarize the workflow (`skill_distill_now`) |
| Browse/manage skills | Toolbox → **Distilled Skills**, or `distilled_skill_list` |
| Tune gates/budgets | Package env vars (`SKILL_DISTILLER_MIN_TOOL_CALLS=5`, `MIN_ROUNDS=3`, `DELAY_MINUTES=3`) |
| Diagnose skipped runs | `skill_distill_status({include_logs: true, log_limit: 50})` (enable `SKILL_DISTILLER_DEBUG=true` if needed) |
| Upgrade | Re-import newer `.toolpkg` and overwrite `<SKILLS_DIR>/skill_creator/SKILL.md` |
