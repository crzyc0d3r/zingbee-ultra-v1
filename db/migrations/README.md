# Database migrations

These SQL files extend the [base schema](../schema.sql). The repository
has no automated migration runner. Review the scripts, confirm the target
host and database, and back up existing data before making changes.
For local setup, see [the database instructions](../../README.md#4-database-setup).

## Apply migrations in order

| File | Effect |
| --- | --- |
| [001_prompt_overrides.sql](001_prompt_overrides.sql) | Creates the `prompt_overrides` table for scoped tuning |
| [002_prompt_overrides_unique.sql](002_prompt_overrides_unique.sql) | Removes duplicate active rows, keeping the latest by `updated_at`, then adds partial unique indexes for concurrent upserts |
| [003_quest_projects_schema.sql](003_quest_projects_schema.sql) | Creates the `quest_projects` schema, four project and chat tables, and their lookup indexes |

Apply `001` before `002`. For installs that already have the table,
check for duplicate active overrides before running `002`.

The Quests tables are `quest_projects.projects`, `quest_projects.chat_sessions`,
`quest_projects.chat_messages` and `quest_projects.project_files`. They
store student, quest, subject and theme identifiers without foreign keys
into `public`. The `public.quests` table belongs to the base schema.

## Scope keys

The `prompt_overrides` table uses a `(scope_type, scope_key)` pair to target overrides.
Valid scope types and their expected `scope_key` values:

| scope_type | scope_key | Example |
|---|---|---|
| `global` | literal string `"global"` | Applies to all 6,600 facts across all subjects |
| `subject` | Subject name (lowercase) | `"biology"`, `"chemistry"`, `"math"` |
| `phase` | `"<subject>:<phase_number>"` | `"chemistry:3"` |
| `theme` | Theme UUID | `"a1b2c3d4-..."` — use the UUID, NOT the human-readable name |
| `capsule` | Capsule UUID | `"e5f6a7b8-..."` |
| `strategy` | Strategy name | `"direct"`, `"analogy"`, `"story"`, `"visual_verbal"`, `"socratic"` |

**Critical:** Theme and capsule `scope_key` values must be UUIDs, never display names. Display
names change; UUIDs are stable. The API enforces UUID lookup at write time via
`apply_prompt_overrides()` in `explanation_gen_service.py`.

**Blast radius reference:**

| scope_type | Approximate facts affected |
|---|---|
| `global` | ~6,600 (all) — requires human approval gate (C-4) |
| `subject` | ~1,200–1,650 |
| `phase` | ~300–500 |
| `theme` | ~60–80 |
| `capsule` | ~10–15 |
| `strategy` | Varies by scope; filters to one generation strategy only |
