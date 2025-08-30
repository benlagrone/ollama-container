Ollama container for Ubuntu server that joins `fortress-phronesis-net` via Docker Compose and does not bind to host ports 8000/8001.

Requirements met:
- Joins existing network `fortress-phronesis-net`.
- No host port is published (accessible only inside the Docker network).
- Avoids use of host ports 8000 and 8001.

1) Ensure the Docker network exists

```bash
docker network inspect fortress-phronesis-net >/dev/null 2>&1 || \
  docker network create fortress-phronesis-net
```

2) Bring up Ollama via Compose (no host ports exposed)

```bash
docker compose -f docker-compose.ollama.yml up -d
```

3) Pull a model inside the container

```bash
docker compose -f docker-compose.ollama.yml exec ollama ollama pull mistral
```

4) Connect other services on the same network

- Use the service name `ollama` and port `11434` from other containers on `fortress-phronesis-net`.
- Example env for dependent services: `OLLAMA_HOST=http://ollama:11434`

Notes
- This setup does not publish any host ports, so it avoids conflicts with 8000/8001 and is only reachable by containers on `fortress-phronesis-net`.
- If you must expose to the host later, map a non-conflicting port explicitly (e.g., `- "11434:11434"`) in `docker-compose.ollama.yml`, but keep 8000/8001 unused.
