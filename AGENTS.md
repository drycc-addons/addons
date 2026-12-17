# Drycc Addons — Agent Instructions

> Component of the Drycc Workflow platform. `../../workflow/AGENTS.md`
> defines the platform-wide rules — Language, commit format, design and
> test discipline, the Controller API contract, CI-injected build
> variables (DEV_REGISTRY/CODENAME), and the integration architecture —
> and they apply in full here. This file adds only the rules specific to
> this repository; update it in the same commit that changes them.

## Project

This repository contains addons which the Helm Broker uses. Addon charts
follow the Bitnami chart structure; `addons/` holds the addon sources and
the index files published as releases.

## Build and Test

- `make check` — lint the charts in `./addons` via `scripts/checker.sh`.
- `make prepare-assets` — package release assets.
- `make ci-pr` / `make ci-master` / `make ci-release` — CI entry points
  (check plus prepare-assets; ci-release also pushes and branches).
