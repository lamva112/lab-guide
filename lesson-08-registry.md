# Bài 8: Docker Registry - Lưu trữ và chia sẻ images

## 📖 Mục tiêu bài học

- Hiểu Docker Registry và Docker Hub
- Push và pull images từ Docker Hub
- Tạo và quản lý private registry
- Tag và version images

## 🎓 Lý thuyết

### Docker Registry là gì?

Docker Registry là nơi lưu trữ và phân phối Docker images. Có 2 loại:
- **Public Registry**: Docker Hub (mặc định)
- **Private Registry**: Tự host hoặc cloud services

### Docker Hub

- Registry công khai lớn nhất
- Miễn phí cho public images
- Private repositories có giới hạn (free tier: 1 private repo)

### Registry Workflow

```
Build Image → Tag Image → Login → Push → Pull
```

## 🔧 Lab 1: Docker Hub cơ bản

### Đăng ký tài khoản

1. Truy cập https://hub.docker.com
2. Đăng ký tài khoản miễn phí
3. Xác nhận email

### Login từ command line

```bash
# Login vào Docker Hub
docker login

# Hoặc chỉ định username
docker login -u your-username

# Logout
docker logout
```

### Xem thông tin đăng nhập

```bash
# Xem config
cat ~/.docker/config.json
```

## 🧪 Lab 2: Push image lên Docker Hub

### Tag image

```bash
# Tag image với format: username/repository:tag
docker tag my-app:latest your-username/my-app:latest

# Tag với version
docker tag my-app:latest your-username/my-app:v1.0.0

# Xem images đã tag
docker images | grep your-username
```

### Push image

```bash
# Push image
docker push your-username/my-app:latest

# Push nhiều tags
docker push your-username/my-app:latest
docker push your-username/my-app:v1.0.0

# Push tất cả tags của repository
docker push your-username/my-app --all-tags
```

### Kiểm tra trên Docker Hub

Truy cập: `https://hub.docker.com/r/your-username/my-app`

## 🧪 Lab 3: Pull từ Docker Hub

### Pull public image

```bash
# Pull image (từ Docker Hub mặc định)
docker pull your-username/my-app:latest

# Pull với tag cụ thể
docker pull your-username/my-app:v1.0.0

# Pull private image (cần login)
docker login
docker pull your-username/private-app:latest
```

### Pull từ registry khác

```bash
# Pull từ registry cụ thể
docker pull registry.example.com/my-app:latest

# Pull với đầy đủ URL
docker pull quay.io/your-username/my-app:latest
```

## 🧪 Lab 4: Tạo Private Registry local

### Chạy Registry container

```bash
# Chạy Docker Registry
docker run -d \
  -p 5000:5000 \
  --name registry \
  --restart=always \
  -v registry-data:/var/lib/registry \
  registry:2

# Kiểm tra
curl http://localhost:5000/v2/
```

### Push image vào local registry

```bash
# Tag image cho local registry
docker tag my-app:latest localhost:5000/my-app:latest

# Push vào local registry
docker push localhost:5000/my-app:latest

# Verify
curl http://localhost:5000/v2/my-app/tags/list
```

### Pull từ local registry

```bash
# Pull từ local registry
docker pull localhost:5000/my-app:latest

# Chạy container
docker run -d -p 8080:80 localhost:5000/my-app:latest
```

## 🧪 Lab 5: Registry với authentication

### Tạo password file

```bash
# Tạo thư mục cho auth
mkdir -p ~/docker-registry/auth

# Tạo password file (cần htpasswd)
docker run --rm --entrypoint htpasswd httpd:2 \
  -Bbn username password > ~/docker-registry/auth/htpasswd
```

### Chạy registry với auth

```bash
# Chạy registry với authentication
docker run -d \
  -p 5000:5000 \
  --name registry \
  --restart=always \
  -v registry-data:/var/lib/registry \
  -v ~/docker-registry/auth:/auth \
  -e "REGISTRY_AUTH=htpasswd" \
  -e "REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd" \
  -e "REGISTRY_AUTH_HTPASSWD_REALM=Registry Realm" \
  registry:2
```

### Login vào registry

```bash
# Login
docker login localhost:5000
# Username: username
# Password: password

# Push image
docker push localhost:5000/my-app:latest
```

## 🧪 Lab 6: Registry với TLS

### Tạo self-signed certificate

