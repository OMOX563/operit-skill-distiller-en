# Operit2 Skill Distiller (经验沉淀器) · v1.1.7

> Hermes-style skill distillation & refine-on-use loop for Operit2: observes task trajectories, detects high-value learning signals, spawns background reviews, and maintains a plugin-owned skill library.

| Item | Details |
| --- | --- |
| Version | **v1.1.7** (`com.operit2.skill_distiller`, `installation_scope: space`, API `2.0.1`) |
| Repository | https://github.com/OMOX563/operit-skill-distiller |
| Latest Release | https://github.com/OMOX563/operit-skill-distiller/releases/tag/v1.1.7 |
| Plugin Artifact | `dist/skill_distiller-v1.1.7.toolpkg` (Operit2 Store: **Skill Distiller** / **经验沉淀器**) |
| Guides | [Install Guide (EN / AI-Executable)](INSTALL.en.md) ・ [中文安装说明](INSTALL.md) ・ [中文 README](README.md) |
| Companion Files | Meta-skill [`SKILL.md`](SKILL.md) (`skill_creator`) ・ Weekly Curator [`workflows/skill-library-weekly-curator.json`](workflows/skill-library-weekly-curator.json) |

---

## How It Works (Hermes Learning Loop)

```text
Observe
  Standard gate (tools ≥ 5 & rounds ≥ 3)
  │ OR high-value signals: Refine-on-Use (read skills + tool error) / Error-Recovery (✗→✓) / Repeat Pattern (≥3x)
  │ (borderline pure read-only turns with zero errors are suppressed)
  ▼ Wait N minutes (default 3; postponed automatically if chat resumes)
Distill & Refine
  Background subagent receives transcript + redacted tool evidence + usedSkills + trigger signal
  ├── Fails value gate (one-off / static fact) → silent exit
  └── Passes → patch usedSkills first; supports distilling multiple independent skills per run
  ▼ Safety lint gate → plugin-internal library (official skill list stays clean) + Space sync
Reuse
  Catalog ranked by time-decayed reads + 7-day cold-start slots + suspicious demotion
  Top-3 candidates matched by user keywords + recent chat tools + optional `triggers`
```

---

## ⚠️ Required Components

| Component | Source | Required |
| --- | --- | --- |
| Plugin `skill_distiller-v1.1.7.toolpkg` | Release / Store | **Required** |
| Meta-skill `SKILL.md` (`skill_creator`) | [`SKILL.md`](SKILL.md) | **Required** |
| Official subagents `com.operit.subagents ≥ 0.1.7` | Store / Package Manager | **Required** |
| Weekly Curator workflow | [`workflows/skill-library-weekly-curator.json`](workflows/skill-library-weekly-curator.json) | Recommended |

> Hand [`INSTALL.en.md`](INSTALL.en.md) to Operit2's AI to install and verify automatically.

---

## Key Capabilities

- **Refine-on-Use & Signal-Driven Triggers**: tracks `usedSkills` read during a chat and feeds them to the review subagent; fast-tracks error-recovery (`✗ → ✓`) and `skill-refine` turns; detects cross-session repeated workflows (≥3x via non-reversible FNV-1a hashes); suppresses borderline read-only noise.
- **Multi-Skill Distillation & Patch-First Maintenance**: one complex review can create/patch/archive multiple independent skills (`job.skills` + aggregated notification), with history rollback and L2 attachments.
- **Smart Routing & `SKILL.md` Portability**: matches candidates using keywords, recent chat tools, and `triggers`; protects new skills for 7 days (up to 2 cold-start slots); demotes `suspicious` skills with `[待复核]`; exports/imports standard YAML-frontmatter `SKILL.md` (`distilled_skill_export` / `distilled_skill_import`) with full safety scanning; warns when short non-procedural text looks like a static fact.
- **Cross-Device Sync & End-to-End Redaction**: Space LWW sync with 30-day tombstones & delete guards; character-level header/quote redaction separating outer wrapper quotes from inner parameter quotes & standalone quoted auth values, session parameter masking, and pre-truncation legacy record cleanup on `open()`.

---

## Local Verification & Packaging (Zero External Dependencies)

```bash
node tests/run.mjs       # 41 security, Hermes loop, and Space sync safety test suites
node scripts/check.mjs   # manifest, METADATA (14 tools / 9 env), hook & UI registration checks
python scripts/pack.py   # runs all gates above before writing dist/skill_distiller-v1.1.7.toolpkg
```
