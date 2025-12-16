# SigNoz Community Edition Deployment Guide

This guide covers how to build and deploy the SigNoz Community Edition.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Building from Source](#building-from-source)
  - [Building the Go Binary](#building-the-go-binary)
  - [Building the Frontend](#building-the-frontend)
  - [Building the Docker Image](#building-the-docker-image)
- [Deployment Options](#deployment-options)
  - [Docker Compose Deployment](#docker-compose-deployment)
  - [Manual Deployment](#manual-deployment)
- [Configuration](#configuration)
- [Environment Variables](#environment-variables)

## Prerequisites

Before building or deploying SigNoz Community Edition, ensure you have:

- **Go** 1.21 or later
- **Node.js** 18.x or later
- **Yarn** 1.22 or later
- **Docker** 20.10 or later (for containerized deployment)
- **Docker Compose** v2.0 or later (for docker-compose deployment)
- **Make** (GNU Make)

## Building from Source

### Building the Go Binary

To build the Go binary for the community version:

```bash
# Build for your current platform
make go-build-community

# Build for a specific architecture
# For Linux AMD64:
OS=linux ARCH=amd64 make go-build-community-amd64

# For Linux ARM64:
OS=linux ARCH=arm64 make go-build-community-arm64
```

The built binary will be placed in `./target/<os>-<arch>/signoz-community`.

### Building the Frontend

To build the frontend:

```bash
make js-build
```

This will:
1. Install dependencies using `yarn install`
2. Build the production frontend assets in `frontend/build/`

### Building the Docker Image

To build the Docker image for the community version:

```bash
# Build for a specific architecture
# For ARM64:
OS=linux make go-build-community-arm64
make js-build
docker build -t signoz-community:latest \
    --build-arg TARGETARCH="arm64" \
    -f cmd/community/Dockerfile .

# For AMD64:
OS=linux make go-build-community-amd64
make js-build
docker build -t signoz-community:latest \
    --build-arg TARGETARCH="amd64" \
    -f cmd/community/Dockerfile .
```

Or use the Makefile target:

```bash
# Build Docker image (builds Go binary and frontend automatically)
make docker-build-community
```

## Deployment Options

### Docker Compose Deployment

The recommended way to deploy SigNoz Community Edition is using Docker Compose.

1. Navigate to the deploy directory:

```bash
cd deploy/docker
```

2. Set the SigNoz image version (optional, uses default if not set):

```bash
export VERSION=v0.104.0
```

3. Start SigNoz:

```bash
docker compose up -d
```

This will start the following services:
- **ClickHouse**: Time-series database for storing telemetry data
- **ZooKeeper**: Coordination service for ClickHouse
- **SigNoz**: The main application server
- **OTel Collector**: Receives and processes telemetry data
- **Schema Migrator**: Manages database migrations

4. Access SigNoz at `http://localhost:8080`

#### Using Your Custom-Built Image

To use your locally built image with docker-compose:

```bash
# Tag your local image
docker tag signoz-community:latest signoz/signoz-community:custom

# Set the version and run
VERSION=custom docker compose up -d
```

Or modify the `docker-compose.yaml` to point to your local image:

```yaml
signoz:
  image: signoz-community:latest
  # ... rest of configuration
```

### Manual Deployment

For manual deployment without Docker:

1. **Set up ClickHouse**: Install and configure ClickHouse with the configurations from `deploy/common/clickhouse/`

2. **Run the database migrations**:

```bash
# Using the schema-migrator
./signoz-schema-migrator sync --dsn=tcp://localhost:9000 --up=
```

3. **Start the SigNoz server**:

```bash
./signoz-community server \
    --config=/path/to/prometheus.yml
```

Required environment variables:
```bash
export SIGNOZ_ALERTMANAGER_PROVIDER=signoz
export SIGNOZ_TELEMETRYSTORE_CLICKHOUSE_DSN=tcp://localhost:9000
export SIGNOZ_SQLSTORE_SQLITE_PATH=/var/lib/signoz/signoz.db
export SIGNOZ_JWT_SECRET=your-secret-key
```

## Configuration

### Main Configuration File

The main configuration file is `prometheus.yml` (located at `deploy/common/signoz/prometheus.yml`). This file configures:

- Scrape configurations for metrics collection
- Alert rules
- Remote write configurations

### OTel Collector Configuration

The OpenTelemetry Collector is configured via `otel-collector-config.yaml`. Key sections include:

- **Receivers**: OTLP (gRPC on port 4317, HTTP on port 4318)
- **Processors**: Batch processing, span metrics
- **Exporters**: ClickHouse exporters for traces, metrics, and logs

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `SIGNOZ_ALERTMANAGER_PROVIDER` | Alert manager provider | `signoz` |
| `SIGNOZ_TELEMETRYSTORE_CLICKHOUSE_DSN` | ClickHouse connection string | `tcp://clickhouse:9000` |
| `SIGNOZ_SQLSTORE_SQLITE_PATH` | Path to SQLite database | `/var/lib/signoz/signoz.db` |
| `SIGNOZ_JWT_SECRET` | JWT secret for authentication | Required |
| `SIGNOZ_WEB_ENABLED` | Enable/disable web UI | `true` |
| `DASHBOARDS_PATH` | Path to dashboard configurations | `/root/config/dashboards` |
| `STORAGE` | Storage backend type | `clickhouse` |
| `TELEMETRY_ENABLED` | Enable telemetry | `true` |
| `DOT_METRICS_ENABLED` | Enable dot metrics format | `true` |

## Ports

| Service | Port | Description |
|---------|------|-------------|
| SigNoz | 8080 | Web UI and API |
| OTel Collector (gRPC) | 4317 | OTLP gRPC receiver |
| OTel Collector (HTTP) | 4318 | OTLP HTTP receiver |
| ClickHouse | 9000 | Native protocol |
| ClickHouse | 8123 | HTTP interface |

## Health Checks

SigNoz exposes a health endpoint at:

```
GET http://localhost:8080/api/v1/health
```

## Sending Data to SigNoz

Once deployed, configure your applications to send telemetry data to the OTel Collector:

- **OTLP gRPC**: `localhost:4317`
- **OTLP HTTP**: `localhost:4318`

Example for OpenTelemetry SDK configuration:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

## Troubleshooting

### Check Service Status

```bash
docker compose ps
docker compose logs signoz
docker compose logs otel-collector
```

### Common Issues

1. **ClickHouse not starting**: Ensure sufficient memory (minimum 4GB recommended)
2. **Schema migration fails**: Check ClickHouse connectivity
3. **Web UI not accessible**: Verify port 8080 is not in use

## Upgrading

To upgrade to a newer version:

```bash
# Pull latest images
docker compose pull

# Restart services
docker compose up -d
```

## Uninstalling

To completely remove SigNoz and all data:

```bash
docker compose down -v
```

**Warning**: This will delete all stored telemetry data.



