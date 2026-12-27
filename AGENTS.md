# nixpkgs-review-gha

Custom-maintained `nixpkgs-review-gha` runner tracking upstream `Mic92/nixpkgs-review-gha` with fleet-specific enhancements (Cachix upload, failed-build evidence bundles, `cores`/`swap-gb` inputs, and upterm debugging on failure).

## Layout

| Path | Responsibility |
|---|---|
| `.github/workflows/build.yml` | Builds reviewed nixpkgs PR derivations, pushes to Cachix, and uploads failure evidence bundles. |
| `.github/workflows/review.yml` | Orchestrates `nixpkgs-review` jobs and posts reports. |
| `.github/workflows/self-update.yml` | Tracks upstream `Mic92/nixpkgs-review-gha` changes. |
| `.github/actions/setup-nix/action.yml` | Nix runner bootstrap action. |
| `review/` | Nushell review and report scripts (`review.nu`, `report.nu`). |
| `api/` | Rust HTTP API + NixOS module (`api/src/`, `api/module.nix`). |

## Conventions

- Keep changes to upstream-owned files (`api/`, `review/`) minimal and well-scoped so `.github/workflows/self-update.yml` merges cleanly.
- See `docs/architecture.md` for component boundaries and workflow invariants.
