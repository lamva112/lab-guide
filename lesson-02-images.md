# Bài 2: Docker Images - Quản lý hình ảnh

## 📖 Mục tiêu bài học

- Hiểu Docker Image là gì và cách hoạt động
- Pull và quản lý images từ Docker Hub
- Tag và tìm kiếm images
- Xóa và dọn dẹp images

## 🎓 Lý thuyết

### Docker Image là gì?

Docker Image là một template chỉ đọc (read-only) chứa:
- Hệ điều hành (thường là Linux)
- Ứng dụng và dependencies
- Cấu hình mặc định
- Metadata

### Image Layers

Images được xây dựng theo lớp (layers):
- Mỗi layer là một thay đổi so với layer trước
- Layers được cache để tối ưu storage
- Nhiều images có thể chia sẻ layers chung

### Image Registry

- **Docker Hub**: Registry công khai mặc định
- **Private Registry**: Registry riêng của tổ chức
- **Public Registry**: Quay.io, GitHub Container Registry

## 🔧 Lab 1: Pull và xem images

### Bước 1: Pull image từ Docker Hub

```bash
# Pull image mới nhất
docker pull nginx:latest

# Pull image với tag cụ thể
docker pull nginx:1.25

# Pull image mà không chỉ định tag (mặc định là latest)
docker pull python
```

### Bước 2: Xem danh sách images

```bash
docker images
```

Hoặc với format đẹp hơn:

```bash
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.CreatedAt}}"
```

### Bước 3: Xem thông tin chi tiết image

```bash
# Xem lịch sử layers của image
docker history nginx:latest

# Xem thông tin chi tiết
docker inspect nginx:latest
```

## 🧪 Lab 2: Tìm kiếm images

### Tìm kiếm trên Docker Hub

```bash
# Tìm kiếm image
docker search nginx

# Tìm kiếm với giới hạn kết quả
docker search python --limit 5
```

### Tìm kiếm trên web

Truy cập https://hub.docker.com và tìm kiếm:
- `node`
- `postgres`
- `redis`
- `mongo`

## 🧪 Lab 3: Tag và quản lý images

### Xem tags của image

```bash
# Xem tất cả tags của nginx
docker images nginx
```

### Tag image

```bash
# Tag image hiện có với tên mới
docker tag nginx:latest my-nginx:v1.0

# Kiểm tra
docker images | grep nginx
```

### Xóa tag (không xóa image)

Tag chỉ là alias, để "xóa" tag:

```bash
# Xóa image với tag cụ thể (nếu không có tag khác, image sẽ bị xóa)
docker rmi my-nginx:v1.0
```

## 🧪 Lab 4: Xóa và dọn dẹp images

### Xóa image cụ thể

```bash
# Xóa image theo ID
docker rmi IMAGE_ID

# Xóa image theo tên:tag
docker rmi nginx:1.25

# Xóa nhiều images cùng lúc
docker rmi nginx:1.25 python:3.9
```

### Dọn dẹp images

```bash
# Xóa tất cả images không sử dụng (dangling images)
docker image prune

# Xóa tất cả images không được sử dụng bởi container
docker image prune -a

# Xem dung lượng sẽ được giải phóng
docker system df
```

### Xóa tất cả images

⚠️ **Cẩn thận**: Lệnh này xóa tất cả images!

```bash
# Xem trước
docker images -a

# Xóa tất cả (cần xác nhận)
docker rmi $(docker images -q)
```

## 🧪 Lab 5: Lưu và tải images

### Lưu image ra file

```bash
# Lưu image thành file tar
docker save -o nginx-image.tar nginx:latest

# Lưu nhiều images
docker save -o images.tar nginx:latest python:3.9

# Kiểm tra file đã tạo
ls -lh *.tar
```

### Tải image từ file

```bash
# Xóa image trước (để test)
docker rmi nginx:latest

# Tải image từ file
docker load -i nginx-image.tar

# Kiểm tra
docker images nginx
```

## 🧪 Lab 6: Export và Import

### Export container thành image

```bash
# Tạo và chạy container
docker run -d --name test-container nginx:latest

# Export container thành tar file
docker export test-container > container.tar

# Import thành image mới
docker import container.tar my-nginx:imported

# Kiểm tra
docker images my-nginx
```

## 📝 Bài tập thực hành

1. **Pull và quản lý images**:
   ```bash
   # Pull các images sau
   docker pull node:18-alpine
   docker pull postgres:15
   docker pull redis:7-alpine
   
   # Xem dung lượng sử dụng
   docker system df
   
   # Xóa image postgres:15
   docker rmi postgres:15
   ```

2. **Tag và tổ chức images**:
   ```bash
   # Tag nginx với tên mới
   docker tag nginx:latest myregistry/nginx:production
   
   # Xem kết quả
   docker images | grep nginx
   ```

3. **Dọn dẹp hệ thống**:
   ```bash
   # Xem dung lượng trước khi dọn
   docker system df
   
   # Dọn dẹp tất cả (images, containers, networks, volumes không sử dụng)
   docker system prune -a --volumes
   
   # Xem dung lượng sau khi dọn
   docker system df
   ```

4. **Backup và restore**:
   ```bash
   # Lưu 3 images vào một file
   docker save -o backup.tar nginx:latest node:18-alpine redis:7-alpine
   
   # Xóa các images
   docker rmi nginx:latest node:18-alpine redis:7-alpine
   
   # Khôi phục từ backup
   docker load -i backup.tar
   ```

## ✅ Kiểm tra kiến thức

1. Sự khác biệt giữa `docker save` và `docker export`?
2. Image layers hoạt động như thế nào?
3. Làm thế nào để xem dung lượng sử dụng của Docker?
4. Tag trong Docker image có ý nghĩa gì?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Pull images từ Docker Hub
- ✅ Tìm kiếm và quản lý images
- ✅ Tag images
- ✅ Xóa và dọn dẹp images
- ✅ Lưu và tải images

## ➡️ Bài tiếp theo

Chuyển sang [Bài 3: Docker Containers - Quản lý container](./lesson-03-containers.md)

