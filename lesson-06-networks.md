# Bài 6: Docker Networks - Mạng trong Docker

## 📖 Mục tiêu bài học

- Hiểu các loại Docker networks
- Tạo và quản lý networks
- Kết nối containers qua networks
- Sử dụng custom networks

## 🎓 Lý thuyết

### Docker Network Types

1. **Bridge**: Default network cho containers (isolated)
2. **Host**: Sử dụng network của host
3. **None**: Không có network
4. **Overlay**: Multi-host networking (Swarm)
5. **Macvlan**: Gán MAC address cho container

### Default Networks

Khi cài Docker, có 3 networks mặc định:
- `bridge`: Default bridge network
- `host`: Host network
- `none`: No networking

## 🔧 Lab 1: Xem và quản lý networks

### Xem danh sách networks

```bash
# Xem tất cả networks
docker network ls

# Xem chi tiết network
docker network inspect bridge

# Xem containers trong network
docker network inspect bridge | grep -A 10 Containers
```

### Tạo network

```bash
# Tạo bridge network
docker network create my-network

# Tạo network với driver cụ thể
docker network create --driver bridge my-bridge-network

# Tạo network với subnet
docker network create --subnet=172.20.0.0/16 my-network

# Tạo network với gateway
docker network create --subnet=172.20.0.0/16 --gateway=172.20.0.1 my-network
```

### Xóa network

```bash
# Xóa network (phải không có containers)
docker network rm my-network

# Force xóa (disconnect containers trước)
docker network rm -f my-network

# Xóa tất cả networks không sử dụng
docker network prune
```

## 🧪 Lab 2: Kết nối containers với network

### Tạo và kết nối containers

```bash
# Tạo network
docker network create app-network

# Chạy container với network
docker run -d --name web1 --network app-network nginx:latest

# Kết nối container hiện có vào network
docker network connect app-network web1

# Kết nối nhiều containers
docker run -d --name web2 --network app-network nginx:latest
docker run -d --name web3 --network app-network nginx:latest
```

### Kiểm tra kết nối

```bash
# Ping giữa các containers
docker exec web1 ping web2

# Xem IP addresses
docker network inspect app-network

# Exec và kiểm tra network
docker exec web1 ip addr show
docker exec web1 cat /etc/hosts
```

## 🧪 Lab 3: Custom network với DNS

### Tạo network và containers

```bash
# Tạo network
docker network create --driver bridge my-app-network

# Chạy containers với tên
docker run -d --name web-server --network my-app-network nginx:latest
docker run -d --name db-server --network my-app-network mysql:8.0 \
  -e MYSQL_ROOT_PASSWORD=secret

# Containers có thể giao tiếp qua tên
docker exec web-server ping db-server
```

### Custom DNS names

```bash
# Tạo network với custom DNS
docker network create --driver bridge \
  --opt com.docker.network.bridge.name=my-bridge \
  my-network

# Chạy container với alias
docker run -d --name web \
  --network my-network \
  --network-alias www.example.com \
  nginx:latest
```

## 🧪 Lab 4: Isolated networks

### Tạo networks riêng biệt

```bash
# Tạo 2 networks riêng biệt
docker network create frontend-network
docker network create backend-network

# Chạy containers trong networks khác nhau
docker run -d --name frontend --network frontend-network nginx:latest
docker run -d --name backend --network backend-network node:18-alpine

# Containers không thể giao tiếp
docker exec frontend ping backend  # Sẽ fail
```

### Kết nối container vào nhiều networks

```bash
# Container có thể ở nhiều networks
docker run -d --name gateway \
  --network frontend-network \
  nginx:latest

# Kết nối vào network thứ 2
docker network connect backend-network gateway

# Bây giờ gateway có thể giao tiếp với cả 2 networks
docker network inspect frontend-network
docker network inspect backend-network
```

## 🧪 Lab 5: Host và None networks

### Host network

```bash
# Chạy container với host network
docker run -d --name web-host --network host nginx:latest

# Container sử dụng network của host trực tiếp
# Port mapping không cần thiết
curl http://localhost
```

### None network

```bash
# Chạy container không có network
docker run -d --name isolated --network none alpine:latest sleep 3600

# Kiểm tra - không có network interfaces
docker exec isolated ip addr show
```

## 🧪 Lab 6: Network trong Docker Compose

Tạo `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    networks:
      - frontend

  api:
    image: node:18-alpine
    networks:
      - frontend
      - backend

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```

Chạy:

```bash
docker compose up -d

# Kiểm tra networks
docker network ls

# Containers trong cùng network có thể giao tiếp
docker exec docker-compose-lab-web-1 ping docker-compose-lab-api-1
```

## 🧪 Lab 7: External networks

### Sử dụng network có sẵn

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    networks:
      - existing-network

networks:
  existing-network:
    external: true
    name: my-existing-network
```

Tạo network trước:

```bash
docker network create my-existing-network
docker compose up -d
```

## 📝 Bài tập thực hành

1. **Tạo multi-tier network**:
   ```bash
   # Tạo 3 networks: web, app, db
   docker network create web-tier
   docker network create app-tier
   docker network create db-tier
   
   # Chạy containers
   docker run -d --name nginx --network web-tier nginx:latest
   docker run -d --name app --network app-tier node:18-alpine
   docker run -d --name mysql --network db-tier mysql:8.0
   
   # Kết nối app vào cả web và db tier
   docker network connect web-tier app
   docker network connect db-tier app
   ```

2. **Network isolation**:
   - Tạo 2 networks riêng biệt
   - Chạy containers trong mỗi network
   - Verify chúng không thể giao tiếp
   - Tạo gateway container kết nối cả 2 networks

3. **Docker Compose với custom networks**:
   - Tạo compose file với 3 services
   - Mỗi service ở network khác nhau
   - Service trung gian kết nối nhiều networks

4. **Network troubleshooting**:
   ```bash
   # Kiểm tra network connectivity
   docker network inspect <network-name>
   
   # Test connectivity giữa containers
   docker exec <container> ping <other-container>
   
   # Xem network statistics
   docker stats
   ```

## ✅ Best Practices

1. ✅ **Custom networks**: Tạo networks riêng thay vì dùng default bridge
2. ✅ **Network isolation**: Tách biệt networks theo mục đích
3. ✅ **DNS names**: Sử dụng container names cho service discovery
4. ✅ **Network drivers**: Chọn driver phù hợp (bridge cho single host)
5. ✅ **Security**: Isolate sensitive services (database) trong network riêng

## ✅ Kiểm tra kiến thức

1. Sự khác biệt giữa bridge và host network?
2. Làm thế nào để containers trong networks khác nhau giao tiếp?
3. Tại sao nên tạo custom networks thay vì dùng default bridge?
4. Khi nào sử dụng host network?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Các loại Docker networks
- ✅ Tạo và quản lý networks
- ✅ Kết nối containers với networks
- ✅ Network isolation và security
- ✅ Networks trong Docker Compose

## ➡️ Bài tiếp theo

Chuyển sang [Bài 7: Docker Volumes - Quản lý dữ liệu](./lesson-07-volumes.md)

