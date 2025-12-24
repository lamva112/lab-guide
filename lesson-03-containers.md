# Bài 3: Docker Containers - Quản lý container

## 📖 Mục tiêu bài học

- Hiểu container lifecycle
- Tạo, chạy, dừng và xóa containers
- Quản lý containers với các options phổ biến
- Xem logs và debug containers

## 🎓 Lý thuyết

### Container Lifecycle

```
Created → Running → Paused → Stopped → Removed
```

1. **Created**: Container được tạo nhưng chưa chạy
2. **Running**: Container đang chạy
3. **Paused**: Container tạm dừng (giữ nguyên trạng thái)
4. **Stopped**: Container đã dừng
5. **Removed**: Container đã bị xóa

### Container vs Image

- **Image**: Template chỉ đọc
- **Container**: Instance có thể chạy của image (có thể ghi)

## 🔧 Lab 1: Tạo và chạy containers

### Bước 1: Chạy container cơ bản

```bash
# Chạy container ở foreground
docker run nginx:latest

# Chạy container ở background (detached)
docker run -d nginx:latest

# Chạy với tên cụ thể
docker run -d --name my-nginx nginx:latest
```

### Bước 2: Xem containers đang chạy

```bash
# Xem containers đang chạy
docker ps

# Xem tất cả containers
docker ps -a

# Xem với format tùy chỉnh
docker ps --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"
```

### Bước 3: Xem thông tin chi tiết container

```bash
# Inspect container
docker inspect my-nginx

# Xem chỉ một thông tin cụ thể
docker inspect -f '{{.NetworkSettings.IPAddress}}' my-nginx
```

## 🧪 Lab 2: Container options phổ biến

### Chạy container với port mapping

```bash
# Map port 8080 (host) -> 80 (container)
docker run -d -p 8080:80 --name web-server nginx:latest

# Map port với protocol
docker run -d -p 8080:80/tcp --name web-server nginx:latest

# Map nhiều ports
docker run -d -p 8080:80 -p 8443:443 --name web-server nginx:latest

# Map port tự động
docker run -d -P --name web-server nginx:latest
```

Kiểm tra:
```bash
# Xem port mapping
docker port web-server

# Truy cập trong browser
open http://localhost:8080
```

### Chạy container với environment variables

```bash
# Set một biến môi trường
docker run -d -e MYSQL_ROOT_PASSWORD=secret --name mysql-db mysql:latest

# Set nhiều biến môi trường
docker run -d \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=testdb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=pass \
  --name mysql-db mysql:latest

# Set từ file .env
docker run -d --env-file .env --name mysql-db mysql:latest
```

### Chạy container với volume

```bash
# Mount volume
docker run -d \
  -v /Users/buikhaclam/data:/data \
  --name data-container ubuntu:latest

# Hoặc sử dụng named volume (sẽ học ở bài 7)
docker run -d -v mydata:/data --name data-container ubuntu:latest
```

### Chạy container với resource limits

```bash
# Giới hạn memory
docker run -d --memory="512m" --name limited-container nginx:latest

# Giới hạn CPU
docker run -d --cpus="1.5" --name cpu-limited nginx:latest

# Giới hạn cả memory và CPU
docker run -d \
  --memory="512m" \
  --cpus="1.0" \
  --name resource-limited nginx:latest
```

## 🧪 Lab 3: Quản lý container lifecycle

### Dừng container

```bash
# Dừng container (graceful shutdown)
docker stop my-nginx

# Dừng với timeout (mặc định 10s)
docker stop -t 5 my-nginx

# Dừng nhiều containers
docker stop container1 container2 container3

# Force stop (kill ngay lập tức)
docker kill my-nginx
```

### Khởi động lại container

```bash
# Start container đã dừng
docker start my-nginx

# Restart container
docker restart my-nginx

# Start với interactive mode
docker start -i my-nginx
```

### Pause và Unpause

```bash
# Tạm dừng container (giữ nguyên trạng thái)
docker pause my-nginx

# Tiếp tục container
docker unpause my-nginx
```

### Xóa container

```bash
# Xóa container đã dừng
docker rm my-nginx

# Force xóa container đang chạy
docker rm -f my-nginx

# Xóa nhiều containers
docker rm container1 container2

# Xóa tất cả containers đã dừng
docker container prune
```

## 🧪 Lab 4: Tương tác với container

### Chạy container interactive

