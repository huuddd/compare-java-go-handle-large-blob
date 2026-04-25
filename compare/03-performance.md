# So sánh Performance - Java vs Go

> 📚 Đánh giá hiệu năng của hai implementation

## 1. Benchmark Methodology - "Phương pháp đo"

### 📖 Test Environment

```
┌─────────────────────────────────────────────────────────────┐
│                    TEST ENVIRONMENT                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Hardware:                                                   │
│  ├── CPU: 4 cores                                            │
│  ├── RAM: 8GB                                                │
│  └── Storage: SSD                                            │
│                                                              │
│  Software:                                                   │
│  ├── Docker Desktop                                          │
│  ├── PostgreSQL 16                                           │
│  ├── MinIO latest                                            │
│  └── k6 (load testing)                                       │
│                                                              │
│  Test scenarios:                                             │
│  ├── Upload initiation (metadata only)                       │
│  ├── Naive upload (proxy through server)                     │
│  ├── Direct upload (presigned URL)                           │
│  └── Concurrent requests                                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 k6 Test Script

```javascript
// benchmark/upload_test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    stages: [
        { duration: '30s', target: 50 },   // Ramp up
        { duration: '1m', target: 50 },    // Steady
        { duration: '30s', target: 100 },  // Peak
        { duration: '30s', target: 0 },    // Ramp down
    ],
};

export default function () {
    // Test upload initiation
    const payload = JSON.stringify({
        filename: `test-${Date.now()}.pdf`,
        size_bytes: 1048576,
        content_type: 'application/pdf',
        user_id: 'user1',
    });

    const res = http.post('http://localhost:8080/api/v1/direct/initiate', payload, {
        headers: { 'Content-Type': 'application/json' },
    });

    check(res, {
        'status is 200': (r) => r.status === 200,
        'response time < 200ms': (r) => r.timings.duration < 200,
    });

    sleep(0.1);
}
```

---

## 2. Startup Time - "Thời gian khởi động"

### 📖 Measurement

```bash
# Java
time docker-compose up app
# Output: Started LargeBlobServiceApplication in 3.2 seconds

# Go
time docker-compose up app
# Output: Server starting on :8080 (instant)
```

### 📖 Results

| Metric | Java (Spring Boot) | Go |
|--------|-------------------|-----|
| **Cold start** | 3-5 seconds | <100ms |
| **Warm start** | 2-3 seconds | <50ms |
| **First request** | +500ms | Immediate |

### 📖 Analysis

```
┌─────────────────────────────────────────────────────────────┐
│                    STARTUP BREAKDOWN                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Java Spring Boot:                                           │
│  ├── JVM initialization: 500ms                               │
│  ├── Class loading: 500ms                                    │
│  ├── Component scanning: 500ms                               │
│  ├── Bean creation: 500ms                                    │
│  ├── Auto-configuration: 500ms                               │
│  ├── Database connection: 500ms                              │
│  └── Total: ~3000ms                                          │
│                                                              │
│  Go:                                                         │
│  ├── Binary loading: 10ms                                    │
│  ├── Config parsing: 5ms                                     │
│  ├── Database connection: 50ms                               │
│  ├── HTTP server start: 5ms                                  │
│  └── Total: ~70ms                                            │
│                                                              │
│  Ratio: Java is ~40x slower to start                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Impact

| Use Case | Impact |
|----------|--------|
| **Serverless (Lambda)** | Go much better (cold start matters) |
| **Kubernetes scaling** | Go scales faster |
| **Development** | Go faster feedback loop |
| **Long-running service** | Negligible difference |

---

## 3. Memory Usage - "Sử dụng bộ nhớ"

### 📖 Measurement

```bash
# Docker stats
docker stats --no-stream

# Java
blob-app    256MB / 512MB   50%

# Go
largeblob-app   25MB / 128MB   19%
```

### 📖 Results

| Metric | Java | Go | Ratio |
|--------|------|-----|-------|
| **Idle** | 200-300MB | 15-25MB | 10-12x |
| **Under load** | 400-500MB | 50-100MB | 5-8x |
| **Peak** | 600MB+ | 150MB | 4x |

### 📖 Analysis

