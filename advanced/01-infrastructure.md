# Infrastructure - Hạ tầng kỹ thuật

> 📚 Kiến thức về Docker, MinIO, PostgreSQL, Nginx trong thực tế

## 1. Docker & Docker Compose - "Container hóa ứng dụng"

### 🎯 Tại sao cần Docker?

```
Vấn đề truyền thống:
- "Máy tôi chạy được mà!" 
- Cài đặt dependencies phức tạp
- Môi trường dev ≠ production
- Conflict versions giữa các project

Giải pháp Docker:
- Đóng gói app + dependencies vào container
- Chạy giống nhau trên mọi máy
- Isolated environment
```

### 📖 Dockerfile trong project

**Java (Spring Boot)**
```dockerfile
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Go**
```dockerfile
# Build stage
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o server ./cmd/server

# Run stage
FROM alpine:3.19
WORKDIR /app
COPY --from=builder /app/server .
EXPOSE 8080
CMD ["./server"]
```

### 📖 Multi-stage Build (Go)

```
┌─────────────────────────────────────────────────────────────┐
│                    MULTI-STAGE BUILD                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Stage 1: Builder (golang:1.22-alpine ~ 300MB)              │
│  ├── Download dependencies                                   │
│  ├── Compile source code                                     │
│  └── Output: binary file (10-20MB)                          │
│                                                              │
│  Stage 2: Runtime (alpine:3.19 ~ 5MB)                       │
│  ├── Copy binary from Stage 1                                │
│  └── Final image: ~15-25MB                                   │
│                                                              │
│  So sánh:                                                    │
│  - Không multi-stage: 300MB+                                 │
│  - Có multi-stage: 15-25MB                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Docker Compose Architecture

```yaml
version: '3.8'

services:
  # Database
  postgres:
    image: postgres:16-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
    volumes:
      - postgres_data:/var/lib/postgresql/data

  # Object Storage
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    healthcheck:
      test: ["CMD", "mc", "ready", "local"]

  # CDN Layer
  nginx:
    image: nginx:alpine
    depends_on:
      - minio
      - app

  # Application
  app:
    build: .
    depends_on:
      postgres:
        condition: service_healthy
      minio:
        condition: service_healthy

  # Monitoring
  prometheus:
    image: prom/prometheus:latest
    
  grafana:
    image: grafana/grafana:latest
```

### 📖 Service Dependencies

```
┌─────────────────────────────────────────────────────────────┐
│                    STARTUP ORDER                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. postgres (healthcheck: pg_isready)                       │
│     ↓                                                        │
│  2. minio (healthcheck: mc ready)                            │
│     ↓                                                        │
│  3. minio-init (create bucket, set permissions)              │
│     ↓                                                        │
│  4. app (depends_on: postgres + minio healthy)               │
│     ↓                                                        │
│  5. nginx (depends_on: app)                                  │
│     ↓                                                        │
│  6. prometheus (depends_on: app)                             │
│     ↓                                                        │
│  7. grafana (depends_on: prometheus)                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Healthcheck Best Practices

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U postgres"]
  interval: 5s      # Check mỗi 5 giây
  timeout: 5s       # Timeout sau 5 giây
  retries: 5        # Retry 5 lần trước khi unhealthy
  start_period: 10s # Chờ 10s trước khi bắt đầu check
```

---

## 2. MinIO - "S3-Compatible Object Storage"

### 🎯 Tại sao dùng MinIO?

```
Vấn đề:
- AWS S3 tốn phí khi develop/test
- Cần S3-compatible storage cho local development
- Muốn self-hosted solution

Giải pháp MinIO:
- 100% S3 API compatible
- Free và open-source
- Chạy local bằng Docker
- Production-ready (Netflix, Uber dùng)
```

### 📖 MinIO Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      MinIO SERVER                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Bucket    │    │   Bucket    │    │   Bucket    │      │
│  │  "uploads"  │    │   "logs"    │    │  "backups"  │      │
│  └──────┬──────┘    └─────────────┘    └─────────────┘      │
│         │                                                    │
│         ├── user123/                                         │
│         │   ├── file1.pdf                                    │
│         │   └── file2.jpg                                    │
│         │                                                    │
│         └── user456/                                         │
│             └── document.docx                                │
│                                                              │
│  Ports:                                                      │
│  - 9000: S3 API                                              │
│  - 9001: Web Console                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 MinIO SDK Usage

