# Bài 7: Docker Volumes - Quản lý dữ liệu

## 📖 Mục tiêu bài học

- Hiểu Docker volumes và bind mounts
- Tạo và quản lý volumes
- Persistent data với volumes
- Backup và restore data

## 🎓 Lý thuyết

### Types of Data Storage

1. **Volumes**: Managed by Docker, best practice
2. **Bind Mounts**: Mount từ host filesystem
3. **tmpfs mounts**: In-memory storage (Linux only)

### Volumes vs Bind Mounts

**Volumes**:
- ✅ Managed by Docker
- ✅ Portable (works on any OS)
- ✅ Better performance
- ✅ Isolated from host

**Bind Mounts**:
- ✅ Direct access to host files
- ✅ Development friendly
- ⚠️ Platform dependent
- ⚠️ Less secure

## 🔧 Lab 1: Tạo và quản lý volumes

### Xem danh sách volumes

```bash
# Xem tất cả volumes
docker volume ls

# Xem chi tiết volume
docker volume inspect <volume-name>

# Xem volumes không sử dụng
docker volume ls -f dangling=true
```

### Tạo volume

```bash
# Tạo volume
docker volume create my-data

# Tạo volume với driver cụ thể
docker volume create --driver local my-data

# Tạo volume với options
docker volume create --driver local \
  --opt type=tmpfs \
  --opt device=tmpfs \
  --opt o=size=100m \
  my-tmpfs-volume
```

### Xóa volume

```bash
# Xóa volume (phải không có containers sử dụng)
docker volume rm my-data

# Xóa tất cả volumes không sử dụng
docker volume prune

# Force xóa (cẩn thận!)
docker volume rm -f my-data
```

## 🧪 Lab 2: Sử dụng volumes với containers

### Mount volume vào container

```bash
# Tạo volume
docker volume create db-data

# Chạy container với volume
docker run -d \
  --name mysql-db \
  -v db-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# Kiểm tra volume được mount
docker inspect mysql-db | grep -A 10 Mounts
```

### Mount với path cụ thể

```bash
# Mount volume vào path cụ thể
docker run -d \
  --name web \
  -v web-content:/usr/share/nginx/html \
  nginx:latest
```

### Multiple volumes

```bash
# Mount nhiều volumes
docker run -d \
  --name app \
  -v data:/data \
  -v config:/config \
  -v logs:/logs \
  nginx:latest
```

## 🧪 Lab 3: Bind mounts

### Mount thư mục từ host

```bash
# Tạo thư mục trên host
mkdir -p ~/docker-data/html

# Mount vào container
docker run -d \
  --name web \
  -v ~/docker-data/html:/usr/share/nginx/html:ro \
  -p 8080:80 \
  nginx:latest

# Tạo file trên host
echo "<h1>Hello from Host</h1>" > ~/docker-data/html/index.html

# Kiểm tra trong browser
open http://localhost:8080
```

### Mount với permissions

```bash
# Mount với read-write
docker run -d \
  --name web \
  -v ~/docker-data/html:/usr/share/nginx/html:rw \
  nginx:latest

# Mount read-only
docker run -d \
  --name web \
  -v ~/docker-data/html:/usr/share/nginx/html:ro \
  nginx:latest
```

## 🧪 Lab 4: Anonymous volumes

### Sử dụng anonymous volumes

```bash
# Anonymous volume (tự động tạo)
docker run -d \
  --name mysql \
  -v /var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# Xem anonymous volumes
docker volume ls
```

### Named volume từ anonymous

```bash
# Tạo container với anonymous volume
docker run -d --name temp -v /data alpine:latest

# Commit thành named volume (không thể trực tiếp)
# Cách tốt nhất: tạo named volume từ đầu
```

## 🧪 Lab 5: Backup và restore

### Backup volume

```bash
# Tạo container với volume
docker run -d --name mysql-db \
  -v db-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# Backup volume
docker run --rm \
  -v db-data:/data \
  -v $(pwd):/backup \
  alpine:latest \
  tar czf /backup/db-backup.tar.gz -C /data .

# Hoặc sử dụng container MySQL
docker exec mysql-db mysqldump -u root -psecret mydb > backup.sql
```

### Restore volume

```bash
# Restore từ backup
docker run --rm \
  -v db-data:/data \
  -v $(pwd):/backup \
  alpine:latest \
  tar xzf /backup/db-backup.tar.gz -C /data

# Hoặc restore database
docker exec -i mysql-db mysql -u root -psecret mydb < backup.sql
```

