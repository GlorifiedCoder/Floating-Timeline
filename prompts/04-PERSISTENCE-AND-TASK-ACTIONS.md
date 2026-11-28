# Prompt 04 — Add SQLite Persistence and Task Actions

Before implementation, present the selected SQLite integration and migration approach for approval. Use one data-access route and keep writes behind the Rust/domain service boundary.

Implement only approved models and actions:
- Persist schedule rules, activity occurrences, tasks, preferences and relevant history.
- Versioned migrations.
- Complete, edit, reorder, replace, postpone, skip and reschedule actions.
- Preserve unfinished work and task history.
- Validate all command inputs.
- Use parameterized SQL.
- Handle startup/restart state.

Add integration tests for persistence and migrations. Do not add cloud sync, login, network calls or telemetry. Update docs, changelog and status.
