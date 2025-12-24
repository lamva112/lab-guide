# Bài 5: Docker Compose - Quản lý multi-container

## 📖 Mục tiêu bài học

- Hiểu Docker Compose và use cases
- Viết docker-compose.yml
- Quản lý multi-container applications
- Sử dụng environment variables và volumes trong Compose

## 🎓 Lý thuyết

### Docker Compose là gì?

Docker Compose là tool để định nghĩa và chạy multi-container Docker applications. Sử dụng file YAML để cấu hình services, networks, và volumes.

### Khi nào sử dụng Docker Compose?

- ✅ Ứng dụng có nhiều services (web, database, cache...)
- ✅ Development environment
- ✅ Testing environments
- ✅ CI/CD pipelines

### docker-compose.yml structure

```yaml
version: '3.8'
services:
  service-name:
    image: ...
    ports: ...
    environment: ...
volumes:
  ...
networks:
  ...
```

## 🔧 Lab 1: Docker Compose cơ bản

### Tạo ứng dụng đơn giản

Tạo thư mục:

```bash
mkdir docker-compose-lab
cd docker-compose-lab
```

Tạo `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    container_name: my-nginx
    restart: unless-stopped
```

### Chạy với Docker Compose

```bash
# Start services
docker compose up

# Start ở background
docker compose up -d

# Xem logs
docker compose logs

# Xem logs của service cụ thể
docker compose logs web

# Follow logs
docker compose logs -f web
```

### Quản lý services

```bash
# Stop services
docker compose stop

# Start services
docker compose start

# Restart services
docker compose restart

# Stop và xóa containers
docker compose down

# Stop, xóa containers và volumes
docker compose down -v
```

## 🧪 Lab 2: Multi-service application

Tạo ứng dụng web + database:

`docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    depends_on:
      - db
    environment:
      - DB_HOST=db
    networks:
      - app-network

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
      MYSQL_USER: user
      MYSQL_PASSWORD: password
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - app-network
    ports:
      - "3306:3306"

volumes:
  db-data:

networks:
  app-network:
    driver: bridge
```

Chạy:

```bash
docker compose up -d

# Kiểm tra services
docker compose ps

# Kiểm tra logs
docker compose logs
```

## 🧪 Lab 3: Build image trong Compose

Tạo ứng dụng với custom image:

Cấu trúc:
```
.
├── docker-compose.yml
├── web/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
```

`web/Dockerfile`:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

`web/app.py`:
```python
from flask import Flask
import os
import mysql.connector

app = Flask(__name__)

@app.route('/')
def hello():
    db_host = os.getenv('DB_HOST', 'localhost')
    return f'Hello from Docker Compose! DB Host: {db_host}'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

`docker-compose.yml`:
```yaml
version: '3.8'

services:
  web:
    build:
      context: ./web
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    environment:
      - DB_HOST=db
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - app-network

volumes:
  db-data:

networks:
  app-network:
```

Build và chạy:

```bash
# Build và start
docker compose up --build

# Hoặc build riêng
docker compose build
docker compose up -d
```

## 🧪 Lab 4: Environment variables

### Sử dụng .env file

Tạo `.env`:

```
DB_PASSWORD=mysecretpassword
DB_USER=myuser
DB_NAME=mydb
```

`docker-compose.yml`:

```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:
```

### Environment file riêng

`docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    env_file:
      - ./config/web.env
      - ./config/common.env
```

## 🧪 Lab 5: Volumes và bind mounts

`docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      # Named volume
      - web-data:/usr/share/nginx/html
      # Bind mount
      - ./html:/usr/share/nginx/html:ro
      # Anonymous volume
      - /tmp

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db-data:/var/lib/mysql
      - ./backup:/backup

volumes:
  web-data:
  db-data:
```

## 🧪 Lab 6: Networks trong Compose

`docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    networks:
      - frontend
      - backend

  api:
    image: node:18-alpine
    networks:
      - backend

  db:
    image: mysql:8.0
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```

## 🧪 Lab 7: Healthcheck và depends_on

`docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
```

## 🧪 Lab 8: Override files

`docker-compose.yml` (production):
```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
```

`docker-compose.override.yml` (development, tự động load):
```yaml
version: '3.8'

services:
  web:
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
```

`docker-compose.prod.yml` (production override):
```yaml
version: '3.8'

services:
  web:
    restart: always
    deploy:
      replicas: 3
```

Sử dụng:

```bash
# Development (tự động load override)
docker compose up

# Production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up
```

## 📝 Bài tập thực hành

1. **Tạo LAMP stack**:
   ```yaml
   services:
     web:
       image: php:8.1-apache
       ports:
         - "8080:80"
       volumes:
         - ./src:/var/www/html
     db:
       image: mysql:8.0
       environment:
         MYSQL_ROOT_PASSWORD: rootpass
         MYSQL_DATABASE: mydb
   ```

2. **Tạo WordPress với MySQL**:
   - WordPress service
   - MySQL service
   - Shared network
   - Persistent volumes

3. **Tạo ứng dụng Node.js + Redis**:
   - Node.js app
   - Redis cache
   - Environment variables
   - Healthchecks

4. **Multi-environment setup**:
   - docker-compose.yml (base)
   - docker-compose.dev.yml
   - docker-compose.prod.yml

## ✅ Best Practices

1. ✅ **Version pinning**: Sử dụng specific image tags
2. ✅ **Environment variables**: Không hardcode secrets
3. ✅ **Healthchecks**: Đảm bảo services sẵn sàng
4. ✅ **Networks**: Tách biệt networks cho security
5. ✅ **Volumes**: Persistent data với named volumes
6. ✅ **Restart policies**: `unless-stopped` hoặc `always`
7. ✅ **Resource limits**: Giới hạn memory và CPU

## ✅ Kiểm tra kiến thức

1. Sự khác biệt giữa `depends_on` và healthcheck?
2. Khi nào sử dụng bind mount vs named volume?
3. Làm thế nào để override cấu hình cho môi trường khác nhau?
4. `docker compose up` và `docker compose up -d` khác nhau như thế nào?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Viết docker-compose.yml
- ✅ Quản lý multi-service applications
- ✅ Sử dụng volumes và networks
- ✅ Environment variables và .env files
- ✅ Healthchecks và dependencies
- ✅ Override files cho multi-environment

## ➡️ Bài tiếp theo

Chuyển sang [Bài 6: Docker Networks - Mạng trong Docker](./lesson-06-networks.md)

