# So sánh cấu trúc Code - Java vs Go

> 📚 Phân tích chi tiết cách tổ chức code trong hai implementation

## 1. Entry Point - "Điểm khởi đầu"

### 📖 Java

```java
// LargeBlobServiceApplication.java
@SpringBootApplication
public class LargeBlobServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(LargeBlobServiceApplication.class, args);
    }
}
```

**Đặc điểm:**
- `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`
- Spring tự động scan và wire tất cả components
- Auto-configuration dựa trên dependencies trong `pom.xml`

### 📖 Go

```go
// cmd/server/main.go
func main() {
    // Load config
    cfg := config.Load()
    
    // Initialize database
    pool, err := pgxpool.New(context.Background(), cfg.DatabaseURL)
    if err != nil {
        log.Fatal(err)
    }
    defer pool.Close()
    
    // Initialize stores
    fileStore := store.NewFileStore(pool)
    partStore := store.NewPartStore(pool)
    
    // Initialize storage
    minioStorage, err := storage.NewMinioStorage(cfg.MinioEndpoint, cfg.MinioAccessKey, cfg.MinioSecretKey, cfg.MinioBucket)
    if err != nil {
        log.Fatal(err)
    }
    
    // Initialize service
    fileService := service.NewFileService(fileStore, partStore, minioStorage)
    
    // Initialize handlers
    handler := handler.NewHandler(fileService, minioStorage)
    
    // Setup router
    r := chi.NewRouter()
    r.Use(middleware.Logger)
    r.Mount("/api/v1", handler.Routes())
    
    // Start server
    log.Printf("Server starting on :%s", cfg.ServerPort)
    http.ListenAndServe(":"+cfg.ServerPort, r)
}
```

**Đặc điểm:**
- Manual dependency wiring
- Explicit initialization order
- No magic, everything visible

### 📖 So sánh

| Aspect | Java | Go |
|--------|------|-----|
| **Boilerplate** | Minimal (annotations) | More explicit |
| **Visibility** | Hidden (auto-config) | Everything visible |
| **Flexibility** | Convention over config | Full control |
| **Debugging** | Harder (magic) | Easier (explicit) |

---

## 2. Dependency Injection - "Tiêm phụ thuộc"

### 📖 Java (Spring IoC)

```java
@Service
@RequiredArgsConstructor  // Lombok generates constructor
public class UploadService {
    
    // Spring automatically injects these
    private final FileRepository fileRepository;
    private final MinioService minioService;
    private final Counter uploadCounter;
    
    // No need to manually create instances
}

@Configuration
public class MetricsConfig {
    
    @Bean  // Register as Spring Bean
    public Counter uploadCounter(MeterRegistry registry) {
        return Counter.builder("uploads.total")
            .description("Total upload requests")
            .register(registry);
    }
}
```

**Flow:**
```
1. Spring scans for @Component, @Service, @Repository
2. Creates instances (Beans)
3. Resolves dependencies via constructor
4. Injects dependencies automatically
```

### 📖 Go (Manual Wiring)

```go
// Constructor function
func NewFileService(fileStore *store.FileStore, partStore *store.PartStore, minioStorage *storage.MinioStorage) *FileService {
    return &FileService{
        fileStore:    fileStore,
        partStore:    partStore,
        minioStorage: minioStorage,
    }
}

// In main.go - manual wiring
func main() {
    // Create dependencies in order
    pool := createPool()
    fileStore := store.NewFileStore(pool)
    partStore := store.NewPartStore(pool)
    minioStorage := storage.NewMinioStorage(...)
    
    // Inject dependencies manually
    fileService := service.NewFileService(fileStore, partStore, minioStorage)
}
```

**Flow:**
```
1. Create dependencies in correct order
2. Pass to constructor explicitly
3. No framework magic
```

### 📖 So sánh

| Aspect | Spring DI | Go Manual |
|--------|-----------|-----------|
| **Setup** | Annotations | Constructor calls |
| **Testability** | Mock beans | Pass mock directly |
| **Compile-time check** | No | Yes |
| **Learning curve** | Steep | Simple |
| **Flexibility** | Scopes, profiles | Full control |

---

## 3. HTTP Handlers - "Xử lý HTTP"

### 📖 Java (Spring MVC)

