# Local Database Schema (SQLite)

Pi-Ying stores everything **on the device**. There is no server database yet — the
online backend is phase 3 and design-only (see [BACKEND.md](BACKEND.md)).

- **Engine:** SQLite via `sqflite` (mobile) / `sqflite_common_ffi` (tests)
- **File:** `pi_ying.db`, in the app's documents directory
  (`getApplicationDocumentsDirectory()`)
- **Current schema version:** `6` (`_kSchemaVersion` in
  `apps/mobile/lib/src/db/database_service.dart`)
- **Source of truth:** `apps/mobile/lib/src/db/database_service.dart`
  (DDL + migration ladder) and `apps/mobile/lib/src/db/board_codec.dart`
  (board ⇄ blob)

There are **no declared foreign keys**. The `games` ↔ `game_states` relationship
is enforced by application code inside transactions (`deleteGame`,
`replaceAllStatesForGameAtomic`).

---

## Entity diagram

```mermaid
erDiagram
    games ||--o{ game_states : "game_id (app-enforced, no FK)"
    games {
        TEXT    game_id       PK "microsecondsSinceEpoch as string"
        INTEGER started_at       "epoch ms, NOT NULL"
        INTEGER outcome          "+1 player won / -1 clone won / 0 draw / NULL ongoing"
        INTEGER total_moves      "plie count at game end, NULL while ongoing"
        INTEGER player_area      "Chinese area score, NULL on resign or pre-v6"
        INTEGER clone_area       "Chinese area score, NULL on resign or pre-v6"
    }
    game_states {
        INTEGER id             PK "AUTOINCREMENT"
        TEXT    game_id           "logical join key to games.game_id"
        INTEGER ply               "0-based; even = player move, odd = clone move"
        INTEGER move_played       "row-major cell index, or pass sentinel"
        BLOB    diffused_image    "Int8, rows*cols bytes, quantized influence map"
        BLOB    board             "Int8, rows*cols bytes, winner-POV after backfill"
        INTEGER rows              "board height"
        INTEGER cols              "board width"
        INTEGER total_material    "sum of |cell| over the board"
        INTEGER material_balance  "sum of cell (signed)"
        INTEGER outcome           "from the row's mover POV; NULL while ongoing"
        INTEGER moves_to_end      "total_moves - ply; NULL while ongoing"
    }
    clone_config {
        TEXT key   PK "currently only 'fallback'"
        TEXT value    "NOT NULL; FallbackStrategy enum name"
    }
```

---

## Tables

### `games`

One row per game, created when a game starts and finalized when it ends.

| Column        | Type      | Null | Notes                                                                 |
|---------------|-----------|------|-----------------------------------------------------------------------|
| `game_id`     | `TEXT`    | no   | **PK.** `DateTime.now().microsecondsSinceEpoch.toString()`             |
| `started_at`  | `INTEGER` | no   | Epoch milliseconds (`millisecondsSinceEpoch`)                          |
| `outcome`     | `INTEGER` | yes  | Player POV: `+1` player won, `-1` clone won, `0` draw. `NULL` = ongoing |
| `total_moves` | `INTEGER` | yes  | Ply count at game end; `NULL` while ongoing                            |
| `player_area` | `INTEGER` | yes  | Go Chinese-style area for the player; `NULL` on resign and pre-v6 rows |
| `clone_area`  | `INTEGER` | yes  | Go Chinese-style area for the clone; `NULL` on resign and pre-v6 rows  |

Invariants:

- **Single ongoing game.** At most one row has `outcome IS NULL`
  (`findOngoingGame` takes the most recent by `started_at` defensively).
  Starting a new game deletes any prior ongoing game.
- **Resign** keeps the row (`outcome = -1`) but deletes its `game_states` rows,
  so resigned games count in statistics without teaching the clone.
- Rows are removed by `deleteGame` (single game) and `deleteAllData`
  (all games + all states; `clone_config` is preserved).

### `game_states`

One row per move (ply), written immediately after each move is applied.

