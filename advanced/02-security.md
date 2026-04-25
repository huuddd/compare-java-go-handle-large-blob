# Security Best Practices

> 📚 Bảo mật cho Large Blob Service trong môi trường production

## 1. Presigned URL Security - "Chữ ký an toàn"

### 🔐 Cách hoạt động

```
┌─────────────────────────────────────────────────────────────┐
│                 PRESIGNED URL SECURITY                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Secret Key (server-side only)                               │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  HMAC-SHA256(                                        │    │
│  │    key = DerivedSigningKey,                          │    │
│  │    message = StringToSign                            │    │
│  │  )                                                   │    │
│  └─────────────────────────────────────────────────────┘    │
│       │                                                      │
│       ▼                                                      │
│  Signature (included in URL)                                 │
│                                                              │
│  ⚠️ Secret key NEVER leaves server                          │
│  ⚠️ Signature cannot be forged without secret key           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Security Properties

| Property | Description | Implementation |
|----------|-------------|----------------|
| **Time-limited** | URL hết hạn sau X giây | `X-Amz-Expires=3600` |
| **Tamper-proof** | Sửa URL → signature invalid | HMAC verification |
| **Single-use** (optional) | Chỉ dùng được 1 lần | Add unique token |
| **Scoped** | Chỉ cho phép action cụ thể | PUT vs GET |

### 📖 Best Practices

```java
// ✅ Short expiry for uploads (1 hour)
.expiry(3600, TimeUnit.SECONDS)

// ✅ Longer expiry for downloads (24 hours)
.expiry(86400, TimeUnit.SECONDS)

// ✅ Content-Type restriction
.extraHeaders(Map.of("Content-Type", "application/pdf"))

// ❌ Don't use very long expiry
.expiry(30, TimeUnit.DAYS)  // Too long!
```

### 📖 URL Expiry Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    EXPIRY STRATEGY                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Upload URL:                                                 │
│  ├── Simple upload: 1 hour                                   │
│  ├── Multipart part: 1 hour                                  │
│  └── Resume URL: 1 hour (generate new on request)            │
│                                                              │
│  Download URL:                                               │
│  ├── Direct download: 24 hours                               │
│  ├── CDN URL: No expiry (cached)                             │
│  └── Sensitive files: 1 hour                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Authentication & Authorization

### 📖 API Authentication

```
┌─────────────────────────────────────────────────────────────┐
│                 AUTHENTICATION FLOW                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Client                    Server                            │
│    │                         │                               │
│    │  POST /api/login        │                               │
│    │  {username, password}   │                               │
│    │────────────────────────►│                               │
│    │                         │                               │
│    │  {access_token, ...}    │                               │
│    │◄────────────────────────│                               │
│    │                         │                               │
│    │  GET /api/uploads       │                               │
│    │  Authorization: Bearer  │                               │
│    │────────────────────────►│                               │
│    │                         │                               │
│    │  Verify JWT             │                               │
│    │  Extract user_id        │                               │
│    │                         │                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 JWT Token Structure

```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user123",
    "iat": 1704067200,
    "exp": 1704153600,
    "roles": ["user", "uploader"]
  },
  "signature": "..."
}
```

### 📖 Authorization Rules

```java
// File ownership check
public FileEntity getFile(UUID fileId, String currentUserId) {
    FileEntity file = fileRepository.findById(fileId)
        .orElseThrow(() -> new NotFoundException("File not found"));
    
    // ✅ Check ownership
    if (!file.getUserId().equals(currentUserId)) {
        throw new ForbiddenException("Access denied");
    }
    
    return file;
}
```

```go
// Go version
func (s *FileService) GetFile(ctx context.Context, fileID uuid.UUID, currentUserID string) (*model.File, error) {
    file, err := s.fileStore.FindByID(ctx, fileID)
    if err != nil {
        return nil, err
    }
    
    // Check ownership
    if file.UserID != currentUserID {
        return nil, ErrForbidden
    }
    
    return file, nil
}
```

---

## 3. Input Validation - "Không tin user input"

### 📖 File Upload Validation

```java
@PostMapping("/request")
public UploadResponse requestUpload(@Valid @RequestBody UploadRequest request) {
    // Validation annotations
}

public class UploadRequest {
    @NotBlank(message = "Filename is required")
    @Size(max = 255, message = "Filename too long")
    @Pattern(regexp = "^[a-zA-Z0-9._-]+$", message = "Invalid filename")
    private String filename;
    
    @NotNull
    @Min(value = 1, message = "Size must be positive")
    @Max(value = 10737418240L, message = "Max file size is 10GB")
    private Long sizeBytes;
    
    @NotBlank
    @Size(max = 100)
    private String contentType;
}
```

