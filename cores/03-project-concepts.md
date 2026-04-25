# Các khái niệm trong Project - Large Blob Service

> 📚 Hiểu các pattern và concept được sử dụng trong project

## 1. Presigned URL - "Chữ ký số cho URL"

### 🎯 Vấn đề
Làm sao cho phép client upload trực tiếp lên storage mà không cần expose credentials?

### 💡 Giải pháp: Presigned URL

```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ Client  │         │ Server  │         │  MinIO  │
└────┬────┘         └────┬────┘         └────┬────┘
     │                   │                   │
     │ "Tôi muốn upload" │                   │
     │──────────────────►│                   │
     │                   │                   │
     │                   │ Tạo presigned URL │
     │                   │ (có chữ ký bí mật)│
     │                   │                   │
     │ URL có chữ ký     │                   │
     │◄──────────────────│                   │
     │                   │                   │
     │ Upload trực tiếp  │                   │
     │───────────────────────────────────────►
     │                   │                   │
     │                   │   MinIO verify    │
     │                   │   chữ ký → OK     │
     │                   │                   │
```

### 📖 Cấu trúc Presigned URL

```
https://minio:9000/uploads/user123/file.pdf
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Credential=minioadmin/20240101/us-east-1/s3/aws4_request
  &X-Amz-Date=20240101T120000Z
  &X-Amz-Expires=3600           ← Hết hạn sau 1 giờ
  &X-Amz-Signature=abc123...    ← Chữ ký (từ secret key)
```

### 🔐 Tính bảo mật

| Tính chất | Giải thích |
|-----------|------------|
| **Time-limited** | URL hết hạn sau X giây |
| **Tamper-proof** | Sửa URL → chữ ký không khớp → bị từ chối |
| **No secret exposure** | Secret key không bao giờ gửi cho client |

### 🧠 Nhớ như thế này
> Presigned URL = Vé vào cửa có thời hạn, không cần thẻ thành viên

---

## 2. Multipart Upload - "Chia để trị"

### 🎯 Vấn đề: 99% Problem

```
Upload 5GB file...
├── 0%   ────────────────────────
├── 25%  ────────────────────────
├── 50%  ────────────────────────
├── 75%  ────────────────────────
├── 99%  ──────────── [NETWORK ERROR!]
│
└── Phải upload lại từ 0% → Mất 4.95GB bandwidth!
```

### 💡 Giải pháp: Chia file thành parts

```
5GB file = 50 parts × 100MB

Part 1  ████████████ ✓
Part 2  ████████████ ✓
Part 3  ████████████ ✓
...
Part 49 ████████████ ✓
Part 50 ████████ [FAIL]
        ↓
Resume: Chỉ upload lại Part 50 (100MB thay vì 5GB!)
```

### 📖 Quy trình 3 bước

```
┌─────────────────────────────────────────────────────────────┐
│                    PHASE 1: INITIATE                         │
├─────────────────────────────────────────────────────────────┤
│  Client → Server: "Tôi muốn upload 5GB"                      │
│  Server → MinIO:  CreateMultipartUpload()                    │
│  MinIO  → Server: uploadId = "abc123"                        │
│  Server → Client: {uploadId, parts: [{partNumber, url}...]}  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                 PHASE 2: UPLOAD PARTS                        │
├─────────────────────────────────────────────────────────────┤
│  Client → MinIO: PUT part1 → ETag: "etag1"                   │
│  Client → MinIO: PUT part2 → ETag: "etag2"  (parallel!)      │
│  Client → MinIO: PUT part3 → ETag: "etag3"                   │
│  ...                                                         │
│  Client → Server: Record each part completion                │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                   PHASE 3: COMPLETE                          │
├─────────────────────────────────────────────────────────────┤
│  Client → Server: "Tất cả parts đã upload"                   │
│  Server → MinIO:  CompleteMultipartUpload(parts + etags)     │
│  MinIO  → Server: Object assembled!                          │
│  Server → Client: {status: COMPLETED}                        │
└─────────────────────────────────────────────────────────────┘
```