```bash
# Tạo thư mục cho certs
mkdir -p ~/docker-registry/certs

# Tạo self-signed certificate
openssl req -newkey rsa:4096 -nodes -sha256 \
  -keyout ~/docker-registry/certs/domain.key \
  -x509 -days 365 \
  -out ~/docker-registry/certs/domain.crt \
  -subj "/C=VN/ST=HCM/L=HCM/O=MyOrg/CN=localhost"
```

### Chạy registry với TLS

```bash
# Chạy registry với TLS
docker run -d \
  -p 5000:5000 \
  --name registry \
  --restart=always \
  -v registry-data:/var/lib/registry \
  -v ~/docker-registry/certs:/certs \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
  -e REGISTRY_HTTP_TLS_PRIVATE_KEY=/certs/domain.key \
  registry:2
```

### Cấu hình Docker daemon (macOS)

Vì macOS dùng Docker Desktop, cần thêm insecure registry:

1. Mở Docker Desktop
2. Settings → Docker Engine
3. Thêm:
```json
{
  "insecure-registries": ["localhost:5000"]
}
```
4. Apply & Restart

### Push với HTTPS

```bash
# Tag và push
docker tag my-app:latest localhost:5000/my-app:latest
docker push localhost:5000/my-app:latest
```

## 🧪 Lab 7: Quản lý images trên Docker Hub

### Xem repositories

```bash
# Không có CLI command trực tiếp
# Sử dụng web interface: https://hub.docker.com
```

### Xóa image trên Docker Hub

1. Truy cập repository trên Docker Hub
2. Settings → Delete Repository
3. Xác nhận xóa

### Webhooks

1. Vào repository settings
2. Webhooks section
3. Add webhook URL
4. Trigger khi push image

## 🧪 Lab 8: Best practices cho tagging

### Semantic versioning

```bash
# Tag với semantic version
docker tag my-app:latest your-username/my-app:1.0.0
docker tag my-app:latest your-username/my-app:1.0
docker tag my-app:latest your-username/my-app:1
docker tag my-app:latest your-username/my-app:latest

# Push tất cả
docker push your-username/my-app --all-tags
```

### Git-based tagging

```bash
# Tag với git commit
docker tag my-app:latest your-username/my-app:$(git rev-parse --short HEAD)

# Tag với git tag
docker tag my-app:latest your-username/my-app:$(git describe --tags)
```

## 📝 Bài tập thực hành

1. **Push ứng dụng lên Docker Hub**:
   ```bash
   # Build image
   docker build -t your-username/my-first-app:latest .
   
   # Tag với version
   docker tag your-username/my-first-app:latest \
     your-username/my-first-app:v1.0.0
   
   # Push
   docker push your-username/my-first-app:latest
   docker push your-username/my-first-app:v1.0.0
   ```

2. **Setup local registry**:
   - Chạy registry container
   - Push và pull images
   - Test với authentication

3. **Multi-architecture images**:
   ```bash
   # Build cho nhiều platforms (cần buildx)
   docker buildx create --use
   docker buildx build --platform linux/amd64,linux/arm64 \
     -t your-username/my-app:latest \
     --push .
   ```

4. **Automated builds**:
   - Kết nối GitHub với Docker Hub
   - Setup automated build
   - Test push từ GitHub trigger build

## ✅ Best Practices

1. ✅ **Semantic versioning**: Sử dụng version rõ ràng
2. ✅ **Latest tag**: Luôn có latest tag
3. ✅ **Multi-tag**: Tag với nhiều versions
4. ✅ **Security**: Sử dụng private registry cho production
5. ✅ **Scanning**: Scan images cho vulnerabilities
6. ✅ **Size optimization**: Giảm image size
7. ✅ **Documentation**: Thêm README trên Docker Hub

## ✅ Kiểm tra kiến thức

1. Làm thế nào để push image lên Docker Hub?
2. Sự khác biệt giữa public và private repository?
3. Tại sao cần tag image trước khi push?
4. Làm thế nào để setup private registry?

## 🎯 Tóm tắt

Trong bài này, bạn đã học:
- ✅ Sử dụng Docker Hub
- ✅ Push và pull images
- ✅ Tạo private registry local
- ✅ Authentication và TLS
- ✅ Tagging best practices

## ➡️ Bài tiếp theo

Chuyển sang [Bài 9: Best Practices và Optimization](./lesson-09-best-practices.md)