**Java**
```java
@Configuration
public class MinioConfig {
    @Bean
    public MinioClient minioClient() {
        return MinioClient.builder()
            .endpoint(endpoint)
            .credentials(accessKey, secretKey)
            .build();
    }
}

// Generate presigned URL
String url = minioClient.getPresignedObjectUrl(
    GetPresignedObjectUrlArgs.builder()
        .method(Method.PUT)
        .bucket("uploads")
        .object(storageKey)
        .expiry(3600, TimeUnit.SECONDS)
        .build()
);
```

**Go**
```go
func NewMinioStorage(endpoint, accessKey, secretKey, bucket string) (*MinioStorage, error) {
    client, err := minio.New(endpoint, &minio.Options{
        Creds:  credentials.NewStaticV4(accessKey, secretKey, ""),
        Secure: false,
    })
    if err != nil {
        return nil, err
    }
    return &MinioStorage{client: client, bucket: bucket}, nil
}

// Generate presigned URL
url, err := s.client.PresignedPutObject(ctx, s.bucket, key, 1*time.Hour)
```

### 📖 Bucket Notifications (Event-Driven)

```yaml
# docker-compose.yml
minio:
  environment:
    MINIO_NOTIFY_WEBHOOK_ENABLE_PRIMARY: "on"
    MINIO_NOTIFY_WEBHOOK_ENDPOINT_PRIMARY: "http://app:8080/webhook/minio"
```

```
┌─────────────────────────────────────────────────────────────┐
│                    BUCKET NOTIFICATION                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Client uploads file to MinIO                             │
│  2. MinIO detects s3:ObjectCreated:Put event                 │
│  3. MinIO sends webhook to app                               │
│  4. App updates file status in database                      │
│                                                              │
│  Event payload:                                              │
│  {                                                           │
│    "EventName": "s3:ObjectCreated:Put",                      │
│    "Records": [{                                             │
│      "s3": {                                                 │
│        "bucket": {"name": "uploads"},                        │
│        "object": {"key": "user123/file.pdf", "size": 1024}   │
│      }                                                       │
│    }]                                                        │
│  }                                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. PostgreSQL - "Relational Database"

### 📖 Schema Design

```sql
-- files table
CREATE TABLE files (
    file_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id      VARCHAR(255) NOT NULL,
    filename     VARCHAR(255) NOT NULL,
    size_bytes   BIGINT NOT NULL,
    content_type VARCHAR(100),
    storage_key  VARCHAR(500) NOT NULL UNIQUE,
    status       VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    upload_id    VARCHAR(255),  -- For multipart uploads
    created_at   TIMESTAMPTZ DEFAULT NOW(),
    updated_at   TIMESTAMPTZ DEFAULT NOW()
);

-- upload_parts table (for multipart tracking)
CREATE TABLE upload_parts (
    file_id     UUID REFERENCES files(file_id),
    part_number INTEGER NOT NULL,
    etag        VARCHAR(255) NOT NULL,
    uploaded_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (file_id, part_number)
);

-- Indexes
CREATE INDEX idx_files_status ON files(status);
CREATE INDEX idx_files_user_id ON files(user_id);
CREATE INDEX idx_files_storage_key ON files(storage_key);
```

### 📖 Connection Pooling

**Java (HikariCP - default in Spring Boot)**
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      idle-timeout: 300000
      connection-timeout: 20000
```

**Go (pgx pool)**
```go
config, _ := pgxpool.ParseConfig(databaseURL)
config.MaxConns = 10
config.MinConns = 5
config.MaxConnIdleTime = 5 * time.Minute

pool, _ := pgxpool.NewWithConfig(ctx, config)
```

### 📖 Database Migrations

**Java (Flyway)**
```
src/main/resources/db/migration/
├── V1__create_files_table.sql
├── V2__create_upload_parts_table.sql
└── V3__add_indexes.sql
```

**Go (golang-migrate)**
```
migrations/
├── 000001_create_files_table.up.sql
├── 000001_create_files_table.down.sql
├── 000002_create_upload_parts_table.up.sql
└── 000002_create_upload_parts_table.down.sql
```

---

## 4. Nginx - "CDN & Reverse Proxy"

### 📖 CDN Configuration