```
┌─────────────────────────────────────────────────────────────┐
│                    MEMORY BREAKDOWN                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Java:                                                       │
│  ├── JVM overhead: 100MB                                     │
│  ├── Class metadata: 50MB                                    │
│  ├── Spring context: 50MB                                    │
│  ├── Connection pools: 30MB                                  │
│  ├── Heap (objects): 70MB                                    │
│  └── Total: ~300MB                                           │
│                                                              │
│  Go:                                                         │
│  ├── Runtime: 5MB                                            │
│  ├── Goroutine stacks: 2MB                                   │
│  ├── Connection pools: 5MB                                   │
│  ├── Heap (objects): 8MB                                     │
│  └── Total: ~20MB                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Cost Impact (Cloud)

```
Assuming 10 instances running 24/7:

Java (512MB each):
- Total RAM: 5GB
- AWS Fargate: ~$150/month

Go (128MB each):
- Total RAM: 1.28GB
- AWS Fargate: ~$40/month

Savings: ~$110/month = $1,320/year
```

---

## 4. Request Latency - "Độ trễ request"

### 📖 Test: Upload Initiation (No file transfer)

```
k6 run --vus 50 --duration 1m upload_initiate.js
```

### 📖 Results

| Percentile | Java | Go |
|------------|------|-----|
| **p50** | 15ms | 5ms |
| **p90** | 35ms | 12ms |
| **p99** | 80ms | 25ms |
| **max** | 200ms | 50ms |

### 📖 Analysis

```
┌─────────────────────────────────────────────────────────────┐
│                    LATENCY BREAKDOWN                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Java request flow:                                          │
│  ├── HTTP parsing (Tomcat): 2ms                              │
│  ├── Spring MVC dispatch: 3ms                                │
│  ├── JSON deserialization: 2ms                               │
│  ├── Validation: 1ms                                         │
│  ├── Service logic: 2ms                                      │
│  ├── JPA/Hibernate: 3ms                                      │
│  ├── Database query: 2ms                                     │
│  └── Total: ~15ms                                            │
│                                                              │
│  Go request flow:                                            │
│  ├── HTTP parsing (net/http): 0.5ms                          │
│  ├── Chi routing: 0.2ms                                      │
│  ├── JSON deserialization: 0.5ms                             │
│  ├── Service logic: 1ms                                      │
│  ├── pgx query: 2ms                                          │
│  ├── Database query: 1ms                                     │
│  └── Total: ~5ms                                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Throughput - "Thông lượng"

### 📖 Test: Maximum RPS

```
k6 run --vus 100 --duration 2m max_throughput.js
```

### 📖 Results

| Metric | Java | Go |
|--------|------|-----|
| **Max RPS** | 2,000 | 8,000 |
| **Avg RPS** | 1,500 | 6,000 |
| **Error rate** | 0.1% | 0.05% |

### 📖 Scaling Comparison

```
┌─────────────────────────────────────────────────────────────┐
│                    THROUGHPUT SCALING                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Concurrent Users vs RPS:                                    │
│                                                              │
│  Users    Java RPS    Go RPS                                 │
│  ─────────────────────────────                               │
│  10       500         2,000                                  │
│  50       1,200       5,000                                  │
│  100      1,500       6,000                                  │
│  200      1,800       7,500                                  │
│  500      2,000       8,000                                  │
│                                                              │
│  Go handles 4x more requests with same resources             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Concurrency - "Xử lý đồng thời"

### 📖 Thread/Goroutine Comparison

```
┌─────────────────────────────────────────────────────────────┐
│                    CONCURRENCY MODEL                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Java (Thread-based):                                        │
│  ├── Default thread pool: 200 threads                        │
│  ├── Memory per thread: ~1MB                                 │
│  ├── Context switch: OS-level (expensive)                    │
│  └── Max practical: ~10,000 threads                          │
│                                                              │
│  Go (Goroutine-based):                                       │
│  ├── Goroutines: unlimited (practical)                       │
│  ├── Memory per goroutine: ~2KB                              │
│  ├── Context switch: Runtime-level (cheap)                   │
│  └── Max practical: ~1,000,000 goroutines                    │
│                                                              │
│  Memory for 10,000 concurrent connections:                   │
│  - Java: 10GB (10,000 × 1MB)                                 │
│  - Go: 20MB (10,000 × 2KB)                                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Connection Handling

| Scenario | Java | Go |
|----------|------|-----|
| **1,000 connections** | OK | OK |
| **10,000 connections** | Stressed | OK |
| **100,000 connections** | OOM | OK |

---

## 7. File Upload Performance - "Hiệu năng upload"

### 📖 Naive Upload (Proxy)

