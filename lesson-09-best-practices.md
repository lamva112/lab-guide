# Bài 9: Best Practices và Optimization

## 📖 Mục tiêu bài học

- Áp dụng Docker best practices
- Tối ưu Dockerfile và images
- Security best practices
- Performance optimization
- Monitoring và logging

## 🎓 Lý thuyết

### Tại sao cần Best Practices?

- ✅ **Security**: Bảo mật ứng dụng và dữ liệu
- ✅ **Performance**: Tối ưu tốc độ và tài nguyên
- ✅ **Maintainability**: Dễ bảo trì và mở rộng
- ✅ **Reliability**: Ứng dụng chạy ổn định

## 🔧 Lab 1: Dockerfile Best Practices

### Sử dụng specific tags

❌ **Không nên**:
```dockerfile
FROM python:latest
FROM ubuntu:latest
```

✅ **Nên**:
```dockerfile
FROM python:3.11-slim
FROM ubuntu:22.04
```

### Minimize layers

❌ **Không nên**:
```dockerfile
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get install -y vim
```

✅ **Nên**:
```dockerfile
RUN apt-get update && \
    apt-get install -y \
    curl \
    git \
    vim && \
    rm -rf /var/lib/apt/lists/*
```

### Order matters - Leverage cache

❌ **Không nên**:
```dockerfile
COPY . .
RUN pip install -r requirements.txt
```

✅ **Nên**:
```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

### Use .dockerignore

Tạo `.dockerignore`:
```
node_modules
npm-debug.log
.git
.gitignore
.env
.nyc_output
coverage
.DS_Store
*.md
!README.md
.vscode
.idea
```

### Multi-stage builds

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./
EXPOSE 3000
USER node
CMD ["node", "dist/index.js"]
```

## 🧪 Lab 2: Security Best Practices

### Non-root user

```dockerfile
# Tạo user và sử dụng
RUN groupadd -r appuser && useradd -r -g appuser appuser
USER appuser
```

Hoặc với image có sẵn user:
```dockerfile
FROM node:18-alpine
USER node
WORKDIR /app
```

### Scan images cho vulnerabilities

```bash
# Sử dụng Docker Scout (built-in)
docker scout quickview your-image:latest

# Hoặc Snyk, Trivy
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image your-image:latest
```

### Minimize attack surface

```dockerfile
# Sử dụng distroless hoặc alpine
FROM gcr.io/distroless/nodejs18
# hoặc
FROM node:18-alpine
```

### Secrets management

❌ **Không nên** (hardcode secrets):
```dockerfile
ENV DB_PASSWORD=secret123
```

✅ **Nên** (sử dụng build args hoặc secrets):
```dockerfile
# Build time
ARG DB_PASSWORD
RUN echo $DB_PASSWORD

# Runtime (Docker Secrets hoặc env files)
ENV DB_PASSWORD_FILE=/run/secrets/db_password
```

### Limit capabilities

```yaml
# docker-compose.yml
services:
  app:
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
```

## 🧪 Lab 3: Image Size Optimization

### Sử dụng Alpine images

```dockerfile
# Thay vì
FROM python:3.11

# Sử dụng
FROM python:3.11-alpine
```

### Clean up trong cùng layer

```dockerfile
RUN apt-get update && \
    apt-get install -y \
    build-essential \
    && \
    # Build application
    make build && \
    # Clean up
    apt-get remove -y build-essential && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/*
```

### Remove unnecessary files

```dockerfile
# Xóa cache, temp files
RUN npm install && \
    npm cache clean --force && \
    rm -rf /tmp/* /var/tmp/*
```

### Use distroless images

```dockerfile
# Google distroless - minimal, secure
FROM gcr.io/distroless/nodejs18-debian11
COPY . .
CMD ["app.js"]
```

## 🧪 Lab 4: Performance Optimization

### Resource limits

```yaml
# docker-compose.yml
services:
  app:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
```

Hoặc với `docker run`:
```bash
docker run --memory="512m" --cpus="1.0" my-app
```

### Healthchecks

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
```

### Restart policies

```yaml
services:
  app:
    restart: unless-stopped
    # Hoặc: always, on-failure
