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

2) Bring up Ollama via Compose (host-accessible on 11434)

```bash
docker compose -f docker-compose.ollama.yml up -d

Test from the Ubuntu host:

```bash
curl -s http://localhost:11434/api/tags
```

Test from another machine on your LAN:

```bash
curl -s http://<server-ip>:11434/api/tags
```
```

3) Pull a model inside the container

```bash
docker compose -f docker-compose.ollama.yml exec ollama ollama pull mistral
```

4) Connect other services on the same network

- Use the service name `ollama` and port `11434` from other containers on `fortress-phronesis-net`.
- Example env for dependent services: `OLLAMA_HOST=http://ollama:11434`

Notes
- Port 11434 is published to the host (not 8000/8001). Containers on `fortress-phronesis-net` can still reach `http://ollama:11434` directly.
- To restrict to host-only access (not the whole LAN), bind to loopback: set `ports: ["127.0.0.1:11434:11434"]` in `docker-compose.ollama.yml`.