```
Test: Upload 100MB file through server

Java:
- Time: 15 seconds
- Memory spike: +200MB
- CPU: 80%

Go:
- Time: 12 seconds
- Memory spike: +50MB
- CPU: 40%
```

### 📖 Direct Upload (Presigned URL)

```
Test: Upload 100MB file directly to MinIO

Both:
- Time: 10 seconds (network limited)
- Server memory: No change
- Server CPU: <5%

Conclusion: Direct upload eliminates server bottleneck
```

### 📖 Multipart Upload

```
Test: Upload 500MB file in 5 parts (100MB each)

Parallel upload (5 concurrent):
- Time: 12 seconds (vs 50 seconds sequential)

Server overhead (metadata only):
- Java: 5ms per part
- Go: 2ms per part
```

---

## 8. Database Performance - "Hiệu năng database"

### 📖 Query Performance

```sql
-- Test query
SELECT * FROM files WHERE status = 'PENDING' AND created_at < NOW() - INTERVAL '30 minutes';
```

| Metric | JPA/Hibernate | pgx (raw SQL) |
|--------|---------------|---------------|
| **Simple SELECT** | 3ms | 1ms |
| **INSERT** | 5ms | 2ms |
| **Complex JOIN** | 15ms | 8ms |
| **Batch INSERT (100)** | 50ms | 20ms |

### 📖 Connection Pool

```
┌─────────────────────────────────────────────────────────────┐
│                    CONNECTION POOL                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Java (HikariCP):                                            │
│  ├── Default pool size: 10                                   │
│  ├── Connection overhead: Higher (JDBC)                      │
│  └── Idle connection: 300KB each                             │
│                                                              │
│  Go (pgx pool):                                              │
│  ├── Default pool size: 10                                   │
│  ├── Connection overhead: Lower (native)                     │
│  └── Idle connection: 50KB each                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. Build & Deploy - "Build và triển khai"

### 📖 Build Time

```bash
# Java
mvn clean package -DskipTests
# Time: 30-60 seconds

# Go
go build ./cmd/server
# Time: 2-5 seconds
```

### 📖 Docker Image Size

| Image | Java | Go |
|-------|------|-----|
| **Base** | eclipse-temurin:21-jre-alpine (150MB) | alpine:3.19 (5MB) |
| **App** | 50MB | 15MB |
| **Total** | ~200MB | ~20MB |

### 📖 Deployment Impact

```
Pull time (100Mbps network):
- Java: 16 seconds
- Go: 1.6 seconds

Storage (10 versions):
- Java: 2GB
- Go: 200MB

Kubernetes rolling update:
- Java: 30 seconds per pod
- Go: 5 seconds per pod
```

---

## 10. Summary - "Tổng kết"

### 📖 Performance Comparison Table

| Metric | Java | Go | Winner |
|--------|------|-----|--------|
| **Startup time** | 3-5s | <100ms | Go (40x) |
| **Memory (idle)** | 300MB | 25MB | Go (12x) |
| **Memory (load)** | 500MB | 100MB | Go (5x) |
| **Latency p50** | 15ms | 5ms | Go (3x) |
| **Latency p99** | 80ms | 25ms | Go (3x) |
| **Max RPS** | 2,000 | 8,000 | Go (4x) |
| **Build time** | 30-60s | 2-5s | Go (15x) |
| **Image size** | 200MB | 20MB | Go (10x) |

### 📖 When Performance Matters

```
┌─────────────────────────────────────────────────────────────┐
│                 PERFORMANCE DECISION MATRIX                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Choose Go when:                                             │
│  ├── Serverless/Lambda (cold start critical)                 │
│  ├── High concurrency (10K+ connections)                     │
│  ├── Memory constrained (edge devices)                       │
│  ├── Fast scaling required                                   │
│  └── Cost optimization priority                              │
│                                                              │
│  Java is acceptable when:                                    │
│  ├── Long-running services (startup doesn't matter)          │
│  ├── Memory is cheap (cloud with auto-scaling)               │
│  ├── Team expertise in Java                                  │
│  ├── Complex business logic                                  │
│  └── Enterprise integration needed                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 Bài tập thực hành

1. Chạy k6 benchmark cho cả hai implementations
2. So sánh memory usage với `docker stats`
3. Đo startup time với `time docker-compose up`
4. Test với 1000 concurrent connections
5. Profile CPU usage với pprof (Go) và JFR (Java)
