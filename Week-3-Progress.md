# Week 3 Progress (09.12 - 18.12)

## 11.12
- Added reset.sh to remove containers, network and volume, with a confirmation prompt
- Added sql/schema.sql with the students table, applied from start.sh after the database is ready
- Installed libpqxx in the Dockerfile and linked it in CMake

Next: database connection layer, then the CRUD commands.