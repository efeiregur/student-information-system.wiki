# Week 1 Progress (25.11 – 02.12)

## Done
- Created GitHub and Docker Hub accounts with my school email
- Set up the development environment on Ubuntu 24.04 (arm64, UTM VM): Docker, git, g++, CMake, libpqxx, shellcheck, GitHub CLI
- Created the repository with `main` and `develop` branches
- Added a ruleset that blocks direct pushes to `main` and `develop` (pull request required)
- Created the project board (SIS Board) and milestones for each week
- Opened issues #1–#5
- Merged 3 pull requests: C++ project structure (#6), Dockerfile skeleton (#7), Bash script skeletons (#8)

## Problems and solutions
- GitHub does not accept passwords in the terminal → logged in with GitHub CLI (`gh auth login`)
- My VM is arm64 → the final Docker Hub image will be built for both arm64 and amd64

## Next week
- PostgreSQL container with a named volume and a private network
- Fill in start.sh, stop.sh and status.sh
- Wait for the database with pg_isready
- Push the first image to Docker Hub