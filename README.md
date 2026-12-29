# Portfolio V2

A responsive Angular portfolio application enhanced with Docker, Kubernetes, Jenkins, and CI/CD deployment patterns.

## Features

- Angular 17 standalone application
- Responsive portfolio sections
- Docker multi-stage build
- Kubernetes deployment configuration
- Jenkins pipeline for local deployment workflows
- Server-side rendering support

## Local Development

```bash
npm ci
npm start
```

Open `http://localhost:4200/`.

## Production Build

```bash
npm run build
```

Build artifacts are written to `dist/`.

## Docker

```bash
docker build -t portfolio-v2:local .
docker run --rm -p 8080:8080 portfolio-v2:local
```

## Testing

```bash
npm test
```

## Deployment

The repository includes Docker, Kubernetes, Jenkins, and workflow configuration examples. Review the files under `docker/`, `jenkins/`, and `.github/workflows/` before configuring a remote environment.
