# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Pi-Ying (皮影) is a mobile game where players play classic board games against an AI "clone" that learns exclusively from their own past games using case-based reasoning over game history (no neural networks or minimax). The clone narrates every decision it makes.

The shipping game is **Go on 13×13**. Connect Four remains in the engine as regression coverage only — it is not surfaced in the app.

Docs: `docs/PROJECT.md` (design spec), `docs/database_schema.md` (local SQLite schema v6), `docs/BACKEND.md` (phase-3 backend design, not implemented).

## Tech Stack

- **Language:** Dart everywhere (client, server, shared logic) — SDK `>=3.11.5 <4.0.0`
- **Mobile:** Flutter `>=3.38.4` (CustomPainter for boards, sqflite for local storage, plain `ChangeNotifier` + `InheritedNotifier` for state, `google_fonts` Klee One for typography)
- **Web frontend:** Flutter Web (phase 3 — `apps/play/`, not created yet)
- **Backend:** Dart Frog or Relic compiled to a native binary, SQLite (phase 3 — `apps/server/`, not created yet; see `docs/BACKEND.md`)

## Build & Development Commands

This is a Dart pub workspace. The shared game engine is a pure Dart package; apps depend on it via path. `flutter pub get` at the repo root resolves both packages.

```bash
# Workspace root
flutter pub get                     # Resolve engine + app
git config core.hooksPath scripts/  # Optional: format + analyze pre-commit hook

# Game engine (packages/game_engine/)
dart test                          # Run all tests
dart test test/some_test.dart      # Run a single test
dart analyze                       # Static analysis
dart run bin/go_smoke_benchmark.dart [games] [size] [seed]
dart run bin/go_personality_round_robin.dart   # Go fallback strength gate

# Mobile app (apps/mobile/)
flutter run                        # Run on connected device/emulator
flutter test                       # Run widget/unit tests
flutter analyze                    # Static analysis
flutter build apk                  # Android release build
flutter build ios                  # iOS release build
```

There is no web or server package yet — both are phase 3 (`docs/BACKEND.md`).

## Architecture

### Monorepo layout (Dart pub workspaces)

- `packages/game_engine/` — Pure Dart library, no Flutter dependency. Contains all game logic: board representation, rules, perspective/mirror transforms, diffusion kernels, similarity search, move selection, and clone narration. `lib/src/games/` holds `go.dart` (shipping) and `connect_four.dart` (regression); `bin/` holds benchmarks and personality round-robin gates.
- `apps/mobile/` — Flutter app (Android shipping, iOS from the same codebase). Depends on game_engine. Screens: start, game, post-game, history, replay, settings.
- `apps/server/` (Dart backend) and `apps/play/` (Flutter Web client) — phase 3, not created yet. See `docs/BACKEND.md`.
- `docs/`, `openspec/`, `scripts/pre-commit`.

### Core engine design

**Board representation:** 2D array of signed bytes (`Int8`). Values are -1/0/+1 for most games; chess uses piece-value weights (pawn=1, knight/bishop=3, rook=5, queen=9, king=20). Negative = opponent.

**Clone decision pipeline:**
1. Run four queries against stored rows: perspective × mirror (`flipPerspective(current)` and unchanged, each also mirrored). The per-game `CandidateFilter` trims the candidate pool by ply window (±2 Connect Four, ±4 Go), widening (window ×2, up to 8 rounds) when fewer than 5 candidates survive. Pass-move rows are excluded — their boards are byte-equal to the prior state.
2. Rank survivors by L1 distance over the quantized Int8 diffused image; cap at top-K per query (K=20).
3. Outcome filter: keep `outcome=+1` rows from the perspective-flipped queries (own past wins), `outcome=-1` rows from the unflipped queries (own past losses); discard cross-side rows; drop candidates beyond the per-game L1 ceiling.
4. Accumulate `weight × candidate.diffusedImage` (mirrored if from a mirror query) into a single signed heatmap, where `weight = 1/(1+movesToEnd) × 1/(1+l1Distance)`. Weights are always positive; the candidate image's natural sign carries the win/loss lesson.
5. Score each legal move via the per-game `MoveScorer`; pick the highest. If the chosen move's score is `≤ 0`, fall back to the personality strategy (the all-losing guard).
6. Generate narration text reporting the number of **distinct games** the candidates came from (not stored rows).