```nginx
# nginx/cdn.conf

# Cache configuration
proxy_cache_path /var/cache/nginx 
    levels=1:2 
    keys_zone=cdn_cache:100m 
    max_size=10g 
    inactive=7d 
    use_temp_path=off;

server {
    listen 80;
    
    # CDN endpoint - cached downloads
    location /cdn/ {
        proxy_cache cdn_cache;
        proxy_cache_valid 200 7d;
        proxy_cache_valid 404 1m;
        proxy_cache_key $uri;
        
        # Cache status header
        add_header X-Cache-Status $upstream_cache_status;
        
        # Range request support (resume download)
        proxy_set_header Range $http_range;
        proxy_set_header If-Range $http_if_range;
        
        proxy_pass http://minio:9000/uploads/;
    }
    
    # API proxy
    location /api/ {
        proxy_pass http://app:8080/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 📖 Cache Status

```
X-Cache-Status: MISS    → Không có trong cache, fetch từ origin
X-Cache-Status: HIT     → Có trong cache, serve từ cache
X-Cache-Status: EXPIRED → Cache hết hạn, fetch lại
X-Cache-Status: BYPASS  → Bỏ qua cache (theo config)
```

### 📖 Range Requests (Resume Download)

```bash
# Download từ byte 1000000 trở đi
curl -H "Range: bytes=1000000-" http://cdn/file.pdf

# Response
HTTP/1.1 206 Partial Content
Content-Range: bytes 1000000-5000000/5000001
Content-Length: 4000001
```

---

## 5. Monitoring Stack - "Observability"

### 📖 Prometheus + Grafana

```
┌─────────────────────────────────────────────────────────────┐
│                    MONITORING FLOW                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────┐     scrape      ┌────────────┐                 │
│  │   App   │ ◄──────────────  │ Prometheus │                 │
│  │ :8080   │  /metrics        │   :9090    │                 │
│  └─────────┘                  └──────┬─────┘                 │
│                                      │                       │
│                                      │ query                 │
│                                      ▼                       │
│                               ┌────────────┐                 │
│                               │  Grafana   │                 │
│                               │   :3000    │                 │
│                               └────────────┘                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Metrics trong project

**Java (Micrometer)**
```java
@Configuration
public class MetricsConfig {
    @Bean
    public Counter uploadCounter(MeterRegistry registry) {
        return Counter.builder("uploads.total")
            .description("Total upload requests")
            .register(registry);
    }
}

// Usage
uploadCounter.increment();
```

**Go (Prometheus client)**
```go
var uploadCounter = prometheus.NewCounter(prometheus.CounterOpts{
    Name: "uploads_total",
    Help: "Total upload requests",
})

func init() {
    prometheus.MustRegister(uploadCounter)
}

// Usage
uploadCounter.Inc()
```

### 📖 Key Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `uploads_total` | Counter | Tổng số upload requests |
| `uploads_completed_total` | Counter | Upload thành công |
| `uploads_failed_total` | Counter | Upload thất bại |
| `upload_bytes_total` | Counter | Tổng bytes uploaded |
| `upload_duration_seconds` | Histogram | Thời gian upload |
| `active_uploads` | Gauge | Số upload đang xử lý |

---

## 6. Network Architecture

### 📖 Docker Network

```
┌─────────────────────────────────────────────────────────────┐
│                    DOCKER NETWORK                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  External (Host)              Internal (Docker)              │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  localhost:8080  ──────────►  nginx:80                       │
│  localhost:8081  ──────────►  app:8080 (Go) / app:8081 (Java)│
│  localhost:9000  ──────────►  minio:9000                     │
│  localhost:9001  ──────────►  minio:9001 (console)           │
│  localhost:5432  ──────────►  postgres:5432                  │
│  localhost:9090  ──────────►  prometheus:9090                │
│  localhost:3000  ──────────►  grafana:3000                   │
│                                                              │
│  Internal communication (service names):                     │
│  - app → postgres:5432                                       │
│  - app → minio:9000                                          │
│  - nginx → app:8080                                          │
│  - nginx → minio:9000                                        │
│  - prometheus → app:8080/metrics                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Tóm tắt

| Component | Purpose | Port |
|-----------|---------|------|
| PostgreSQL | Database | 5432 |
| MinIO | Object Storage | 9000, 9001 |
| Nginx | CDN/Proxy | 8080 |
| App (Java) | Backend | 8081 |
| App (Go) | Backend | 8080 |
| Prometheus | Metrics | 9090 |
| Grafana | Dashboard | 3000 |

---

## 🎯 Bài tập thực hành

1. Chạy `docker-compose up -d` và verify tất cả services healthy
2. Access MinIO console (localhost:9001) và tạo bucket mới
3. Xem Prometheus metrics tại localhost:9090
4. Import Grafana dashboard và tạo alert
5. Test CDN caching bằng cách download file 2 lần và check X-Cache-Status