## 🧪 Lab 6: Volumes trong Docker Compose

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
      - web-content:/usr/share/nginx/html
      # Bind mount
      - ./config/nginx.conf:/etc/nginx/nginx.conf:ro

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: myapp
    volumes:
      - db-data:/var/lib/mysql
      - ./backup:/backup

volumes:
  web-content:
    driver: local
  db-data:
    driver: local
```

Chạy:

```bash
docker compose up -d

# Xem volumes
docker volume ls

# Backup
docker compose exec db mysqldump -u root -psecret myapp > backup.sql
```

## 🧪 Lab 7: Volume drivers

### Sử dụng volume driver

```bash
# Tạo volume với local driver
docker volume create \
  --driver local \
  --opt type=none \
  --opt device=/Users/buikhaclam/data \
  --opt o=bind \
  my-bind-volume
```

### External volume plugins

```bash
# Install plugin (ví dụ: REX-Ray)
# docker plugin install rexray/ebs

# Tạo volume với plugin
# docker volume create --driver rexray/ebs my-ebs-volume
```

## 🧪 Lab 8: Quản lý data với volumes

### Copy data vào/ra volume

```bash
# Copy file vào volume
docker run --rm \
  -v my-volume:/data \
  -v $(pwd):/source \
  alpine:latest \
  cp /source/file.txt /data/

# Copy file ra từ volume
docker run --rm \
  -v my-volume:/data \
  -v $(pwd):/dest \
  alpine:latest \
  cp /data/file.txt /dest/
```

### Xem nội dung volume

```bash
# Xem files trong volume
docker run --rm \
  -v my-volume:/data \
  alpine:latest \
  ls -la /data

# Hoặc exec vào container đang mount
docker run -it --rm \
  -v my-volume:/data \
  alpine:latest \
  sh
```

## 📝 Bài tập thực hành

1. **Tạo persistent database**:
   ```bash
   # Tạo volume cho MySQL
   docker volume create mysql-data
   
   # Chạy MySQL với volume
   docker run -d --name mysql \
     -v mysql-data:/var/lib/mysql \
     -e MYSQL_ROOT_PASSWORD=secret \
     mysql:8.0
   
   # Tạo database và table
   docker exec mysql mysql -u root -psecret -e "CREATE DATABASE testdb;"
   
   # Stop và xóa container
   docker stop mysql && docker rm mysql
   
   # Chạy lại với cùng volume - data vẫn còn
   docker run -d --name mysql \
     -v mysql-data:/var/lib/mysql \
     -e MYSQL_ROOT_PASSWORD=secret \
     mysql:8.0
   
   # Verify data vẫn còn
   docker exec mysql mysql -u root -psecret -e "SHOW DATABASES;"
   ```

2. **Development với bind mount**:
   ```bash
   # Tạo project structure
   mkdir -p ~/my-app/{src,config}
   
   # Mount vào container
   docker run -d --name dev-app \
     -v ~/my-app/src:/app/src \
     -v ~/my-app/config:/app/config \
     -p 3000:3000 \
     node:18-alpine
   ```

3. **Backup strategy**:
   - Tạo script backup volume hàng ngày
   - Restore từ backup
   - Test restore process

4. **Multi-container volumes**:
   ```yaml
   # docker-compose.yml với shared volume
   services:
     app1:
       volumes:
         - shared-data:/data
     app2:
       volumes:
         - shared-data:/data
   volumes:
     shared-data:
   ```

## ✅ Best Practices

1. ✅ **Named volumes**: Sử dụng named volumes thay vì anonymous
2. ✅ **Backup regularly**: Backup volumes quan trọng
3. ✅ **Volume drivers**: Chọn driver phù hợp
4. ✅ **Permissions**: Set đúng permissions cho bind mounts
5. ✅ **Data isolation**: Tách biệt data volumes theo service
6. ✅ **Read-only mounts**: Mount config files read-only khi có thể

## ✅ Kiểm tra kiến thức

1. Sự khác biệt giữa volumes và bind mounts?
2. Khi nào nên sử dụng bind mount vs volume?
3. Làm thế nào để backup và restore volume?
4. Anonymous volume là gì và khi nào được tạo?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Tạo và quản lý Docker volumes
- ✅ Sử dụng volumes với containers
- ✅ Bind mounts cho development
- ✅ Backup và restore data
- ✅ Volumes trong Docker Compose

## ➡️ Bài tiếp theo

Chuyển sang [Bài 8: Docker Registry - Lưu trữ và chia sẻ images](./lesson-08-registry.md)