```java
@RestController
@RequestMapping("/api/v1/uploads")
@RequiredArgsConstructor
public class UploadController {
    
    private final UploadService uploadService;
    
    @PostMapping("/request")
    public ResponseEntity<UploadResponse> requestUpload(
            @Valid @RequestBody UploadRequest request) {
        
        UploadResponse response = uploadService.requestUpload(request);
        return ResponseEntity.ok(response);
    }
    
    @PostMapping("/{fileId}/complete")
    public ResponseEntity<FileResponse> completeUpload(
            @PathVariable UUID fileId) {
        
        FileResponse response = uploadService.completeUpload(fileId);
        return ResponseEntity.ok(response);
    }
    
    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ErrorResponse> handleError(RuntimeException e) {
        return ResponseEntity.badRequest()
            .body(new ErrorResponse(e.getMessage()));
    }
}
```

### 📖 Go (Chi Router)

```go
type Handler struct {
    fileService  *service.FileService
    minioStorage *storage.MinioStorage
}

func NewHandler(fileService *service.FileService, minioStorage *storage.MinioStorage) *Handler {
    return &Handler{
        fileService:  fileService,
        minioStorage: minioStorage,
    }
}

func (h *Handler) Routes() chi.Router {
    r := chi.NewRouter()
    
    r.Route("/direct", func(r chi.Router) {
        r.Post("/initiate", h.InitiateDirectUpload)
        r.Post("/complete/{fileId}", h.CompleteDirectUpload)
    })
    
    return r
}

func (h *Handler) InitiateDirectUpload(w http.ResponseWriter, r *http.Request) {
    var req InitiateRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    
    // Validate
    if req.Filename == "" {
        http.Error(w, "filename required", http.StatusBadRequest)
        return
    }
    
    // Process
    file, err := h.fileService.CreateFile(r.Context(), req.UserID, req.Filename, req.ContentType, req.SizeBytes)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    // Response
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(file)
}
```

### 📖 So sánh

| Aspect | Spring MVC | Chi |
|--------|------------|-----|
| **Routing** | Annotations | Explicit routes |
| **Validation** | Bean Validation | Manual |
| **Serialization** | Automatic | Manual json.Encode |
| **Error handling** | @ExceptionHandler | Manual http.Error |
| **Path params** | @PathVariable | chi.URLParam |

---

## 4. Data Access Layer - "Truy cập dữ liệu"

### 📖 Java (JPA Repository)

```java
// Interface only - Spring generates implementation
@Repository
public interface FileRepository extends JpaRepository<FileEntity, UUID> {
    
    // Query from method name
    Optional<FileEntity> findByStorageKey(String storageKey);
    
    // Custom query
    @Query("SELECT f FROM FileEntity f WHERE f.status IN :statuses AND f.createdAt < :before")
    List<FileEntity> findStaleFiles(
        @Param("statuses") List<FileStatus> statuses,
        @Param("before") OffsetDateTime before
    );
}

// Entity
@Entity
@Table(name = "files")
@Data
@Builder
public class FileEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID fileId;
    
    @Column(nullable = false)
    private String filename;
    
    @Enumerated(EnumType.STRING)
    private FileStatus status;
    
    @CreationTimestamp
    private LocalDateTime createdAt;
}
```

### 📖 Go (Raw SQL with pgx)

