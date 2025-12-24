# Bài 1: Giới thiệu Docker và cài đặt

## 📖 Mục tiêu bài học

- Hiểu Docker là gì và tại sao cần sử dụng
- Kiểm tra cài đặt Docker trên macOS M2
- Thực hiện các lệnh Docker cơ bản đầu tiên

## 🎓 Lý thuyết

### Docker là gì?

Docker là một nền tảng mã nguồn mở để phát triển, vận chuyển và chạy ứng dụng. Docker cho phép bạn đóng gói ứng dụng cùng với tất cả các dependencies vào một container, đảm bảo ứng dụng chạy nhất quán trên mọi môi trường.

### Các khái niệm cơ bản

1. **Image**: Template chỉ đọc để tạo container
2. **Container**: Instance có thể chạy của image
3. **Dockerfile**: File text chứa các lệnh để build image
4. **Docker Hub**: Registry công khai để lưu trữ và chia sẻ images

### Tại sao sử dụng Docker?

- ✅ **Consistency**: Chạy giống nhau trên mọi môi trường
- ✅ **Isolation**: Ứng dụng được cô lập, không ảnh hưởng lẫn nhau
- ✅ **Portability**: Dễ dàng di chuyển giữa các môi trường
- ✅ **Scalability**: Dễ dàng scale ứng dụng
- ✅ **Resource Efficiency**: Sử dụng tài nguyên hiệu quả hơn VM

## 🔧 Lab 1: Kiểm tra cài đặt Docker

### Bước 1: Kiểm tra phiên bản Docker

Mở Terminal và chạy:

```bash
docker --version
```

Kết quả mong đợi:
```
Docker version 24.x.x, build xxxxx
```

### Bước 2: Kiểm tra thông tin chi tiết

```bash
docker info
```

Lệnh này hiển thị thông tin về Docker daemon, số lượng containers, images, và cấu hình.

### Bước 3: Kiểm tra Docker Compose

```bash
docker compose version
```

## 🧪 Lab 2: Chạy container đầu tiên

### Bước 1: Chạy Hello World

```bash
docker run hello-world
```

Lệnh này sẽ:
1. Tìm image `hello-world` trên máy local
2. Nếu không có, tự động pull từ Docker Hub
3. Tạo và chạy container từ image đó
4. Hiển thị thông điệp chào mừng

### Bước 2: Xem các images đã tải

```bash
docker images
```

Bạn sẽ thấy image `hello-world` trong danh sách.

### Bước 3: Xem các containers

```bash
docker ps -a
```

- `docker ps`: Chỉ hiển thị containers đang chạy
- `docker ps -a`: Hiển thị tất cả containers (bao gồm đã dừng)

## 🧪 Lab 3: Chạy container tương tác

### Chạy Ubuntu container

```bash
docker run -it ubuntu:latest /bin/bash
```

Giải thích:
- `-it`: Interactive terminal (cho phép tương tác)
- `ubuntu:latest`: Image Ubuntu mới nhất
- `/bin/bash`: Lệnh chạy khi container khởi động

### Thực hành trong container

Khi đã vào container, thử các lệnh:

```bash
# Xem thông tin hệ điều hành
cat /etc/os-release

# Tạo file mới
echo "Hello from Docker!" > /tmp/test.txt

# Xem nội dung file
cat /tmp/test.txt

# Thoát khỏi container
exit
```

### Kiểm tra container sau khi thoát

```bash
docker ps -a
```

Container đã dừng nhưng vẫn còn trong hệ thống.

## 🧪 Lab 4: Quản lý container cơ bản

### Xóa container

```bash
# Xem danh sách containers
docker ps -a

# Xóa container cụ thể (thay CONTAINER_ID bằng ID thực tế)
docker rm CONTAINER_ID

# Xóa tất cả containers đã dừng
docker container prune
```

### Xóa image

```bash
# Xem danh sách images
docker images

# Xóa image cụ thể
docker rmi hello-world

# Xóa tất cả images không sử dụng
docker image prune -a
```

## 📝 Bài tập thực hành

1. **Kiểm tra hệ thống**:
   - Chạy `docker info` và ghi lại số lượng containers, images hiện tại
   - Chụp màn hình kết quả

2. **Chạy Nginx container**:
   ```bash
   docker run -d -p 8080:80 --name my-nginx nginx:latest
   ```
   - Mở trình duyệt và truy cập `http://localhost:8080`
   - Dừng container: `docker stop my-nginx`
   - Xóa container: `docker rm my-nginx`

3. **Khám phá Docker Hub**:
   - Truy cập https://hub.docker.com
   - Tìm kiếm image `python`, `node`, `mysql`
   - Đọc documentation của một image bất kỳ

## ✅ Kiểm tra kiến thức

1. Docker Image và Container khác nhau như thế nào?
2. Lệnh `docker run` làm gì?
3. Sự khác biệt giữa `docker ps` và `docker ps -a`?
4. Tại sao cần sử dụng flag `-it` khi chạy container tương tác?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Kiểm tra cài đặt Docker
- ✅ Chạy container đầu tiên với `hello-world`
- ✅ Chạy container tương tác với Ubuntu
- ✅ Quản lý containers và images cơ bản

## ➡️ Bài tiếp theo

Chuyển sang [Bài 2: Docker Images - Quản lý hình ảnh](./lesson-02-images.md)

