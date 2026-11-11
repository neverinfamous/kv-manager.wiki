# Docker Deployment

This guide provides instructions for deploying KV Manager using Docker, Docker Compose, or Kubernetes.

## Quick Start

Pull and run the latest image:

```bash
docker pull writenotenow/kv-manager:latest

docker run -d \
  -p 8787:8787 \
  -e ACCOUNT_ID=your_cloudflare_account_id \
  -e API_KEY=your_cloudflare_api_token \
  -e TEAM_DOMAIN=https://yourteam.cloudflareaccess.com \
  -e POLICY_AUD=your_cloudflare_access_aud_tag \
  --name kv-manager \
  writenotenow/kv-manager:latest
```

Access at: http://localhost:8787

## Prerequisites

### Required

- Docker 20.10+ or Podman
- Cloudflare Account with:
  - Account ID
  - API Token (with KV Edit and D1 Edit permissions)
  - Cloudflare Access configured
  - D1 database created and initialized

### Optional

- Docker Compose 2.0+ (for compose deployments)
- Kubernetes 1.20+ (for k8s deployments)

## Environment Variables

### Required Variables

| Variable      | Description                   | Example                                 |
| ------------- | ----------------------------- | --------------------------------------- |
| `ACCOUNT_ID`  | Cloudflare Account ID         | `a1b2c3d4e5f6...`                       |
| `API_KEY`     | Cloudflare API Token          | `abc123...`                             |
| `TEAM_DOMAIN` | Cloudflare Access team domain | `https://yourteam.cloudflareaccess.com` |
| `POLICY_AUD`  | Cloudflare Access AUD tag     | `abc123def456...`                       |

### Optional Variables

| Variable          | Description                                                        | Default           |
| ----------------- | ------------------------------------------------------------------ | ----------------- |
| `ALLOWED_ORIGINS` | Comma-separated list of additional trusted origins for CORS / CSRF | Same-origin only  |
| `PORT`            | Application port                                                   | `8787`            |
| `NODE_ENV`        | Node environment                                                   | `production`      |
| `LOG_LEVEL`       | Logging level                                                      | `info`            |

## Setup D1 Database

Before running the container, you must create and initialize the D1 database.

### 1. Login to Wrangler

```bash
npx wrangler login
```

### 2. Create D1 Database

```bash
npx wrangler d1 create kv-manager-metadata
```

Copy the `database_id` from the output.

### 3. Initialize Schema

Clone the repository to get schema.sql:

```bash
git clone https://github.com/neverinfamous/kv-manager.git
cd kv-manager
```

**For new installations:**

```bash
npx wrangler d1 execute kv-manager-metadata --remote --file=worker/schema.sql
```

**For existing installations (upgrading):**

```bash
npx wrangler d1 execute kv-manager-metadata --remote --file=worker/migrations/apply_all_migrations.sql
```

See **[[Migration Guide]]** for detailed migration instructions.

## Docker Run

### Basic Deployment

```bash
docker run -d \
  -p 8787:8787 \
  -e ACCOUNT_ID=your_account_id \
  -e API_KEY=your_api_token \
  -e TEAM_DOMAIN=https://yourteam.cloudflareaccess.com \
  -e POLICY_AUD=your_aud_tag \
  --name kv-manager \
  --restart unless-stopped \
  writenotenow/kv-manager:latest
```

### With Custom Port

```bash
docker run -d \
  -p 3000:8787 \
  -e ACCOUNT_ID=your_account_id \
  -e API_KEY=your_api_token \
  -e TEAM_DOMAIN=https://yourteam.cloudflareaccess.com \
  -e POLICY_AUD=your_aud_tag \
  --name kv-manager \
  writenotenow/kv-manager:latest
```

### With Debug Logging

```bash
docker run -d \
  -p 8787:8787 \
  -e LOG_LEVEL=debug \
  -e ACCOUNT_ID=your_account_id \
  -e API_KEY=your_api_token \
  -e TEAM_DOMAIN=https://yourteam.cloudflareaccess.com \
  -e POLICY_AUD=your_aud_tag \
  --name kv-manager \
  writenotenow/kv-manager:latest
```

