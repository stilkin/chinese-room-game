# Pi-Ying · 皮影

A mobile game where you play classic board games against an AI **clone** that
learns exclusively from your own past games. The clone starts bad, improves as
you play, and narrates every decision it makes — reflecting your own patterns
back at you.

The shipping game is **Go on 13×13**. Connect Four lives on in the engine as
regression coverage but is not surfaced in the app.

- **No neural networks, no minimax, no look-ahead.** The clone uses
  case-based reasoning over your game history.
- **Fully local.** All game data lives on the device in SQLite; there is no
  account, no server, and no gameplay network calls. (The only network use is
  `google_fonts` fetching the Klee One typeface on first launch — it is cached
  afterwards and falls back to a system font when offline.)
- **Transparent.** Every clone move comes with a one-line explanation.

## How the clone works

1. **Every move is logged** together with a perceptual fingerprint of the board:
   a diffused influence map quantized to one signed byte per cell.
2. **On its turn the clone runs four queries** against that history —
   perspective × mirror — to exploit the winner-POV storage convention and the
   board's left/right symmetry.
3. **Survivors are ranked by L1 distance** over the quantized images (top 20 per
   query, with a per-game distance ceiling). Rows where the clone's side won are
   kept from the flipped queries, rows where it lost from the unflipped ones.
4. **Candidates are accumulated into one signed heatmap**, weighted by
   `1/(1+movesToEnd) × 1/(1+l1Distance)` — closer matches and faster wins count
   more. The legal move with the highest score is played.
5. **Fallback.** With no relevant data, or when every option scores ≤ 0, the
   clone plays a personality strategy you pick in Settings (Wanderer,
   Star-point, Contact, Diamond, Greedy).

Also in the app: resume an interrupted game, pass and resign, a running
Chinese-style area score, a per-game area history strip, a game history browser
and a scrubbable replay viewer.

Full design rationale: [docs/PROJECT.md](docs/PROJECT.md).

## Tech stack

| Layer            | Choice                                                                 |
|------------------|------------------------------------------------------------------------|
| Language         | Dart (≥ 3.11.5, < 4.0.0) everywhere — engine, app, and (later) server   |
| Mobile           | Flutter (≥ 3.38.4), Android shipping, iOS from the same codebase        |
| Board rendering  | `CustomPainter` (`go_board.dart`), built-in animation + haptics         |
| State            | Plain `ChangeNotifier` (`GameNotifier`) exposed via `InheritedNotifier` |
| Local storage    | SQLite via `sqflite` (+ `path`, `path_provider`)                        |
| Typography       | `google_fonts` — Klee One (Latin + CJK)                                 |
| Dev/test         | `test`, `lints`, `flutter_test`, `sqflite_common_ffi`, `flutter_lints`, `flutter_launcher_icons` |
| Repo layout      | Dart pub workspace (`pubspec.yaml` at the root)                         |

No REST API and no server exist yet — the online backend is phase 3 and
design-only ([docs/BACKEND.md](docs/BACKEND.md)).

## Prerequisites

- Flutter SDK ≥ 3.38.4 (bundles a compatible Dart SDK)
- Android SDK / Android Studio for Android builds; Xcode + CocoaPods for iOS
- Optional: Python 3 + Pillow, only to regenerate the launcher icon
  (`apps/mobile/scripts/gen_icon.py`)

## Installation & configuration

```bash
git clone <repo-url> chinese-room-game
cd chinese-room-game

# Resolve the whole workspace (engine + app) in one go
flutter pub get

# Optional: enable the format + analyze pre-commit hook
git config core.hooksPath scripts/
```

No environment variables, secrets, or API keys are required. A few things worth
knowing before a release build:

- The Android application id is `com.piying.pi_ying`
  (`apps/mobile/android/app/build.gradle.kts`).
- Release builds currently sign with the **debug** keys (marked `TODO` in
  `build.gradle.kts`); configure a real signing config before publishing.
- The database is created automatically on first launch at schema version 6;
  see [docs/database_schema.md](docs/database_schema.md).

## Running the project

```bash
# Play on a connected device or emulator
cd apps/mobile
flutter run

# Tests
cd packages/game_engine && dart test        # engine unit + integration tests
cd apps/mobile        && flutter test       # widget / notifier / DB tests

# Static analysis
dart analyze packages/game_engine/
(cd apps/mobile && flutter analyze)

# Release builds
(cd apps/mobile && flutter build apk)
(cd apps/mobile && flutter build ios)
```

Engine benchmarks and self-play gates (run from `packages/game_engine/`):

```bash
dart run bin/go_smoke_benchmark.dart [games] [size] [seed]
dart run bin/go_personality_round_robin.dart     # Go fallback strength gate
dart run bin/self_play_benchmark.dart            # retrieval / L1 tuning
dart run bin/personality_round_robin.dart        # Connect Four personalities
```

## Project structure

```
packages/game_engine/   Pure Dart library — rules, diffusion, similarity,
                        clone brain, narration (no Flutter dependency)
  lib/src/games/        go.dart (shipping), connect_four.dart (regression)
  bin/                  benchmarks and personality round-robin gates
  test/                 engine tests
apps/mobile/            Flutter app — screens, Go board widget, state, sqflite
  lib/src/db/           DatabaseService (schema v6) + board blob codec
  test/                 widget / notifier / database tests
docs/                   PROJECT.md, BACKEND.md, database_schema.md
openspec/               Spec-driven workflow: specs/ + changes/ (+ archive/)
scripts/pre-commit      dart format + analyze hook
```

## Documentation

| Document | Contents |
|----------|----------|
| [docs/PROJECT.md](docs/PROJECT.md) | Design spec: clone engine, diffusion kernels, tech stack, build phases |
| [docs/database_schema.md](docs/database_schema.md) | Local SQLite schema (tables, columns, indexes, ER diagram, migrations) |
| [docs/BACKEND.md](docs/BACKEND.md) | Phase-3 online backend design — **not implemented** |
| [CLAUDE.md](CLAUDE.md) | Agent/contributor instructions |
| [openspec/](openspec/) | Canonical specs and change proposals |

## Status

Go on 13×13 is playable on Android with learning from completed games, history
and replays. Next: the online backend and clone-vs-clone league (phase 3), then
more games — Othello, Chess, 19×19 Go. Adding a game means a new rules module
plus a diffusion kernel; the brain, storage, similarity search, narration, and
UI are reused.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE) — free for personal use,
research, education, and other noncommercial purposes. Commercial use requires
a separate license.