### 📊 So sánh bandwidth

| Scenario | Simple Upload | Multipart |
|----------|---------------|-----------|
| 5GB fail at 99% | 4.95GB wasted | 0 wasted |
| Resume | 5GB again | 100MB (1 part) |
| **Total** | **9.95GB** | **5.1GB** |

**Tiết kiệm: 49% bandwidth!**

### 🧠 Nhớ như thế này
> Multipart = Gửi hàng nhiều kiện, mất 1 kiện chỉ gửi lại 1 kiện

---

## 3. Event-Driven Architecture - "Thông báo thay vì hỏi"

### 🎯 Vấn đề: Polling

```
// ❌ Client liên tục hỏi "xong chưa?"
while (!completed) {
    status = await checkStatus();  // Tốn bandwidth
    await sleep(1000);
}
```

### 💡 Giải pháp: Webhook/Events

```
┌─────────┐         ┌─────────┐         ┌─────────┐
│ Client  │         │ Server  │         │  MinIO  │
└────┬────┘         └────┬────┘         └────┬────┘
     │                   │                   │
     │ Upload file       │                   │
     │───────────────────────────────────────►
     │                   │                   │
     │                   │   Bucket Event    │
     │                   │◄──────────────────│
     │                   │   "File uploaded" │
     │                   │                   │
     │                   │ Update DB status  │
     │                   │                   │
     │ (WebSocket/SSE)   │                   │
     │◄──────────────────│                   │
     │ "Upload complete" │                   │
```

### 📖 MinIO Bucket Notification

```yaml
# docker-compose.yml
minio:
  environment:
    MINIO_NOTIFY_WEBHOOK_ENABLE_PRIMARY: "on"
    MINIO_NOTIFY_WEBHOOK_ENDPOINT_PRIMARY: "http://server:8080/webhook/minio"
```

### 📖 Webhook Handler

```java
@PostMapping("/webhook/minio")
public void handleMinioEvent(@RequestBody MinioEvent event) {
    if (event.getEventName().equals("s3:ObjectCreated:Put")) {
        String storageKey = event.getRecords().get(0).getS3().getObject().getKey();
        fileService.markAsCompleted(storageKey);
    }
}
```

### 🧠 Nhớ như thế này
> Event-driven = Đặt chuông cửa, không cần ra cửa kiểm tra liên tục

---

## 4. Reconciliation Job - "Dọn dẹp định kỳ"

### 🎯 Vấn đề: Inconsistent State

```
Các trường hợp data không nhất quán:
1. Client upload xong nhưng không gọi /complete
2. Webhook bị miss (network issue)
3. Server restart giữa chừng
4. Client abandon upload
```

### 💡 Giải pháp: Background Job

```java
@Scheduled(cron = "0 */5 * * * *")  // Mỗi 5 phút
public void reconcileStuckFiles() {
    // Tìm files stuck > 30 phút
    List<FileEntity> stuckFiles = fileRepository.findByStatusInAndCreatedAtBefore(
        List.of(PENDING, UPLOADING),
        OffsetDateTime.now().minusMinutes(30)
    );
    
    for (FileEntity file : stuckFiles) {
        if (minioService.objectExists(file.getStorageKey())) {
            // File có trong MinIO → mark completed
            file.setStatus(COMPLETED);
        } else {
            // File không có → mark failed
            file.setStatus(FAILED);
        }
        fileRepository.save(file);
    }
}
```

### 📖 Reconciliation Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    RECONCILIATION JOB                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Query: SELECT * FROM files                               │
│            WHERE status IN ('PENDING', 'UPLOADING')          │
│            AND created_at < NOW() - INTERVAL '30 minutes'    │
│                                                              │
│  2. For each stuck file:                                     │
│     ├── Check MinIO: Does object exist?                      │
│     │   ├── YES → Update status = COMPLETED                  │
│     │   └── NO  → Update status = FAILED                     │
│     │                                                        │
│     └── If multipart: Abort incomplete upload                │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 🧠 Nhớ như thế này
> Reconciliation = Kiểm kê kho định kỳ, sửa sai lệch

