# Week 2 Progress (02.12 – 08.12)

## Goal
Turn the Week 1 script skeletons into a working Docker setup: a PostgreSQL
container and the C++ app container on a private network, managed by Bash
scripts, with the first image published to Docker Hub.

## What was done
- **common.sh** — shared helpers (log, die, load_env, require_docker, and
  network/volume/container checks) that every script sources.
- **start.sh** — brings the whole system up, and is safe to run more than once:
  - creates the bridge network and the named volume if missing
  - starts the PostgreSQL container and waits with pg_isready
  - builds the C++ app image and runs the app container
- **stop.sh** — removes the containers and the network, keeps the volume so
  the data survives.
- **status.sh** — reports containers, network, volume, database connectivity
  and whether the image is built, without changing anything.
- **push.sh** — publishes the app image to Docker Hub (latest + an optional
  version tag).
- **sis** — root wrapper that runs one CLI command in a throwaway app container.
- First image published: `efeiregur0/sis-project-app` (tags `latest`, `v0.1`).

## Workflow
- 5 feature branches, 5 pull requests (#16–#20), each self-reviewed and merged
  into develop; all 7 Week 2 issues (#9–#15) closed.
- Every script passes `shellcheck -x` and uses `set -euo pipefail` with a trap.

## Notes / next week
- The image is currently single-arch (arm64). Multi-arch (arm64 + amd64) with
  buildx is planned for Week 3.
- Week 3: libpqxx CRUD, tests, CI, reset.sh, final docs and the v1.0 release.