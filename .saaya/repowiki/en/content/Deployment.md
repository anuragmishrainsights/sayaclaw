```markdown
<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
</cite>

---

# Deployment Guide for Sayaclaw

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Build Process](#2-build-process)
3. [Deployment Options](#3-deployment-options)
4. [Scaling Strategies](#4-scaling-strategies)
5. [Monitoring and Logging](#5-monitoring-and-logging)
6. [CI/CD Pipeline Integration](#6-cicd-pipeline-integration)

---

## 1. Prerequisites

### Server Requirements
- **Node.js**: v18+ (ESM support required due to `"type": "module"` in `package.json`)
- **Bun**: v1.0+ (optional, for optimized runtime)
- **TypeScript**: v5+ (peer dependency)
- **Memory**: Minimum 2GB RAM (4GB+ recommended for production)
- **CPU**: 2+ cores (for concurrent AI SDK operations)
- **Storage**: 5GB+ free space (for dependencies and logs)

### Dependencies
Install system-level dependencies:
```bash
# Ubuntu/Debian
sudo apt-get update && sudo apt-get install -y git curl build-essential

# Alpine
apk add --no-cache git curl build-base
```

Install Node.js dependencies:
```bash
npm install -g typescript bun
npm install
```

### Environment Variables
Required for AI providers (configure via `.env`):
```env
GOOGLE_AI_API_KEY=your_key
OPENROUTER_API_KEY=your_key
FIRECRAWL_API_KEY=your_key
TELEGRAM_BOT_TOKEN=your_token  # If using Telegraf
```

**Section sources**: [package.json](file://package.json)

---

## 2. Build Process

### TypeScript Compilation
The project uses ESM (`"type": "module"`). Compile with:
```bash
tsc --outDir ./dist --rootDir ./src --module es2022 --target es2022
```

### Asset Optimization
For production:
1. **Minify dependencies**:
   ```bash
   npm install -g esbuild
   esbuild index.ts --minify --outfile=dist/index.js --format=esm --platform=node
   ```
2. **Tree-shake unused code** (if bundling):
   ```bash
   esbuild index.ts --bundle --tree-shaking=true --outfile=dist/bundle.js
   ```

### Docker Build Context
Example `Dockerfile`:
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build  # Assuming "build" script exists in package.json

# Stage 2: Runtime
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package.json .
ENV NODE_ENV=production
CMD ["node", "dist/index.js"]
```

**Section sources**: [package.json](file://package.json)

---

## 3. Deployment Options

### Option 1: Docker (Recommended)
1. Build the image:
   ```bash
   docker build -t sayaclaw .
   ```
2. Run with environment variables:
   ```bash
   docker run -d \
     --name sayaclaw \
     -e GOOGLE_AI_API_KEY \
     -e OPENROUTER_API_KEY \
     -p 3000:3000 \
     sayaclaw
   ```

### Option 2: Cloud Providers
#### AWS ECS
- Use the Docker image with Fargate (serverless).
- Configure task definitions with required environment variables.

#### Google Cloud Run
```bash
gcloud run deploy sayaclaw \
  --image gcr.io/PROJECT-ID/sayaclaw \
  --set-env-vars "GOOGLE_AI_API_KEY=xxx" \
  --platform managed \
  --region us-central1
```

#### Bare Metal
1. Install dependencies as in [Prerequisites](#1-prerequisites).
2. Use PM2 for process management:
   ```bash
   npm install -g pm2
   pm2 start index.ts --name sayaclaw --interpreter bun
   ```

### Deployment Diagram
```mermaid
graph TB
    A[Source Code] --> B[Build Process]
    B --> C{Docker Image}
    C --> D[Cloud Provider]
    C --> E[Bare Metal]
    D --> F[ECS/Fargate]
    D --> G[Cloud Run]
    E --> H[PM2/Systemd]
```

**Section sources**: [package.json](file://package.json)

---

## 4. Scaling Strategies

### Horizontal Scaling
- **Stateless Design**: The app uses external AI APIs (no local state).
- **Load Balancing**: Deploy multiple instances behind NGINX:
  ```nginx
  upstream sayaclaw {
    server localhost:3000;
    server localhost:3001;
  }
  server {
    listen 80;
    location / {
      proxy_pass http://sayaclaw;
    }
  }
  ```
- **Auto-scaling**: Configure Kubernetes HPA or cloud provider auto-scaling based on CPU/memory.

### Vertical Scaling
- Increase Node.js memory limit:
  ```bash
  node --max-old-space-size=4096 dist/index.js
  ```
- Use Bun for better performance:
  ```bash
  bun run index.ts
  ```

### Scaling Considerations
- **Rate Limits**: Monitor AI provider rate limits (e.g., Google AI SDK).
- **Connection Pooling**: For `telegraf` (Telegram Bot), use:
  ```typescript
  const bot = new Telegraf(process.env.TELEGRAM_BOT_TOKEN, {
    telegram: { agent: new https.Agent({ keepAlive: true }) }
  });
  ```

**Section sources**: [package.json](file://package.json)

---

## 5. Monitoring and Logging

### Logging
1. **Structured Logging**:
   ```typescript
   import { logger } from '@clack/core';
   logger.info('AI request started', { provider: 'google', userId: 123 });
   ```
2. **Log Rotation**:
   ```bash
   npm install -g pino-rotating
   ```

### Monitoring
1. **Prometheus + Grafana**:
   - Instrument with `prom-client`:
     ```typescript
     import { collectDefaultMetrics, Registry } from 'prom-client';
     collectDefaultMetrics({ register: new Registry() });
     ```
   - Expose `/metrics` endpoint.

2. **Cloud Provider Tools**:
   - AWS CloudWatch
   - Google Cloud Operations

### Alerting
Example alert rule (Prometheus):
```yaml
- alert: HighErrorRate
  expr: rate(http_requests_total{status=~"5.."}[1m]) > 0.1
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "High error rate on {{ $labels.instance }}"
```

**Section sources**: [package.json](file://package.json)

---

## 6. CI/CD Pipeline Integration

### GitHub Actions Example
```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
      - run: docker build -t sayaclaw .
      - run: docker push your-registry/sayaclaw

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: |
          ssh user@server "docker pull your-registry/sayaclaw && docker stop sayaclaw || true && docker rm sayaclaw || true"
          ssh user@server "docker run -d --name sayaclaw -e GOOGLE_AI_API_KEY=${{ secrets.GOOGLE_AI_API_KEY }} sayaclaw"
```

### GitLab CI
```yaml
stages:
  - build
  - deploy

build:
  stage: build
  image: node:20
  script:
    - npm ci
    - npm run build
    - docker build -t sayaclaw .
  artifacts:
    paths:
      - dist/

deploy:
  stage: deploy
  image: docker:latest
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker push $CI_REGISTRY_IMAGE
    - kubectl rollout restart deployment/sayaclaw
```

### CI/CD Diagram
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as GitHub/GitLab
    participant CI as CI Server
    participant Reg as Container Registry
    participant Prod as Production

    Dev->>Git: Push to main
    Git->>CI: Trigger pipeline
    CI->>CI: Install dependencies
    CI->>CI: Build & Test
    CI->>Reg: Push Docker image
    CI->>Prod: Deploy (rolling update)
    Prod->>CI: Health check
```

**Section sources**: [package.json](file://package.json)
```