## Docker Compose

### Basic Configuration

Create `docker-compose.yml`:

```yaml
services:
  kv-manager:
    image: writenotenow/kv-manager:latest
    container_name: kv-manager
    ports:
      - "8787:8787"
    environment:
      - ACCOUNT_ID=${ACCOUNT_ID}
      - API_KEY=${API_KEY}
      - TEAM_DOMAIN=${TEAM_DOMAIN}
      - POLICY_AUD=${POLICY_AUD}
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8787/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

Create `.env` file:

```env
ACCOUNT_ID=your_cloudflare_account_id
API_KEY=your_cloudflare_api_token
TEAM_DOMAIN=https://yourteam.cloudflareaccess.com
POLICY_AUD=your_cloudflare_access_aud_tag
```

Start:

```bash
docker compose up -d
```

### Production Configuration

```yaml
services:
  kv-manager:
    image: writenotenow/kv-manager:<version> # Replace with latest tag
    container_name: kv-manager
    ports:
      - "8787:8787"
    environment:
      - ACCOUNT_ID=${ACCOUNT_ID}
      - API_KEY=${API_KEY}
      - TEAM_DOMAIN=${TEAM_DOMAIN}
      - POLICY_AUD=${POLICY_AUD}
      - NODE_ENV=production
      - LOG_LEVEL=info
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8787/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    networks:
      - kv-network
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

networks:
  kv-network:
    driver: bridge
```

### Behind Reverse Proxy (Traefik)

```yaml
services:
  kv-manager:
    image: writenotenow/kv-manager:latest
    container_name: kv-manager
    expose:
      - "8787"
    environment:
      - ACCOUNT_ID=${ACCOUNT_ID}
      - API_KEY=${API_KEY}
      - TEAM_DOMAIN=${TEAM_DOMAIN}
      - POLICY_AUD=${POLICY_AUD}
    restart: unless-stopped
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.kv-manager.rule=Host(`kv.yourdomain.com`)"
      - "traefik.http.routers.kv-manager.entrypoints=websecure"
      - "traefik.http.routers.kv-manager.tls.certresolver=letsencrypt"
      - "traefik.http.services.kv-manager.loadbalancer.server.port=8787"
    networks:
      - traefik-network

networks:
  traefik-network:
    external: true
```

## Kubernetes

### Basic Deployment

Create `kv-manager-deployment.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: kv-manager-secrets
type: Opaque
stringData:
  account-id: "your_account_id"
  api-key: "your_api_token"
  team-domain: "https://yourteam.cloudflareaccess.com"
  policy-aud: "your_aud_tag"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kv-manager
  labels:
    app: kv-manager
spec:
  replicas: 2
  selector:
    matchLabels:
      app: kv-manager
  template:
    metadata:
      labels:
        app: kv-manager
    spec:
      containers:
        - name: kv-manager
          image: writenotenow/kv-manager:<version> # Replace with latest tag
          ports:
            - containerPort: 8787
          env:
            - name: ACCOUNT_ID
              valueFrom:
                secretKeyRef:
                  name: kv-manager-secrets
                  key: account-id
            - name: API_KEY
              valueFrom:
                secretKeyRef:
                  name: kv-manager-secrets
                  key: api-key
            - name: TEAM_DOMAIN
              valueFrom:
                secretKeyRef:
                  name: kv-manager-secrets
                  key: team-domain
            - name: POLICY_AUD
              valueFrom:
                secretKeyRef:
                  name: kv-manager-secrets
                  key: policy-aud
          livenessProbe:
            httpGet:
              path: /health
              port: 8787
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health
              port: 8787
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"
              cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: kv-manager
spec:
  selector:
    app: kv-manager
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8787
  type: LoadBalancer
