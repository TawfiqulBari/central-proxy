# Central Reverse Proxy

This directory contains the central Caddy reverse proxy configuration for all applications running on this server.

## Overview

Caddy serves as the unified reverse proxy handling:
- SSL/TLS certificate management (automatic via Let's Encrypt)
- HTTP to HTTPS redirection
- Routing traffic to multiple applications
- HTTP/3 support

## Architecture

All applications connect to the shared `traefik-proxy` Docker network, and Caddy routes traffic based on domain names to the appropriate containers.

## Deployed Applications

### 1. Pocketgallery
- **Domain**: pocketgallery.tawfiqulbari.work
- **Containers**: gallery-web:3000, gallery-api:8000
- **Subdomains**:
  - minio.pocketgallery.tawfiqulbari.work (MinIO Console)
  - minio-api.pocketgallery.tawfiqulbari.work (MinIO API)

### 2. Tasklists
- **Domain**: tasklists.tawfiqulbari.work
- **Containers**: tasklists-5-web-1:3000, tasklists-5-api-1:8000

### 3. Dup-Checker
- **Domain**: dup-checker.tawfiqulbari.work
- **Container**: dup-checker-web:8080

### 4. NoteApp
- **Domain**: noteapp.tawfiqulbari.work
- **Containers**:
  - noteapp-01-ai-1:8000 (AI service at /ai/*)
  - noteapp-01-ocr-1:8001 (OCR service at /ocr/*)
  - noteapp-01-ws-1:1234 (WebSocket at /ws/*)
- **Subdomains**:
  - meilisearch.noteapp.tawfiqulbari.work (Meilisearch)
  - minio.noteapp.tawfiqulbari.work (MinIO Console)
  - minio-api.noteapp.tawfiqulbari.work (MinIO API)

### 5. Sales Pipeline
- **Domain**: sales.tawfiqulbari.work
- **Containers**: salesapp-frontend:80, salesapp-api:8000
- **Subdomains**:
  - vault.sales.tawfiqulbari.work (HashiCorp Vault)
  - prometheus.sales.tawfiqulbari.work (Prometheus Metrics)
  - grafana.sales.tawfiqulbari.work (Grafana Dashboards)
  - minio.sales.tawfiqulbari.work (MinIO Console)
  - minio-api.sales.tawfiqulbari.work (MinIO API)

## Port Allocation

- **80**: HTTP (redirects to HTTPS)
- **443**: HTTPS (HTTP/2 and HTTP/3)
- **443/udp**: HTTP/3
- **2019**: Caddy Admin API

## Management

### Starting/Stopping
```bash
cd /root/personal-projects/central-proxy
docker compose up -d      # Start Caddy
docker compose down       # Stop Caddy
docker compose logs -f    # View logs
```

### Configuration Changes
After modifying Caddyfile:
```bash
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

### Format Caddyfile
```bash
docker compose exec caddy caddy fmt --overwrite /etc/caddy/Caddyfile
```

### Certificate Management
Caddy automatically obtains and renews SSL certificates via Let's Encrypt. Certificates are stored in the `caddy_data` volume.

To view certificate status:
```bash
docker compose exec caddy caddy list-certificates
```

## SSL Certificate Email
**Email**: tawfiqulbari@gmail.com

## Network Configuration

All application containers must be connected to the `traefik-proxy` external Docker network:
```yaml
networks:
  - traefik-proxy
```

The `traefik-proxy` network must be defined as external:
```yaml
networks:
  traefik-proxy:
    external: true
```

## Security

- All HTTP traffic is automatically redirected to HTTPS
- SSL certificates are automatically obtained and renewed
- Only ports 80, 443 are exposed to the host
- All application ports (databases, caches) are internal only

## Migration History

**Migration Date**: November 15, 2025

**Previous Setup**:
- Nginx proxy for eve-online-app (decommissioned)
- Isolated Traefik in sales-pipeline-2 (migrated to central Caddy)
- Multiple applications configured for central Traefik (switched to Caddy)

**Changes Made**:
1. Decommissioned nginx-proxy and eve-online-app
2. Deployed central Caddy proxy
3. Secured noteapp-01 by removing exposed ports
4. Migrated sales-pipeline-2 from isolated Traefik to central Caddy
5. Updated all application routes to use correct container names and ports
6. Cleaned up unused Docker networks and volumes

## Troubleshooting

### Check Caddy health
```bash
docker compose ps
curl http://localhost:2019/config/
```

### Test domain routing
```bash
curl -sI -H "Host: sales.tawfiqulbari.work" http://localhost:80
```

### View Caddy config
```bash
docker compose exec caddy caddy config --adapter caddyfile --config /etc/caddy/Caddyfile
```

### Check certificate status
```bash
docker compose exec caddy caddy list-certificates
```

## Container Names Reference

For Caddyfile configuration, use these exact container names:

- **Pocketgallery**: gallery-web, gallery-api, gallery-minio
- **Tasklists**: tasklists-5-web-1, tasklists-5-api-1
- **Dup-Checker**: dup-checker-web
- **NoteApp**: noteapp-01-ai-1, noteapp-01-ocr-1, noteapp-01-ws-1, noteapp-01-meilisearch-1, noteapp-01-minio-1
- **Sales Pipeline**: salesapp-frontend, salesapp-api, salesapp-vault, salesapp-prometheus, salesapp-grafana, salesapp-minio
