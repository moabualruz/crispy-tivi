# CLAUDE.md: Project Context for CrispyTivi

## Summary

CrispyTivi is a cross-platform IPTV and media streaming application.

- UI: Flutter + Riverpod (`app/flutter/`)
- Native/backend logic: Rust workspace under `rust/`
- Media: `media_kit`
- Persistence: SQLite via Dart and Rust layers
- Targets: Linux, Windows, Android phone/tablet/TV, iOS, Web

`AGENTS.md` holds the shared project rules (boundaries, design-system rules, commit format); its OMX sections apply only to oh-my-codex sessions.

## Source Of Truth

Use the checked-in project materials only:

- `docs/` for project screenshots and checked-in documentation
- `app/flutter/integration_test/` and `app/flutter/test/` for executable behavior
- `rust/crates/crispy-core/` for backend/domain behavior
- existing theme tokens and widgets under `app/flutter/lib/core/`

If a feature is undocumented, treat the current code plus passing tests as the
authoritative baseline and update checked-in docs when you clarify behavior.

## Architecture Rules

- Put business logic, parsing, validation, sync, and persistence in Rust when it
  belongs below the UI boundary; do not duplicate it in Dart.
- Keep Flutter focused on presentation, interaction, routing, and platform UX.
- Keep browsing/search/list surfaces pagination-first. Do not route product code
  back through load-all state as a shortcut.

## UI Rules

- Reuse theme tokens from `app/flutter/lib/core/theme/` and shared widgets from
  `app/flutter/lib/core/widgets/` before inventing new ones.
- Preserve the project's dark, utility-first visual language.
- On TV and remote-style surfaces, protect focus behavior and visibility.

## Testing Rules

- Prefer narrow, reliable tests over broad but flaky smoke coverage.
- Keep Linux native integration and Android emulator verification runnable.
- When a test starts failing because the UI moved to pagination-backed behavior,
  fix the test to follow the real user path rather than regressing product code.

## Quality Commands

```bash
just ci   # local merge gate: Rust fmt/clippy/test, Flutter format/analyze/boundary/unit tests
cd app/flutter && flutter test integration_test/main_test.dart -d linux
./scripts/android/run_emulator_integration.sh integration_test/main_test.dart
```

## Git Rules

- Keep commits intentional and scoped.
- Do not commit secrets, local credential overrides, or machine-specific state.
- Use Lore-style commit messages (see `AGENTS.md`): why-first intent line, and
  the trailers that add value, such as constraints, rejected options,
  verification and known gaps.