```go
type FileStore struct {
    pool *pgxpool.Pool
}

func NewFileStore(pool *pgxpool.Pool) *FileStore {
    return &FileStore{pool: pool}
}

func (s *FileStore) Create(ctx context.Context, file *model.File) error {
    query := `
        INSERT INTO files (file_id, user_id, filename, size_bytes, content_type, storage_key, status, created_at, updated_at)
        VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)
    `
    
    _, err := s.pool.Exec(ctx, query,
        file.FileID, file.UserID, file.Filename, file.SizeBytes,
        file.ContentType, file.StorageKey, file.Status,
        file.CreatedAt, file.UpdatedAt,
    )
    return err
}

func (s *FileStore) FindByID(ctx context.Context, fileID uuid.UUID) (*model.File, error) {
    query := `
        SELECT file_id, user_id, filename, size_bytes, content_type, 
               storage_key, status, upload_id, created_at, updated_at
        FROM files
        WHERE file_id = $1
    `
    
    var file model.File
    err := s.pool.QueryRow(ctx, query, fileID).Scan(
        &file.FileID, &file.UserID, &file.Filename, &file.SizeBytes,
        &file.ContentType, &file.StorageKey, &file.Status,
        &file.UploadID, &file.CreatedAt, &file.UpdatedAt,
    )
    
    if err == pgx.ErrNoRows {
        return nil, ErrNotFound
    }
    return &file, err
}

func (s *FileStore) FindStuckFiles(ctx context.Context, before time.Time) ([]*model.File, error) {
    query := `
        SELECT file_id, user_id, filename, size_bytes, content_type, 
               storage_key, status, upload_id, created_at, updated_at
        FROM files
        WHERE status IN ('PENDING', 'UPLOADING')
        AND created_at < $1
    `
    
    rows, err := s.pool.Query(ctx, query, before)
    if err != nil {
        return nil, err
    }
    defer rows.Close()
    
    var files []*model.File
    for rows.Next() {
        var file model.File
        err := rows.Scan(
            &file.FileID, &file.UserID, &file.Filename, &file.SizeBytes,
            &file.ContentType, &file.StorageKey, &file.Status,
            &file.UploadID, &file.CreatedAt, &file.UpdatedAt,
        )
        if err != nil {
            return nil, err
        }
        files = append(files, &file)
    }
    
    return files, nil
}

// Model
type File struct {
    FileID      uuid.UUID  `json:"file_id" db:"file_id"`
    UserID      string     `json:"user_id" db:"user_id"`
    Filename    string     `json:"filename" db:"filename"`
    SizeBytes   int64      `json:"size_bytes" db:"size_bytes"`
    ContentType string     `json:"content_type" db:"content_type"`
    StorageKey  string     `json:"storage_key" db:"storage_key"`
    Status      FileStatus `json:"status" db:"status"`
    UploadID    string     `json:"upload_id,omitempty" db:"upload_id"`
    CreatedAt   time.Time  `json:"created_at" db:"created_at"`
    UpdatedAt   time.Time  `json:"updated_at" db:"updated_at"`
}
```

### 📖 So sánh

| Aspect | JPA | Raw SQL |
|--------|-----|---------|
| **Code amount** | Less | More |
| **Query control** | Limited | Full |
| **Performance** | Good (with tuning) | Optimal |
| **N+1 problem** | Possible | Avoided |
| **Learning curve** | Steep | Gentle |
| **Debugging** | Harder | Easier |
| **Type safety** | Compile-time | Runtime |

---

## 5. Configuration - "Cấu hình"

### 📖 Java (application.yml)

```yaml
# application.yml
server:
  port: 8081

spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:5432/blobservice
    username: ${DB_USER:blobuser}
    password: ${DB_PASSWORD:blobpass}
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

minio:
  endpoint: ${MINIO_ENDPOINT:http://localhost:9000}
  access-key: ${MINIO_ACCESS_KEY:minioadmin}
  secret-key: ${MINIO_SECRET_KEY:minioadmin}
  bucket: ${MINIO_BUCKET:uploads}

upload:
  multipart-threshold: 104857600  # 100MB
```

```java
// Inject config values
@Value("${minio.endpoint}")
private String endpoint;

@Value("${upload.multipart-threshold:104857600}")
private long multipartThreshold;
```

### 📖 Go (Environment Variables)

```go
// config/config.go
type Config struct {
    DatabaseURL     string
    MinioEndpoint   string
    MinioAccessKey  string
    MinioSecretKey  string
    MinioBucket     string
    ServerPort      string
}

func Load() *Config {
    return &Config{
        DatabaseURL:    getEnv("DATABASE_URL", "postgres://postgres:postgres@localhost:5432/largeblob"),
        MinioEndpoint:  getEnv("MINIO_ENDPOINT", "localhost:9000"),
        MinioAccessKey: getEnv("MINIO_ACCESS_KEY", "minioadmin"),
        MinioSecretKey: getEnv("MINIO_SECRET_KEY", "minioadmin"),
        MinioBucket:    getEnv("MINIO_BUCKET", "uploads"),
        ServerPort:     getEnv("SERVER_PORT", "8080"),
    }
}

func getEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
}
```

### 📖 So sánh

| Aspect | Spring Config | Go Env |
|--------|---------------|--------|
| **Format** | YAML/Properties | Environment |
| **Profiles** | Built-in | Manual |
| **Type safety** | @ConfigurationProperties | Manual parsing |
| **Validation** | Bean Validation | Manual |
| **Complexity** | More features | Simple |