```bash
# Chạy container với bash
docker run -it ubuntu:latest /bin/bash

# Chạy container với sh (cho alpine)
docker run -it alpine:latest /bin/sh
```

### Exec vào container đang chạy

```bash
# Exec bash vào container
docker exec -it my-nginx /bin/bash

# Exec lệnh đơn
docker exec my-nginx ls -la /usr/share/nginx/html

# Exec với user cụ thể
docker exec -it --user root my-nginx /bin/bash
```

### Copy files vào/ra container

```bash
# Copy file từ host vào container
docker cp /path/to/file.txt my-nginx:/tmp/

# Copy file từ container ra host
docker cp my-nginx:/etc/nginx/nginx.conf ./nginx.conf

# Copy thư mục
docker cp ./html my-nginx:/usr/share/nginx/
```

## 🧪 Lab 5: Xem logs và debug

### Xem logs

```bash
# Xem logs của container
docker logs my-nginx

# Follow logs (giống tail -f)
docker logs -f my-nginx

# Xem logs với timestamp
docker logs -t my-nginx

# Xem logs từ thời điểm cụ thể
docker logs --since 2024-01-01T00:00:00 my-nginx

# Xem 100 dòng cuối
docker logs --tail 100 my-nginx
```

### Xem stats (resource usage)

```bash
# Xem stats real-time
docker stats

# Xem stats của container cụ thể
docker stats my-nginx

# Xem stats không refresh
docker stats --no-stream
```

### Top processes trong container

```bash
# Xem processes đang chạy
docker top my-nginx

# Xem với format cụ thể
docker top my-nginx -o pid,user,cmd
```

## 🧪 Lab 6: Container networking cơ bản

### Xem network của container

```bash
# Xem network settings
docker inspect my-nginx | grep -A 20 NetworkSettings

# Xem IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-nginx
```

### Kết nối containers trong cùng network

```bash
# Tạo network
docker network create my-network

# Chạy containers trong cùng network
docker run -d --name web1 --network my-network nginx:latest
docker run -d --name web2 --network my-network nginx:latest

# Containers có thể giao tiếp qua tên
docker exec web1 ping web2
```

## 📝 Bài tập thực hành

1. **Tạo web server với custom port**:
   ```bash
   # Chạy nginx trên port 3000
   docker run -d -p 3000:80 --name my-web nginx:latest
   
   # Truy cập http://localhost:3000
   # Xem logs
   docker logs my-web
   ```

2. **Tạo database container**:
   ```bash
   # Chạy MySQL với password
   docker run -d \
     --name mysql-db \
     -e MYSQL_ROOT_PASSWORD=mysecretpassword \
     -e MYSQL_DATABASE=testdb \
     -p 3306:3306 \
     mysql:8.0
   
   # Kiểm tra logs để xem khi nào sẵn sàng
   docker logs -f mysql-db
   ```

3. **Tương tác với container**:
   ```bash
   # Tạo container Ubuntu
   docker run -d --name ubuntu-test ubuntu:latest sleep infinity
   
   # Exec vào container
   docker exec -it ubuntu-test /bin/bash
   
   # Trong container: tạo file, cài đặt package
   echo "Hello" > /tmp/test.txt
   apt-get update && apt-get install -y curl
   
   # Thoát và copy file ra
   exit
   docker cp ubuntu-test:/tmp/test.txt ./
   ```

4. **Quản lý nhiều containers**:
   ```bash
   # Tạo 3 containers
   docker run -d --name app1 nginx:latest
   docker run -d --name app2 nginx:latest
   docker run -d --name app3 nginx:latest
   
   # Dừng tất cả
   docker stop app1 app2 app3
   
   # Xóa tất cả
   docker rm app1 app2 app3
   ```

## ✅ Kiểm tra kiến thức

1. Sự khác biệt giữa `docker stop` và `docker kill`?
2. Khi nào sử dụng `-d` flag?
3. Làm thế nào để map port từ container ra host?
4. `docker exec` và `docker run` khác nhau như thế nào?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Tạo và chạy containers với các options
- ✅ Quản lý container lifecycle (start, stop, restart, pause)
- ✅ Tương tác với containers (exec, copy)
- ✅ Xem logs và debug containers
- ✅ Networking cơ bản

## ➡️ Bài tiếp theo

Chuyển sang [Bài 4: Dockerfile - Tạo image tùy chỉnh](./lesson-04-dockerfile.md)