```

Deploy:

```bash
kubectl apply -f kv-manager-deployment.yaml
```

## Reverse Proxy Examples

### Nginx

```nginx
server {
    listen 80;
    server_name kv.yourdomain.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name kv.yourdomain.com;

    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;

    location / {
        proxy_pass http://kv-manager:8787;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Caddy

```caddyfile
kv.yourdomain.com {
    reverse_proxy kv-manager:8787
}
```

## Health Checks

The container includes a health endpoint at `/health`:

```json
{
  "status": "ok",
  "version": "<current_version>",
  "uptime": 12345,
  "timestamp": "2025-11-22T12:00:00.000Z"
}
```

Use for:

- Docker health checks
- Load balancer probes
- Kubernetes liveness/readiness
- Monitoring systems

## Security Best Practices

### Use Secrets Management

**Docker Swarm:**

```bash
echo "your_account_id" | docker secret create kv_account_id -
docker service create \
  --name kv-manager \
  --secret kv_account_id \
  writenotenow/kv-manager:latest
```

**Kubernetes:**

```bash
kubectl create secret generic kv-manager-secrets \
  --from-literal=account-id='your_account_id' \
  --from-literal=api-key='your_api_token'
```

### Network Isolation

```yaml
services:
  kv-manager:
    image: writenotenow/kv-manager:latest
    networks:
      - backend # Internal only
    environment:
      - ACCOUNT_ID=${ACCOUNT_ID}
      # ...

  nginx:
    image: nginx:alpine
    ports:
      - "443:443"
    networks:
      - backend
      - frontend

networks:
  backend:
    internal: true
  frontend:
    driver: bridge
```

### Read-Only Filesystem

```bash
docker run -d \
  --read-only \
  --tmpfs /tmp \
  --tmpfs /app/tmp \
  -p 8787:8787 \
  -e ACCOUNT_ID=... \
  writenotenow/kv-manager:latest
```

## Scheduled Tasks

To enable scheduled threshold monitoring (which polls Cloudflare Analytics) and other background tasks in a Docker environment, trigger the internal scheduled endpoint using an external cron daemon.

Add a cron job to make an HTTP request to your KV Manager instance:

```bash
# Example: Run every hour
0 * * * * curl -s "http://localhost:8787/__scheduled?cron=0+*+*+*+*" > /dev/null
```

## Troubleshooting

See **[[Troubleshooting]]** for complete troubleshooting guide.

### Container Won't Start

Check logs:

```bash
docker logs kv-manager
```

Common issues:

- Missing environment variables
- Invalid API credentials
- Port already in use

### Authentication Failures

Verify:

- `TEAM_DOMAIN` includes `https://`
- `POLICY_AUD` is correct
- User is allowed in Access policy

Check logs:

```bash
docker logs kv-manager | grep -i "auth\|jwt"
```

### Networking Issues

Test connectivity:

```bash
curl http://localhost:8787/health
```

Check port mapping:

```bash
docker port kv-manager
```

## Monitoring

### View Logs

```bash
# Follow logs
docker logs -f kv-manager

# Last 100 lines
docker logs --tail 100 kv-manager

# Since 1 hour ago
docker logs --since 1h kv-manager
```

### Container Stats

```bash
docker stats kv-manager
```

## Updates

### Pull Latest Image

```bash
docker pull writenotenow/kv-manager:latest
```

### Restart Container

```bash
docker stop kv-manager
docker rm kv-manager
docker run -d [same options] writenotenow/kv-manager:latest
```

### Using Docker Compose

```bash
docker compose pull
docker compose up -d
```

## Available Tags

| Tag          | Description                                   |
| ------------ | --------------------------------------------- |
| `latest`     | Latest stable release                         |
| `<version>`  | Specific version (recommended for production) |
| `sha-XXXXXX` | Commit SHA for reproducible builds            |

## Next Steps

- **[[Production Deployment]]** - Deploy to Cloudflare Workers
- **[[Security Best Practices]]** - Harden your deployment
- **[[Troubleshooting]]** - Common issues
- **[[User Guide]]** - Learn how to use KV Manager
