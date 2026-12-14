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