### 📖 Filename Sanitization

```java
// ❌ Dangerous - path traversal
String filename = "../../../etc/passwd";

// ✅ Sanitize filename
public String sanitizeFilename(String filename) {
    // Remove path separators
    String sanitized = filename.replaceAll("[/\\\\]", "");
    
    // Remove null bytes
    sanitized = sanitized.replace("\0", "");
    
    // Limit length
    if (sanitized.length() > 255) {
        sanitized = sanitized.substring(0, 255);
    }
    
    // Ensure not empty
    if (sanitized.isEmpty()) {
        sanitized = "unnamed";
    }
    
    return sanitized;
}
```

### 📖 Content-Type Validation

```java
private static final Set<String> ALLOWED_CONTENT_TYPES = Set.of(
    "application/pdf",
    "image/jpeg",
    "image/png",
    "application/zip",
    "video/mp4"
);

public void validateContentType(String contentType) {
    if (!ALLOWED_CONTENT_TYPES.contains(contentType)) {
        throw new BadRequestException("Content type not allowed: " + contentType);
    }
}
```

---

## 4. Rate Limiting - "Chống abuse"

### 📖 Rate Limit Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    RATE LIMITING                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Endpoint                    Limit                           │
│  ─────────────────────────────────────────────────────────  │
│  POST /uploads/request       10 requests/minute/user         │
│  POST /multipart/initiate    5 requests/minute/user          │
│  GET /downloads/*            100 requests/minute/user        │
│  POST /naive/upload          2 requests/minute/user          │
│                                                              │
│  Global limits:                                              │
│  - Max concurrent uploads per user: 5                        │
│  - Max total storage per user: 100GB                         │
│  - Max file size: 10GB                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Implementation (Java)

```java
@Component
public class RateLimitFilter implements Filter {
    
    private final RateLimiter rateLimiter;  // Guava or Bucket4j
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
        String userId = extractUserId(request);
        
        if (!rateLimiter.tryAcquire(userId)) {
            HttpServletResponse httpResponse = (HttpServletResponse) response;
            httpResponse.setStatus(429);  // Too Many Requests
            httpResponse.setHeader("Retry-After", "60");
            return;
        }
        
        chain.doFilter(request, response);
    }
}
```

### 📖 Implementation (Go)

```go
import "golang.org/x/time/rate"

type RateLimiter struct {
    limiters map[string]*rate.Limiter
    mu       sync.RWMutex
}

func (rl *RateLimiter) Allow(userID string) bool {
    rl.mu.Lock()
    defer rl.mu.Unlock()
    
    limiter, exists := rl.limiters[userID]
    if !exists {
        // 10 requests per minute
        limiter = rate.NewLimiter(rate.Every(6*time.Second), 10)
        rl.limiters[userID] = limiter
    }
    
    return limiter.Allow()
}
```

---

## 5. Secrets Management - "Bảo vệ credentials"

### 📖 Environment Variables

```yaml
# docker-compose.yml
app:
  environment:
    # ❌ Don't hardcode secrets
    # MINIO_SECRET_KEY: "mysecretkey"
    
    # ✅ Use environment variables
    MINIO_SECRET_KEY: ${MINIO_SECRET_KEY}
    DATABASE_PASSWORD: ${DATABASE_PASSWORD}
```

```bash
# .env file (not committed to git)
MINIO_SECRET_KEY=supersecretkey123
DATABASE_PASSWORD=dbpassword456
```

### 📖 .gitignore

```gitignore
# Secrets
.env
*.pem
*.key
secrets/

# IDE
.idea/
.vscode/

# Build
target/
dist/
```

### 📖 Production Secrets

```
┌─────────────────────────────────────────────────────────────┐
│                 SECRETS MANAGEMENT                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Development:                                                │
│  └── .env file (local only)                                  │
│                                                              │
│  Staging/Production:                                         │
│  ├── AWS Secrets Manager                                     │
│  ├── HashiCorp Vault                                         │
│  ├── Kubernetes Secrets                                      │
│  └── Cloud provider secret management                        │
│                                                              │
│  Best practices:                                             │
│  ├── Rotate secrets regularly                                │
│  ├── Use different secrets per environment                   │
│  ├── Audit secret access                                     │
│  └── Never log secrets                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. CORS Configuration - "Cross-Origin Security"

### 📖 CORS Headers

```java
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            // ✅ Specific origins in production
            .allowedOrigins("https://myapp.com", "https://admin.myapp.com")
            
            // ❌ Don't use in production
            // .allowedOrigins("*")
            
            .allowedMethods("GET", "POST", "PUT", "DELETE")
            .allowedHeaders("Authorization", "Content-Type")
            .allowCredentials(true)
            .maxAge(3600);
    }
}
```

### 📖 MinIO CORS

```bash
# Set CORS for MinIO bucket
mc admin config set myminio api cors_allow_origin="https://myapp.com"
```

---

## 7. Logging & Audit - "Theo dõi hoạt động"

### 📖 Security Logging

```java
@Slf4j
@Service
public class UploadService {
    
    public UploadResponse requestUpload(UploadRequest request, String userId) {
        // ✅ Log security-relevant events
        log.info("Upload requested: user={}, filename={}, size={}",
            userId, request.getFilename(), request.getSizeBytes());
        
        // ... process
        
        log.info("Upload initiated: user={}, fileId={}", userId, fileId);
        return response;
    }
    
    public void deleteFile(UUID fileId, String userId) {
        // ✅ Log destructive actions
        log.warn("File deletion: user={}, fileId={}", userId, fileId);
        
        // ... delete
    }
}
```

### 📖 Audit Trail

```sql
-- Audit log table
CREATE TABLE audit_logs (
    id          BIGSERIAL PRIMARY KEY,
    timestamp   TIMESTAMPTZ DEFAULT NOW(),
    user_id     VARCHAR(255) NOT NULL,
    action      VARCHAR(50) NOT NULL,
    resource    VARCHAR(100) NOT NULL,
    resource_id VARCHAR(255),
    ip_address  INET,
    user_agent  TEXT,
    details     JSONB
);

-- Index for queries
CREATE INDEX idx_audit_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_timestamp ON audit_logs(timestamp);
CREATE INDEX idx_audit_action ON audit_logs(action);
```

### 📖 What to Log

| Event | Log Level | Details |
|-------|-----------|---------|
| Login success | INFO | user_id, ip |
| Login failure | WARN | username, ip, reason |
| Upload initiated | INFO | user_id, filename, size |
| Upload completed | INFO | user_id, file_id |
| File deleted | WARN | user_id, file_id |
| Access denied | WARN | user_id, resource, reason |
| Rate limit hit | WARN | user_id, endpoint |

---

## 8. HTTPS & TLS - "Mã hóa truyền tải"

### 📖 Production Setup

```nginx
# nginx.conf
server {
    listen 443 ssl http2;
    server_name myapp.com;
    
    ssl_certificate /etc/ssl/certs/myapp.crt;
    ssl_certificate_key /etc/ssl/private/myapp.key;
    
    # Modern TLS configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=63072000" always;
    
    # Other security headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name myapp.com;
    return 301 https://$server_name$request_uri;
}
```

---

## 9. Security Checklist

### 📋 Pre-Production Checklist

```
┌─────────────────────────────────────────────────────────────┐
│                 SECURITY CHECKLIST                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Authentication & Authorization                              │
│  □ JWT/OAuth2 implemented                                    │
│  □ File ownership verified                                   │
│  □ Admin endpoints protected                                 │
│                                                              │
│  Input Validation                                            │
│  □ Filename sanitized                                        │
│  □ File size limits enforced                                 │
│  □ Content-type whitelist                                    │
│                                                              │
│  Secrets                                                     │
│  □ No hardcoded credentials                                  │
│  □ .env not in git                                           │
│  □ Production secrets in vault                               │
│                                                              │
│  Network                                                     │
│  □ HTTPS enabled                                             │
│  □ CORS configured properly                                  │
│  □ Rate limiting enabled                                     │
│                                                              │
│  Logging                                                     │
│  □ Security events logged                                    │
│  □ No secrets in logs                                        │
│  □ Audit trail implemented                                   │
│                                                              │
│  Infrastructure                                              │
│  □ Database not exposed publicly                             │
│  □ MinIO not exposed publicly                                │
│  □ Firewall rules configured                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Tóm tắt

| Security Area | Key Practice |
|---------------|--------------|
| Presigned URL | Short expiry, HMAC signature |
| Authentication | JWT tokens, ownership check |
| Input Validation | Sanitize, whitelist, limit |
| Rate Limiting | Per-user, per-endpoint |
| Secrets | Environment variables, vault |
| CORS | Specific origins only |
| Logging | Audit trail, no secrets |
| Transport | HTTPS, TLS 1.2+ |

---

## 🎯 Bài tập thực hành

1. Implement JWT authentication cho upload endpoint
2. Add rate limiting middleware
3. Create audit log table và log upload events
4. Configure HTTPS với self-signed certificate
5. Review code để tìm security vulnerabilities