| Column             | Type      | Null | Notes                                                                       |
|--------------------|-----------|------|-----------------------------------------------------------------------------|
| `id`               | `INTEGER` | no   | **PK**, `AUTOINCREMENT`                                                     |
| `game_id`          | `TEXT`    | no   | Logical join key to `games.game_id` (no FK constraint)                      |
| `ply`              | `INTEGER` | no   | 0-based move number. **Even = player, odd = clone**                         |
| `move_played`      | `INTEGER` | no   | Go: row-major index `r * cols + c`, or the pass sentinel `rows * cols` (169 on 13×13). Connect Four: column index |
| `diffused_image`   | `BLOB`    | no   | Quantized influence map, one signed byte per cell, row-major (`rows * cols`) |
| `board`            | `BLOB`    | no   | Board cells as signed bytes, row-major (`rows * cols`); see conventions     |
| `rows`             | `INTEGER` | no   | Board height (13 for shipping Go)                                           |
| `cols`             | `INTEGER` | no   | Board width (13 for shipping Go)                                            |
| `total_material`   | `INTEGER` | no   | `sum(|cell|)` — stored for filters; not read by any current query           |
| `material_balance` | `INTEGER` | no   | `sum(cell)` — sign-flipped by `invertState` on bot wins                     |
| `outcome`          | `INTEGER` | yes  | Backfilled at game end, **from this row's mover POV** (`+1` mover won, `-1` lost, `0` draw) |
| `moves_to_end`     | `INTEGER` | yes  | Backfilled at game end: `total_moves - ply`                                 |

Indexes:

| Index                     | Columns                                | Used by                                             |
|---------------------------|----------------------------------------|-----------------------------------------------------|
| `idx_game_states_game_id` | `game_id`                              | `loadStatesForGame`, `loadGameForReplay`, deletes   |
| `idx_game_states_filter`  | `total_material, material_balance`     | No current query — reserved for material-window prefilters |

### `clone_config`

Simple key/value store for clone settings.

| Column  | Type   | Null | Notes                                            |
|---------|--------|------|--------------------------------------------------|
| `key`   | `TEXT` | no   | **PK.** Only `'fallback'` is used today          |
| `value` | `TEXT` | no   | `FallbackStrategy` enum name (e.g. `goStarPoints`) |

`loadFallback` coerces unknown / no-longer-surfaced values (e.g. legacy
`goHugger`, or a Connect-Four personality persisted while in Go mode) to the
current default, `goStarPoints`.

---

## Storage conventions

- **Winner-POV boards.** When a game ends, every row of that game is aligned so
  the winner's stones are `+1`: player wins and draws are stored as-is, clone
  wins are rewritten with `invertState` (board sign-flipped, `diffused_image`
  recomputed on the flipped board, `material_balance` negated) inside one
  transaction. Readers that need display perspective (`loadGameForReplay`) must
  apply `flipPerspective` themselves when `outcome == -1`.
- **Per-row outcome is mover-relative.** `backfillStates` sets
  `outcome = (ply % 2 == 0) ? gameOutcome : -gameOutcome`, matching the
  even/odd ply convention above.
- **Blobs are raw signed bytes**, row-major, exactly `rows * cols` long — never
  JSON or text. `board_codec.dart` converts via `Int8List` ⇄ `Uint8List`.
- **Pass rows are stored** (needed for replay and two-pass termination) but are
  excluded from the clone's candidate pool at retrieval time.
- **Bulk load on startup.** `loadAllGameStates()` reads the whole table into the
  in-memory `GameLog`; retrieval then runs in memory, not in SQL.

---

## Migration history

Migrations run in `onUpgrade` as an `if (oldVersion < N)` ladder.

| Version | Change                                                                                   |
|---------|------------------------------------------------------------------------------------------|
| 1 → 2   | Perspective convention changed from per-row to per-game winner-POV                       |
| 2 → 3   | Replaced bit-hash similarity with quantized diffused images                               |
| 3 → 4   | Active game switched from Connect Four to Go (13×13)                                     |
| 4 → 5   | Pi-Ying / 皮影 rebrand — destructive wipe (`game_states` dropped and recreated, `games` cleared) |
| 5 → 6   | **Additive:** `ALTER TABLE games ADD COLUMN player_area / clone_area` (nullable). Prior history is kept; legacy rows surface as "DNF" in the home-screen strip |

Upgrading from any version below 5 therefore resets game history; 5 → 6 keeps it.

---

## Backend (phase 3, not implemented)

The planned server schema (bots, matches, replays, ratings) is described in
[BACKEND.md](BACKEND.md). It does not exist in code yet — there is no server
package and no REST API in this repository.
