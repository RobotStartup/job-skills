---
name: devops
description: "Use this skill when working with Git workflows, Docker, CI/CD pipelines, cloud services (AWS/GCP/Azure), or Linux server administration. Trigger when the user mentions branching strategies, Dockerfiles, GitHub Actions, GitLab CI, deployment pipelines, cloud infrastructure, SSH, or Linux commands."
---

## When to Use
- Setting up Git branching strategies or resolving merge issues
- Writing or optimizing Dockerfiles and docker-compose configs
- Building CI/CD pipelines (GitHub Actions, GitLab CI)
- Provisioning or managing cloud resources (AWS, GCP, Azure)
- Linux server setup, SSH, or sysadmin tasks

## Core Concepts

### Git Branching Strategies
- **Trunk-based**: Short-lived feature branches off `main`, merge via PR, deploy from `main`. Best for CI/CD.
- **Git Flow**: `main` + `develop` + feature/release/hotfix branches. Better for versioned releases.
- **Ship/Show/Ask**: Ship (merge directly), Show (PR, merge immediately), Ask (PR, wait for review).

### Docker Layer Caching
- Order Dockerfile instructions from least to most frequently changing
- Copy dependency files before source code
- Use multi-stage builds to keep images small

## Patterns & Examples

### Dockerfile Best Practices

```dockerfile
# Multi-stage build — keeps final image small
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --production=false
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
RUN addgroup -S app && adduser -S app -G app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/index.js"]
```

```dockerfile
# Python equivalent
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY . .
RUN useradd -r app
USER app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### docker-compose for Local Dev

```yaml
services:
  app:
    build: .
    ports: ["3000:3000"]
    volumes: ["./src:/app/src"]       # hot reload
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/app
      REDIS_URL: redis://cache:6379
    depends_on:
      db: { condition: service_healthy }

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  cache:
    image: redis:7-alpine

volumes:
  pgdata:
```

### GitHub Actions — CI Pipeline

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: test, POSTGRES_DB: test }
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 10s
          --health-timeout 5s --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm test
        env:
          DATABASE_URL: postgres://postgres:test@localhost:5432/test

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

### GitLab CI Equivalent

```yaml
stages: [test, build, deploy]

test:
  stage: test
  image: node:20-alpine
  services:
    - postgres:16
  variables:
    DATABASE_URL: postgres://postgres:test@postgres:5432/test
    POSTGRES_PASSWORD: test
  script:
    - npm ci
    - npm run lint
    - npm test

build:
  stage: build
  image: docker:24
  services: [docker:24-dind]
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only: [main]
```

### AWS / GCP Core Services Cheat Sheet

| Need | AWS | GCP |
|---|---|---|
| Compute | EC2 / ECS / Lambda | Compute Engine / Cloud Run / Cloud Functions |
| Database | RDS / DynamoDB | Cloud SQL / Firestore |
| Object storage | S3 | Cloud Storage |
| CDN | CloudFront | Cloud CDN |
| DNS | Route 53 | Cloud DNS |
| Secrets | Secrets Manager | Secret Manager |
| Queue | SQS | Cloud Tasks / Pub/Sub |
| Container registry | ECR | Artifact Registry |
| Monitoring | CloudWatch | Cloud Monitoring |

## Common Mistakes
- Running containers as root — always create a non-root USER
- No `.dockerignore` — copying `node_modules`, `.git` into image
- `latest` tag in production — always use specific image SHA or version
- No health checks in Docker or CI service containers
- Secrets hardcoded in Dockerfiles or CI configs — use env vars / secret managers
- Not caching dependencies in CI (reinstalling every run)
- Giant Docker images — use Alpine base + multi-stage builds
- No branch protection on `main` — require PR reviews

## Quick Reference

```bash
# Git
git log --oneline --graph -20     # visual branch history
git rebase -i HEAD~3              # squash last 3 commits
git stash -u && git stash pop     # stash including untracked
git bisect start                  # binary search for bug commit
git cherry-pick <sha>             # apply specific commit

# Docker
docker build -t app .             # build image
docker compose up -d              # start services detached
docker compose logs -f app        # follow app logs
docker system prune -a            # reclaim disk space
docker exec -it <cid> sh          # shell into container
docker stats                      # live resource usage

# Linux essentials
curl -sf http://localhost:3000/health  # health check
ss -tlnp                          # listening ports
df -h                             # disk usage
htop                              # process monitor
journalctl -u myservice -f        # service logs
systemctl restart myservice       # restart service

# SSH
ssh-keygen -t ed25519             # generate key
ssh-copy-id user@host             # copy pubkey to server
ssh -L 5432:localhost:5432 user@host  # port forward
```