**Diffusion kernels** are the game-specific core — each game defines how piece influence spreads across the board. Go: 4-orthogonal only (diagonals would over-claim corners), 2 steps at attenuation 0.5, not blocked by stones. Connect Four: along the four winning directions, 2 steps at 0.5. Chess (future): along legal move paths. The diffused board is an influence map; we quantize it to Int8 (one signed byte per cell) before storage and L1 matching.

**Storage convention** is per-game winner-POV (write-time):
- Player-won games: rows stored as-is.
- Bot-won games: every row replaced by `invertState(...)` — board sign-flipped, diffused image recomputed on the flipped board.
- Draws: rows stored as-is.
- No write-time mirror normalization — left/right symmetry is handled at read time via the mirror queries above.

**Cold start:** Player picks a fallback personality via a 5-step slider, ordered by observed strength in round-robin self-play. **Go (active):** Wanderer (`random`), **Star-point (`goStarPoints`) — default**, Contact (`goContact`), Diamond (`goDiamond`), Greedy (`goGreedyArea`). Connect Four personalities (`pileFocus`, `ownPileAdjacent`, `greedyConnect`, `greedyConnectDefense`, `middleFocus`) survive in the engine for benchmark use only — never surfaced via UI; persisted values coerce to the Go default at read time. The fallback fires when the clone has no relevant data, when retrieval returns nothing past the L1 ceiling, or when the all-losing guard trips.

### Data flow

Each move is stored as `(board, diffused_image, move_played, ply, game_id, total_material, material_balance, outcome, moves_to_end)` in the `game_states` table; `games` holds one row per game and `clone_config` the fallback personality. `outcome` and `moves_to_end` are null while a game is in progress and backfilled across every row of the game when it ends. Resigning keeps the `games` row (counts as a loss) but deletes its `game_states` rows so the brain doesn't learn from them. **SQLite schema is at v6** — full details in `docs/database_schema.md`.

## OpenSpec Workflow

This project uses [OpenSpec](https://github.com/Fission-AI/OpenSpec) for spec-driven development. Configuration lives in `openspec/config.yaml`.

**Commands:**
- `/opsx:propose <idea>` — Create a change proposal (generates proposal.md, specs/, design.md, tasks.md)
- `/opsx:apply` — Implement the tasks from a proposal
- `/opsx:archive` — Archive completed work
- `/opsx:verify` — Verify implementation against spec
- `/opsx:continue` — Resume work on an existing proposal

**Artifact structure:** Each change lives in `openspec/changes/<feature-name>/` containing:
- `proposal.md` — Rationale and scope
- `specs/` — Requirements and scenarios
- `design.md` — Technical approach
- `tasks.md` — Implementation checklist

Completed work is archived to `openspec/changes/archive/<date>-<feature-name>/`.

**Philosophy:** Fluid, not rigid — any artifact can be updated at any time. Iterate, don't waterfall.

## Build Phases

The project follows a strict phase order — validate fun before building infrastructure:
1. Game engine + mobile app — **shipped** (Connect Four MVP)
2. Diffusion kernels + inversion + Go cutover + UX polish (history, replay, area score) — **shipped**
3. Online backend, clone-vs-clone league, web frontend — *not started* (`docs/BACKEND.md`)
4. Additional games (Othello, Chess, 19×19 Go)

Adding a new game = new rules module + new diffusion kernel. Everything else (clone brain, storage, similarity, narration, UI) is reused.

## Design Principles

- **Keep it simple, clean, and maintainable.** This is the prime directive. Resist complexity at every level.
- **Validate fun before building infrastructure.** The offline single-player loop must be compelling before investing in server architecture.
- **Transparency over magic.** The clone always explains itself.
- **One language everywhere.** Dart for client, server, and shared logic.