---

## 6. Testing - "Kiểm thử"

### 📖 Java (JUnit + Mockito)

```java
@ExtendWith(MockitoExtension.class)
class UploadServiceTest {
    
    @Mock
    private FileRepository fileRepository;
    
    @Mock
    private MinioService minioService;
    
    @InjectMocks
    private UploadService uploadService;
    
    @Test
    void requestUpload_shouldCreateFileRecord() {
        // Arrange
        UploadRequest request = UploadRequest.builder()
            .filename("test.pdf")
            .sizeBytes(1024L)
            .userId("user1")
            .build();
        
        when(fileRepository.save(any())).thenAnswer(inv -> {
            FileEntity file = inv.getArgument(0);
            file.setFileId(UUID.randomUUID());
            return file;
        });
        
        when(minioService.generatePresignedPutUrl(any(), any()))
            .thenReturn("http://minio/presigned-url");
        
        // Act
        UploadResponse response = uploadService.requestUpload(request);
        
        // Assert
        assertNotNull(response.getFileId());
        assertEquals("http://minio/presigned-url", response.getUploadUrl());
        verify(fileRepository).save(any());
    }
}
```

### 📖 Go (testing + testify)

```go
func TestFileService_CreateFile(t *testing.T) {
    // Setup mock
    mockStore := &MockFileStore{}
    mockStorage := &MockMinioStorage{}
    
    service := NewFileService(mockStore, nil, mockStorage)
    
    // Test
    ctx := context.Background()
    file, err := service.CreateFile(ctx, "user1", "test.pdf", "application/pdf", 1024)
    
    // Assert
    assert.NoError(t, err)
    assert.NotNil(t, file)
    assert.Equal(t, "test.pdf", file.Filename)
    assert.Equal(t, model.StatusPending, file.Status)
}

// Table-driven test
func TestFileStatus_IsComplete(t *testing.T) {
    tests := []struct {
        name     string
        status   FileStatus
        expected bool
    }{
        {"pending", StatusPending, false},
        {"uploading", StatusUploading, false},
        {"completed", StatusCompleted, true},
        {"failed", StatusFailed, false},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := tt.status.IsComplete()
            assert.Equal(t, tt.expected, result)
        })
    }
}
```

### 📖 So sánh

| Aspect | JUnit/Mockito | Go testing |
|--------|---------------|------------|
| **Mocking** | Mockito annotations | Manual/interfaces |
| **Assertions** | AssertJ/JUnit | testify/assert |
| **Table tests** | @ParameterizedTest | Native pattern |
| **Coverage** | JaCoCo | go test -cover |
| **Integration** | @SpringBootTest | Manual setup |

---

## 7. Project Files Comparison

### 📖 Build Files

**Java (pom.xml)**
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>io.minio</groupId>
        <artifactId>minio</artifactId>
        <version>8.5.9</version>
    </dependency>
</dependencies>
```

**Go (go.mod)**
```go
module github.com/yourname/large-blob-service

go 1.22

require (
    github.com/go-chi/chi/v5 v5.0.12
    github.com/jackc/pgx/v5 v5.5.5
    github.com/minio/minio-go/v7 v7.0.69
)
```

### 📖 Dockerfile

**Java**
```dockerfile
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
# Image size: ~200MB
```

**Go**
```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 go build -o server ./cmd/server

FROM alpine:3.19
COPY --from=builder /app/server /server
EXPOSE 8080
CMD ["/server"]
# Image size: ~15MB
```

---

## 📝 Tóm tắt

| Component | Java | Go |
|-----------|------|-----|
| **Entry point** | Annotation-based | Explicit main() |
| **DI** | Spring IoC | Manual wiring |
| **HTTP** | Spring MVC | Chi Router |
| **Database** | JPA Repository | Raw SQL |
| **Config** | YAML + @Value | Environment vars |
| **Testing** | JUnit + Mockito | testing + testify |
| **Build** | Maven (pom.xml) | go.mod |
| **Image size** | ~200MB | ~15MB |

---

## 🎯 Bài tập thực hành

1. Trace request flow từ controller đến database trong cả hai implementations
2. So sánh cách handle errors giữa Java và Go
3. Viết unit test cho một service method trong cả hai ngôn ngữ
4. Đo thời gian build và startup của cả hai projects