---

## 5. CDN Caching - "Bộ nhớ đệm gần người dùng"

### 🎯 Vấn đề: Latency

```
User ở Việt Nam download từ server ở US:
- Round-trip time: 200-300ms
- Mỗi request đều phải đi xa
```

### 💡 Giải pháp: CDN Layer

```
┌─────────────────────────────────────────────────────────────┐
│                        CDN FLOW                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Request 1: User A downloads file.pdf                        │
│  ┌────────┐      ┌─────────┐      ┌─────────┐               │
│  │ User A │ ───► │  Nginx  │ ───► │  MinIO  │               │
│  └────────┘      │  (CDN)  │      └─────────┘               │
│                  │         │◄──── file.pdf                   │
│                  │  CACHE  │                                 │
│                  └─────────┘                                 │
│                                                              │
│  Request 2: User B downloads same file.pdf                   │
│  ┌────────┐      ┌─────────┐                                │
│  │ User B │ ───► │  Nginx  │  ✓ Cache HIT!                  │
│  └────────┘      │  (CDN)  │  Không cần gọi MinIO           │
│                  └─────────┘                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Nginx Cache Config

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 
                 keys_zone=cdn_cache:100m 
                 max_size=10g 
                 inactive=7d;

location /cdn/ {
    proxy_cache cdn_cache;
    proxy_cache_valid 200 7d;
    proxy_cache_key $uri;
    
    add_header X-Cache-Status $upstream_cache_status;
    
    proxy_pass http://minio:9000/uploads/;
}
```

### 📖 Range Requests - Resume Download

```bash
# Download từ byte 1000000 trở đi
curl -H "Range: bytes=1000000-" http://cdn/file.pdf

# Response
HTTP/1.1 206 Partial Content
Content-Range: bytes 1000000-5000000/5000001
```

### 🧠 Nhớ như thế này
> CDN = Cửa hàng tiện lợi gần nhà, không cần đi siêu thị xa

---

## 6. File Status State Machine - "Vòng đời của file"

### 📖 Các trạng thái

```
┌─────────────────────────────────────────────────────────────┐
│                    FILE STATUS FLOW                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│                      ┌──────────┐                            │
│                      │ PENDING  │  ← File record created     │
│                      └────┬─────┘                            │
│                           │                                  │
│              ┌────────────┼────────────┐                     │
│              │            │            │                     │
│              ▼            ▼            ▼                     │
│       ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│       │UPLOADING │  │COMPLETED │  │  FAILED  │              │
│       └────┬─────┘  └──────────┘  └──────────┘              │
│            │              ▲            ▲                     │
│            │              │            │                     │
│            └──────────────┴────────────┘                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Transitions

| From | To | Trigger |
|------|-----|---------|
| - | PENDING | `POST /uploads/request` |
| PENDING | UPLOADING | `POST /multipart/{id}/initiate` |
| PENDING | COMPLETED | `POST /uploads/{id}/complete` (simple upload) |
| UPLOADING | COMPLETED | `POST /multipart/{id}/complete` |
| PENDING/UPLOADING | FAILED | Timeout, abort, or reconciliation |

### 📖 Code Implementation

```java
public enum FileStatus {
    PENDING,    // Waiting for upload
    UPLOADING,  // Multipart in progress
    COMPLETED,  // Upload finished
    FAILED      // Upload failed or aborted
}

// Transition validation
public void completeUpload(UUID fileId) {
    FileEntity file = findById(fileId);
    
    if (file.getStatus() == COMPLETED) {
        return; // Already done, idempotent
    }
    
    if (file.getStatus() == FAILED) {
        throw new IllegalStateException("Cannot complete failed upload");
    }
    
    file.setStatus(COMPLETED);
    save(file);
}
```

---

## 7. Storage Key Pattern - "Đường dẫn thông minh"

### 📖 Format

```
{userId}/{fileId}/{filename}

