# Architecture — nixpkgs-review-gha

```mermaid
flowchart LR
  Trigger["workflow_dispatch / API trigger"] --> Review[".github/workflows/review.yml"]
  Review --> Build[".github/workflows/build.yml"]
  Build --> Scripts["review/review.nu + review/report.nu"]
  Build --> Cachix["Cachix Binary Cache + Evidence Bundle"]
  Upstream["Mic92/nixpkgs-review-gha"] -.-> SelfUpdate[".github/workflows/self-update.yml"]
```

## Components

| Component | Purpose | Key Files |
|---|---|---|
| Review & Build Workflows | Dispatches `nixpkgs-review`, builds packages with configurable `cores`/`swap-gb`, pushes to Cachix, and uploads failure evidence. | `.github/workflows/review.yml`, `.github/workflows/build.yml`, `.github/actions/setup-nix/action.yml` |
| Review Scripts | Nushell wrappers running `nixpkgs-review` and formatting PR review reports. | `review/review.nu`, `review/report.nu` |
| API Service & Module | Rust webhook/OIDC API server and NixOS service module (upstream-tracked). | `api/src/api.rs`, `api/src/nixpkgs_review.rs`, `api/src/github/oidc.rs`, `api/module.nix` |
| Upstream Sync | Keeps this repo aligned with `Mic92/nixpkgs-review-gha`. | `.github/workflows/self-update.yml`, `.github/workflows/check.yml` |

## Invariants

1. **Upstream mergeability:** Avoid gratuitous rewrites in upstream-tracked directories (`api/`, `review/`) so `self-update.yml` stays conflict-free.
2. **Action security:** Keep custom workflow additions pinned by commit SHA with explicit least-privilege permissions.
