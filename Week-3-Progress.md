# Week 3 Progress (09.12 - 18.12)

## 11.12
- Added reset.sh to remove containers, network and volume, with a confirmation prompt
- Added sql/schema.sql with the students table, applied from start.sh after the database is ready
- Installed libpqxx in the Dockerfile and linked it in CMake

## 14.12
- Added the database connection layer: Database class reads its settings from
  the environment and owns the pqxx connection
- Implemented list and add
- add uses a parameterized query inside a transaction, so a duplicate id or
  email rolls back instead of leaving a broken row
- Switched to GitHub CLI for the whole branch-PR-merge loop

Next: update, delete, validation, logging.

## 15.12
- Implemented the remaining CRUD commands: update and delete
- Added input validation (id, email format, field lengths)
- Added operation and error logging to logs/sis.log
- Added 15 unit tests for validation and logger
- Added a GitHub Actions CI pipeline (build + tests), green on every push and PR
- Found and fixed a bug: the Docker image build broke after the test target was
  added, because the image does not copy tests/. Guarded the test target with
  if(EXISTS), so a clean build works again
- Wrote INSTALL.md and MANUAL.md, finalized README
- Pushed the final image to Docker Hub (latest + v1.0)
- Merged develop into main and tagged v1.0
- Decided not to build a multi-arch image: the project requirements only ask
  for a publicly accessible image, so the single-arch (arm64) image is kept to
  avoid extra scope. This replaces the multi-arch plan from Week 1 and Week 2.

The project is complete: full CRUD on PostgreSQL in Docker, orchestrated with
Bash scripts, tested, documented and running in CI.