Ví dụ:
user123/550e8400-e29b-41d4-a716-446655440000/report.pdf
```

### 📖 Lợi ích

| Benefit | Explanation |
|---------|-------------|
| **Partitioning** | Files của mỗi user trong folder riêng |
| **Uniqueness** | UUID đảm bảo không trùng |
| **Human-readable** | Giữ lại filename gốc |
| **Listing** | Dễ list files của 1 user |

### 📖 Code

```java
private String generateStorageKey(String userId, String filename) {
    return String.format("%s/%s/%s", 
        userId, 
        UUID.randomUUID(), 
        filename
    );
}
```

---

## 8. Idempotency - "Gọi nhiều lần, kết quả như nhau"

### 🎯 Vấn đề: Network retry

```
Client gọi /complete
Network timeout
Client không biết thành công hay thất bại
Client retry /complete
→ Nếu không idempotent: có thể gây lỗi hoặc duplicate
```

### 💡 Giải pháp: Idempotent operations

```java
public FileResponse completeUpload(UUID fileId) {
    FileEntity file = findById(fileId);
    
    // Idempotent: nếu đã completed, trả về luôn
    if (file.getStatus() == FileStatus.COMPLETED) {
        log.warn("File {} already completed", fileId);
        return toFileResponse(file);  // Không throw error
    }
    
    // ... complete logic
}
```

### 📖 Idempotent Endpoints

| Endpoint | Idempotent? | Behavior |
|----------|-------------|----------|
| `POST /uploads/request` | No | Tạo record mới mỗi lần |
| `POST /complete` | Yes | Return existing nếu đã completed |
| `POST /parts` | Yes | Upsert (update or insert) |
| `DELETE /multipart/{id}` | Yes | OK nếu đã deleted |

### 🧠 Nhớ như thế này
> Idempotent = Bấm nút thang máy nhiều lần, chỉ gọi 1 lần

---

## 9. ETag - "Dấu vân tay của data"

### 📖 ETag là gì?

```
ETag = MD5 hash của content
     = Unique identifier cho mỗi version của object

Ví dụ: "d41d8cd98f00b204e9800998ecf8427e"
```

### 📖 Sử dụng trong Multipart Upload

```
1. Client upload part → MinIO trả về ETag
2. Client gửi ETag cho Server
3. Server lưu ETag vào database
4. Khi complete: Server gửi list ETags cho MinIO
5. MinIO verify ETags → assemble object
```

### 📖 Tại sao cần ETag?

```
Scenario: Part upload bị corrupt
1. Client upload part 5
2. Network issue → data bị corrupt
3. MinIO tính ETag của corrupted data
4. Client có ETag của original data
5. ETags không khớp → Phát hiện lỗi!
```

---

## 📝 Tóm tắt các Concepts

| Concept | Mục đích | Keyword |
|---------|----------|---------|
| Presigned URL | Upload trực tiếp không cần credentials | Signature, Expiry |
| Multipart Upload | Resume từ failure | Parts, ETag |
| Event-Driven | Realtime notification | Webhook, Bucket Event |
| Reconciliation | Fix inconsistent state | Background Job |
| CDN Caching | Giảm latency | Cache, Range Request |
| State Machine | Quản lý file lifecycle | Status transitions |
| Storage Key | Organize files | userId/fileId/filename |
| Idempotency | Safe retry | Same result |
| ETag | Data integrity | MD5 hash |

---

## 🎯 Bài tập thực hành

1. Vẽ sequence diagram cho multipart upload flow
2. Liệt kê các trường hợp cần reconciliation
3. Tính bandwidth tiết kiệm được với multipart cho file 10GB, fail rate 5%
4. Thiết kế cache invalidation strategy cho CDN
