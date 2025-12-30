# Preview Test App

A simple React app for testing Kratos preview deployments.

## Port Configuration

- **Port**: 8080
- **Health Endpoint**: `/health`

## Development

```bash
npm install
npm run dev
```

## Docker Build

```bash
docker build -t preview-test-app .
docker run -p 8080:8080 preview-test-app
```
