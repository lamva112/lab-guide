# Bài 4: Dockerfile - Tạo image tùy chỉnh

## 📖 Mục tiêu bài học

- Hiểu Dockerfile và các instructions
- Viết Dockerfile cho ứng dụng
- Build image từ Dockerfile
- Tối ưu Dockerfile với best practices

## 🎓 Lý thuyết

### Dockerfile là gì?

Dockerfile là file text chứa các instructions để build Docker image. Mỗi instruction tạo một layer mới trong image.

### Các instructions phổ biến

- `FROM`: Base image
- `RUN`: Chạy lệnh trong quá trình build
- `COPY`/`ADD`: Copy files vào image
- `WORKDIR`: Set working directory
- `EXPOSE`: Khai báo port
- `ENV`: Set environment variables
- `CMD`/`ENTRYPOINT`: Lệnh chạy khi container start
- `USER`: Set user chạy container
- `VOLUME`: Khai báo volume

## 🔧 Lab 1: Dockerfile cơ bản

### Tạo ứng dụng đơn giản

Tạo thư mục và file:

```bash
mkdir dockerfile-lab
cd dockerfile-lab
```

Tạo file `app.py`:

```python
#!/usr/bin/env python3
from flask import Flask
import os

app = Flask(__name__)

@app.route('/')
def hello():
    name = os.getenv('NAME', 'Docker')
    return f'Hello, {name}! Welcome to Docker!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Tạo file `requirements.txt`:

```
Flask==3.0.0
```

### Viết Dockerfile đầu tiên

Tạo file `Dockerfile`:

```dockerfile
# Base image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Copy requirements và install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY app.py .

# Expose port
EXPOSE 5000

# Set environment variable
ENV NAME=Docker

# Run application
CMD ["python", "app.py"]
```

### Build image

```bash
# Build image
docker build -t my-flask-app:latest .

# Build với tag cụ thể
docker build -t my-flask-app:v1.0 .

# Build với no cache
docker build --no-cache -t my-flask-app:latest .
```

### Chạy container

```bash
# Chạy container
docker run -d -p 5000:5000 --name flask-app my-flask-app:latest

# Kiểm tra
curl http://localhost:5000
# Hoặc mở browser: http://localhost:5000
```

## 🧪 Lab 2: Tối ưu Dockerfile

### Multi-stage build

Tạo `Dockerfile.optimized`:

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
CMD ["node", "dist/index.js"]
```

### Layer caching

Dockerfile tối ưu với caching:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Copy requirements trước (ít thay đổi)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy code sau (thay đổi thường xuyên)
COPY app.py .

EXPOSE 5000
ENV NAME=Docker

CMD ["python", "app.py"]
```

## 🧪 Lab 3: Dockerfile với Node.js

Tạo ứng dụng Node.js đơn giản:

`package.json`:
```json
{
  "name": "docker-node-app",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

`server.js`:
```javascript
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.json({ message: 'Hello from Docker!', version: '1.0.0' });
});

app.listen(port, '0.0.0.0', () => {
  console.log(`Server running on port ${port}`);
});
```

`Dockerfile`:
```dockerfile
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Set user (best practice)
USER node

# Run application
CMD ["npm", "start"]
```

Build và chạy:

```bash
docker build -t my-node-app:latest .
docker run -d -p 3000:3000 --name node-app my-node-app:latest
curl http://localhost:3000
```

## 🧪 Lab 4: .dockerignore

Tạo file `.dockerignore`:

```
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.nyc_output
coverage
.DS_Store
*.md
```

Giúp:
- Giảm build context size
- Tăng tốc độ build
- Bảo mật (không copy sensitive files)

## 🧪 Lab 5: Build arguments và environment variables

Dockerfile với build args:

```dockerfile
FROM python:3.11-slim

ARG APP_VERSION=1.0.0
ARG BUILD_DATE

LABEL version=$APP_VERSION
LABEL build-date=$BUILD_DATE

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

ENV APP_VERSION=$APP_VERSION
ENV FLASK_ENV=production

EXPOSE 5000

CMD ["python", "app.py"]
```

Build với arguments:

```bash
docker build \
  --build-arg APP_VERSION=2.0.0 \
  --build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ') \
  -t my-flask-app:v2.0 .
```

## 🧪 Lab 6: Healthcheck

Dockerfile với healthcheck:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# Healthcheck
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD python -c "import requests; requests.get('http://localhost:5000')" || exit 1

EXPOSE 5000

CMD ["python", "app.py"]
```

Kiểm tra health:

```bash
docker ps
# Xem cột STATUS, sẽ hiển thị (healthy) hoặc (unhealthy)
```

## 📝 Bài tập thực hành

1. **Tạo Dockerfile cho ứng dụng Python**:
   - Sử dụng Python 3.11-slim
   - Install dependencies từ requirements.txt
   - Expose port 8000
   - Set environment variable `ENV=production`

2. **Tối ưu Dockerfile**:
   - Sử dụng multi-stage build
   - Thêm .dockerignore
   - Sử dụng specific tags (không dùng `latest`)
   - Thêm healthcheck

3. **Build với nhiều tags**:
   ```bash
   docker build -t my-app:latest -t my-app:v1.0 -t my-app:1.0.0 .
   ```

4. **Tạo Dockerfile cho ứng dụng của bạn**:
   - Chọn một project hiện có
   - Viết Dockerfile
   - Build và test

## ✅ Best Practices

1. ✅ **Sử dụng specific tags**: `python:3.11-slim` thay vì `python:latest`
2. ✅ **Minimize layers**: Gộp các RUN commands
3. ✅ **Order matters**: Copy dependencies trước, code sau
4. ✅ **Use .dockerignore**: Giảm build context
5. ✅ **Multi-stage builds**: Giảm image size
6. ✅ **Non-root user**: Tăng bảo mật
7. ✅ **Healthcheck**: Monitor container health
8. ✅ **Cache dependencies**: Tận dụng layer caching

## ✅ Kiểm tra kiến thức

1. Tại sao nên copy requirements.txt trước khi copy code?
2. Multi-stage build có lợi ích gì?
3. Sự khác biệt giữa CMD và ENTRYPOINT?
4. .dockerignore quan trọng như thế nào?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Viết Dockerfile cơ bản
- ✅ Build image từ Dockerfile
- ✅ Tối ưu Dockerfile với best practices
- ✅ Sử dụng multi-stage builds
- ✅ Build arguments và environment variables

## ➡️ Bài tiếp theo

Chuyển sang [Bài 5: Docker Compose - Quản lý multi-container](./lesson-05-docker-compose.md)

