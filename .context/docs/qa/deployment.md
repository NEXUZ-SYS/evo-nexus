---
slug: deployment
category: operations
generatedAt: 2026-04-10T00:09:05.343Z
relevantFiles:
  - Dockerfile
  - Dockerfile.dashboard
  - docker-compose.yml
  - site/Dockerfile
  - site/docker-compose.yml
  - .github/workflows/cli.yml
  - .github/workflows/dashboard.yml
  - .github/workflows/site.yml
  - dashboard/frontend/node_modules/@ungap/structured-clone/.github/workflows/node.js.yml
---

# How do I deploy this project?

## Deployment

### Docker

This project includes Docker configuration.

```bash
docker build -t app .
docker run -p 3000:3000 app
```

### CI/CD

CI/CD pipelines are configured for this project.
Check `.github/workflows/` or equivalent for pipeline configuration.