```

### Logging configuration

```yaml
services:
  app:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

## 🧪 Lab 5: Development vs Production

### Development Dockerfile

`Dockerfile.dev`:
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]
```

### Production Dockerfile

`Dockerfile`:
```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./
EXPOSE 3000
USER node
CMD ["node", "dist/index.js"]
```

### docker-compose cho môi trường khác nhau

`docker-compose.dev.yml`:
```yaml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
```

`docker-compose.prod.yml`:
```yaml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: always
    environment:
      - NODE_ENV=production
```

## 🧪 Lab 6: Monitoring và Logging

### Structured logging

```python
import json
import logging

logging.basicConfig(
    format='{"time": "%(asctime)s", "level": "%(levelname)s", "message": "%(message)s"}',
    level=logging.INFO
)
```

### Docker stats

```bash
# Real-time stats
docker stats

# Stats của container cụ thể
docker stats my-container --no-stream

# Format output
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

### Healthcheck monitoring

```bash
# Xem health status
docker ps --format "table {{.Names}}\t{{.Status}}"

# Inspect health
docker inspect --format='{{.State.Health.Status}}' my-container
```

### Log aggregation

```yaml
# docker-compose.yml với logging driver
services:
  app:
    logging:
      driver: "fluentd"
      options:
        fluentd-address: localhost:24224
        tag: "app.logs"
```

## 🧪 Lab 7: CI/CD Integration

### GitHub Actions example

`.github/workflows/docker.yml`:
```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            your-username/my-app:latest
            your-username/my-app:${{ github.sha }}
```

### Build với cache

```yaml
- name: Build with cache
  uses: docker/build-push-action@v4
  with:
    context: .
    push: true
    tags: your-username/my-app:latest
    cache-from: type=registry,ref=your-username/my-app:buildcache
    cache-to: type=registry,ref=your-username/my-app:buildcache,mode=max
```

## 📝 Bài tập thực hành

1. **Tối ưu Dockerfile**:
   - Viết Dockerfile tối ưu cho ứng dụng của bạn
   - Giảm số layers
   - Giảm image size
   - Thêm healthcheck

2. **Security scan**:
   ```bash
   # Scan image
   docker scout quickview your-image:latest
   
   # Fix vulnerabilities
   # Update base image
   # Rebuild và scan lại
   ```

3. **Resource optimization**:
   - Test với resource limits
   - Monitor resource usage
   - Tối ưu dựa trên metrics

4. **Multi-environment setup**:
   - Tạo Dockerfile cho dev và prod
   - Tạo compose files cho từng môi trường
   - Test cả 2 môi trường

## ✅ Best Practices Checklist

### Dockerfile
- [ ] Sử dụng specific tags
- [ ] Minimize layers
- [ ] Leverage cache (order matters)
- [ ] Sử dụng .dockerignore
- [ ] Multi-stage builds khi cần
- [ ] Non-root user
- [ ] Healthcheck
- [ ] Clean up trong cùng layer

### Security
- [ ] Scan images cho vulnerabilities
- [ ] Không hardcode secrets
- [ ] Sử dụng minimal base images
- [ ] Non-root user
- [ ] Limit capabilities
- [ ] Keep images updated

### Performance
- [ ] Resource limits
- [ ] Logging configuration
- [ ] Restart policies
- [ ] Healthchecks
- [ ] Optimize image size

### Operations
- [ ] Structured logging
- [ ] Monitoring setup
- [ ] Backup strategy
- [ ] Documentation
- [ ] CI/CD integration

## ✅ Kiểm tra kiến thức

1. Tại sao nên sử dụng specific tags thay vì latest?
2. Làm thế nào để tối ưu Dockerfile cho caching?
3. Tại sao cần sử dụng non-root user?
4. Multi-stage builds có lợi ích gì?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Dockerfile best practices
- ✅ Security best practices
- ✅ Image size optimization
- ✅ Performance optimization
- ✅ Development vs Production
- ✅ Monitoring và logging
- ✅ CI/CD integration

## ➡️ Bài tiếp theo

Chuyển sang [Bài 10: Dự án thực tế - Xây dựng ứng dụng full-stack](./lesson-10-project.md)

