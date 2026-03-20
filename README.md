# Private SearxNG Web

This project runs a private instance of [SearxNG](https://searxng.org/) using Docker Compose.

## What it does

- Starts a local SearxNG metasearch server in a container.
- Exposes it on `http://127.0.0.1:4000`.
- Uses local config from `searxng/settings.yml`.
- Persists SearxNG cache in a Docker volume (`searxng-cache`).

## Project files

- `docker-compose.yaml`: container setup (image, ports, volumes, env).
- `searxng/settings.yml`: SearxNG runtime settings.
- `.gitignore`: excludes env files, caches, logs, and local dev artifacts.

## Run it

```bash
docker compose up -d
```

Then open:

`http://127.0.0.1:4000`

## Stop it

```bash
docker compose down
```

## Notes

- This setup binds to localhost (`127.0.0.1`), so it is not publicly exposed.
- If you change `searxng/settings.yml`, restart the container to apply updates.
