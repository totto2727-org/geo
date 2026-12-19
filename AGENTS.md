# @totto2727/geo

2D spatial geometry, planar/geographic algorithms, adaptive predicates (`robust`), and R-tree indexing (`rtree`) in MoonBit, ported from `georust/geo`.

## Commands

Run from the repository root inside `nix develop`:

- `moon info` — Regenerate `.mbti` interfaces after public API changes.
- `moon check` — Type-check all source packages and `.mbt.md` examples.
- `moon test` — Run all unit tests and checked MoonBit documentation examples (including `src/**/*.mbt.md`).
- `moon check <path>/README.mbt.md` / `moon test <path>/README.mbt.md` — Check and test a package README (`src/geo/2d`, `src/geo/2d/type`, `src/robust`, `src/rtree`).
- `moon package --list` — List files eligible for Mooncakes publication.
- `git diff --check` — Verify no whitespace errors before handoff.

## Rules

- Scope is 2D `Double` coordinates only; 3D coordinates and geodesic Karney calculations are out of scope unless implemented with checked examples.
- Planar algorithms use Euclidean geometry; geographic algorithms use their documented spherical or ellipsoidal metric in meters-based units.
- Resolve released dependencies from Mooncakes; do not add local overlays or path dependencies for consumer-facing validation.
- Keep committed source, configuration, and documentation in English.
- Keep root `README.mbt.md` as the physical module overview with relative symlink `README.md -> README.mbt.md`. Keep package-local `README.mbt.md` files scoped to package role, checked use case, and API links.
- Preserve executable `src/**/*.mbt.md` doctests and `docs/api-correspondence/guide.md` (and per-library notes) when porting or renaming APIs.
- Update `moon.mod`, `.mbti` interfaces, and `///` doc comments together on public API changes.
- Do not add a separate `CLAUDE.md`; `AGENTS.md` is the sole contributor guide.
