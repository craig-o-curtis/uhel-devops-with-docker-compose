# University of Helsinki DevOps with Docker Compose (DevOps with Docker, Fall 2026)

This repository contains my submission and practice work for the University of Helsinki **DevOps with Docker** course.

## Repository layout

- `2_01/` contains the first Compose exercise: persist the simple web service's log to the host.
- `2_02/` contains the simple web server exercise.
- `2_03-10/` contains the example frontend and backend stack used for Compose, Redis, Postgres, bind mount, Nginx reverse proxy, and closed-port exercises. Its `docker-compose.yaml` is expanded as the exercises progress.
- `2_11/README.md` contains my answer about development environments.
- `example-app/` contains the course example frontend and backend source used to build the images for `2_03-10/`.
- `tests/` contains the local exercise checks, also run by GitHub Actions.
- `practice/` contains additional Docker experiments that are separate from the numbered exercise answers.
- `NOTES.md` contains personal reference notes; it is not an exercise answer.

## Running the stack

The main Compose project is in `2_03-10/`. From that directory, start it with:

```bash
docker compose up -d
```

With Nginx configured, open <http://localhost:8000>. To stop the stack:

```bash
docker compose down
```

## Running exercise checks

From the repository root, run an individual check, for example:

```bash
bash tests/test_2_01_writing_to_log.sh
```

GitHub Actions runs the exercise checks on pushes and pull requests.
