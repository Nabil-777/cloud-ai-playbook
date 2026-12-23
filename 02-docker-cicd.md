# 02 - Docker & CI/CD Cheat-Sheet

## Core Docker Commands
```bash
docker build -t app:v1 .
docker run --rm -p 8000:8000 --env-file .env app:v1
docker logs -f --tail 100 <container>
docker exec -it <container> sh
docker system prune -af
```

## Production Dockerfile Checklist
- [ ] Multi-stage build (builder stage -> slim/distroless runtime)
- [ ] Pin base image versions (avoid `:latest`)
- [ ] Run as non-root `USER`
- [ ] Order layers for cache (copy dependency manifests before source code)
- [ ] Add `HEALTHCHECK` and `.dockerignore`

## GitHub Actions Notes
- *(Add workflow patterns, caching, GHCR publishing, and Trivy scan snippets here)*
