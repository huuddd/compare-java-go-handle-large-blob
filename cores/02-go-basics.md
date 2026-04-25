# Go Fundamentals - Kiến thức cơ bản

> 📚 Tài liệu theo phong cách Head First - học qua ví dụ thực tế từ project

## 1. Struct - "Bản thiết kế đối tượng"

### 🎯 So sánh với Java Class

```go
// Go: Struct
type FileService struct {
    fileStore    *store.FileStore
    partStore    *store.PartStore
    minioStorage *storage.MinioStorage
}

// Java tương đương
public class FileService {
    private FileStore fileStore;
    private PartStore partStore;
    private MinioStorage minioStorage;
}
```

### 📖 Khai báo Struct trong project

```go
type File struct {
    FileID      uuid.UUID  `json:"file_id" db:"file_id"`
    UserID      string     `json:"user_id" db:"user_id"`
    Filename    string     `json:"filename" db:"filename"`
    SizeBytes   int64      `json:"size_bytes" db:"size_bytes"`
    ContentType string     `json:"content_type" db:"content_type"`
    StorageKey  string     `json:"storage_key" db:"storage_key"`
    Status      FileStatus `json:"status" db:"status"`
    CreatedAt   time.Time  `json:"created_at" db:"created_at"`
    UpdatedAt   time.Time  `json:"updated_at" db:"updated_at"`
}
```

### 🏷️ Struct Tags - "Nhãn dán cho fields"

```go
type File struct {
    FileID uuid.UUID `json:"file_id" db:"file_id"`
    //                 ↑ JSON key     ↑ Database column
}

// Khi serialize JSON:
// {"file_id": "xxx", ...}  thay vì {"FileID": "xxx"}
```

### 🧠 Nhớ như thế này
> Struct = Class nhưng không có inheritance
> Struct tags = Annotation cho serialization

---

## 2. Interface - "Hợp đồng hành vi"

### 🎯 Khác biệt lớn với Java

```go
// Go: Implicit interface - không cần "implements"
type Storage interface {
    Upload(ctx context.Context, key string, data []byte) error
    Download(ctx context.Context, key string) ([]byte, error)
}

// Bất kỳ struct nào có đủ method → tự động implement
type MinioStorage struct { ... }

func (s *MinioStorage) Upload(ctx context.Context, key string, data []byte) error {
    // implementation
}

func (s *MinioStorage) Download(ctx context.Context, key string) ([]byte, error) {
    // implementation
}
// MinioStorage tự động implement Storage interface!
```

```java
// Java: Explicit interface - phải khai báo "implements"
public interface Storage {
    void upload(String key, byte[] data);
    byte[] download(String key);
}

public class MinioStorage implements Storage {  // Bắt buộc
    @Override
    public void upload(String key, byte[] data) { ... }
}
```

### 📖 Interface phổ biến

```go
// io.Reader - đọc data
type Reader interface {
    Read(p []byte) (n int, err error)
}

// io.Writer - ghi data
type Writer interface {
    Write(p []byte) (n int, err error)
}

// error - xử lý lỗi
type error interface {
    Error() string
}
```

### 🧠 Nhớ như thế này
> Go interface = Duck typing: "Nếu nó đi như vịt, kêu như vịt → nó là vịt"

---

## 3. Error Handling - "Lỗi là giá trị"

### 🎯 Triết lý Go: Explicit error handling

```go
// Go: Error là return value
func (s *FileService) GetFile(ctx context.Context, fileID uuid.UUID) (*model.File, error) {
    file, err := s.fileStore.FindByID(ctx, fileID)
    if err != nil {
        return nil, fmt.Errorf("find file: %w", err)  // Wrap error
    }
    return file, nil
}

// Caller phải xử lý error
file, err := service.GetFile(ctx, id)
if err != nil {
    log.Printf("Error: %v", err)
    return
}
// Sử dụng file
```

```java
// Java: Exception
public FileEntity getFile(UUID fileId) {
    return fileRepository.findById(fileId)
        .orElseThrow(() -> new RuntimeException("File not found"));
}

// Caller có thể "quên" xử lý
FileEntity file = service.getFile(id);  // Có thể throw!
```

### 📖 Error wrapping - Thêm context

```go
// Wrap error với context
if err != nil {
    return nil, fmt.Errorf("create file record: %w", err)
}

// Kết quả: "create file record: connection refused"
// Giúp debug dễ hơn!
```

### 📖 Custom error

```go
// Định nghĩa error type
type NotFoundError struct {
    Resource string
    ID       string
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s not found: %s", e.Resource, e.ID)
}

// Sử dụng
return nil, &NotFoundError{Resource: "file", ID: fileID.String()}
```

### 🧠 Nhớ như thế này
> Go: "Lỗi là công dân hạng nhất, phải xử lý ngay"
> Java: "Lỗi là exception, có thể bỏ qua (và hối hận sau)"

---

## 4. Pointer vs Value - "Địa chỉ vs Bản sao"

### 🎯 Khi nào dùng pointer?

```go
// Pointer receiver - có thể modify struct
func (s *FileService) UpdateStatus(ctx context.Context, fileID uuid.UUID, status FileStatus) error {
    // s là pointer, có thể thay đổi FileService
}

// Value receiver - chỉ đọc, không modify
func (f File) GetFullPath() string {
    return fmt.Sprintf("%s/%s", f.UserID, f.Filename)
}
```

### 📖 Quy tắc trong project

```go
// ✅ Dùng pointer khi:
// 1. Struct lớn (tránh copy)
func NewFileService(fileStore *store.FileStore) *FileService

// 2. Cần modify
func (s *FileService) UpdateStatus(...) error

// 3. Có thể nil
func (s *FileService) GetFile(...) (*model.File, error)

// ✅ Dùng value khi:
// 1. Struct nhỏ (int, string, small struct)
// 2. Immutable
type FileStatus string
```

### 🔄 So sánh với Java

| Go | Java |
|----|------|
| `*File` (pointer) | `File` (reference) |
| `File` (value/copy) | Không có tương đương |
| Explicit `&file` | Implicit reference |

### 🧠 Nhớ như thế này
> Pointer = Địa chỉ nhà (ai cũng đến được)
> Value = Bản photocopy (thay đổi không ảnh hưởng gốc)

---

## 5. Context - "Túi đựng metadata"

### 🎯 Tại sao cần Context?

```go
// Context mang theo:
// 1. Deadline/Timeout
// 2. Cancellation signal
// 3. Request-scoped values

func (s *FileService) CreateFile(ctx context.Context, ...) (*model.File, error) {
    // Kiểm tra context đã cancel chưa
    select {
    case <-ctx.Done():
        return nil, ctx.Err()
    default:
    }
    
    // Truyền context xuống database
    if err := s.fileStore.Create(ctx, file); err != nil {
        return nil, err
    }
}
```

### 📖 Tạo Context

```go
// Context với timeout
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()  // Quan trọng: cleanup resources

// Context với value
ctx = context.WithValue(ctx, "userID", "user123")
userID := ctx.Value("userID").(string)
```

### 📖 Context trong HTTP handler

```go
func (h *Handler) Upload(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()  // Context từ request
    
    // Nếu client disconnect → ctx.Done() được trigger
    file, err := h.service.CreateFile(ctx, ...)
}
```

### 🧠 Nhớ như thế này
> Context = Hộ chiếu của request - đi đâu cũng mang theo

---

## 6. Goroutine & Channel - "Concurrency đơn giản"

### 🎯 Goroutine - Lightweight thread

```go
// Chạy function trong goroutine mới
go func() {
    // Chạy song song
    processFile(file)
}()

// Trong project: Background job
go func() {
    ticker := time.NewTicker(5 * time.Minute)
    for range ticker.C {
        reconcileStuckFiles()
    }
}()
```

### 📖 Channel - Giao tiếp giữa goroutines

```go
// Tạo channel
results := make(chan *File, 10)  // Buffered channel

// Gửi vào channel
results <- file

// Nhận từ channel
file := <-results

// Đóng channel
close(results)
```

### 📖 Pattern: Worker pool

```go
func processFiles(files []*File) {
    jobs := make(chan *File, len(files))
    results := make(chan error, len(files))
    
    // Start 3 workers
    for w := 0; w < 3; w++ {
        go func() {
            for file := range jobs {
                err := process(file)
                results <- err
            }
        }()
    }
    
    // Send jobs
    for _, f := range files {
        jobs <- f
    }
    close(jobs)
    
    // Collect results
    for range files {
        if err := <-results; err != nil {
            log.Printf("Error: %v", err)
        }
    }
}
```

### 🧠 Nhớ như thế này
> Goroutine = Thread siêu nhẹ (có thể tạo hàng triệu)
> Channel = Ống nước nối các goroutine

---

## 7. Defer - "Dọn dẹp tự động"

### 🎯 Đảm bảo cleanup

```go
func (s *FileService) ProcessFile(ctx context.Context, fileID uuid.UUID) error {
    file, err := os.Open("temp.txt")
    if err != nil {
        return err
    }
    defer file.Close()  // Sẽ chạy khi function kết thúc
    
    // ... xử lý file
    // Dù return ở đâu, file.Close() vẫn được gọi
}
```

### 📖 Defer stack (LIFO)

```go
func example() {
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
}
// Output: 3, 2, 1 (ngược lại thứ tự khai báo)
```

### 📖 Defer với database transaction

```go
func (s *Store) WithTransaction(ctx context.Context, fn func(tx pgx.Tx) error) error {
    tx, err := s.pool.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx)  // Rollback nếu không commit
    
    if err := fn(tx); err != nil {
        return err
    }
    
    return tx.Commit(ctx)  // Commit thành công
}
```

### 🧠 Nhớ như thế này
> Defer = "Nhắc tôi làm việc này trước khi ra về"

---

## 8. Package & Import - "Tổ chức code"

### 📖 Cấu trúc project

```
large-blob-service/
├── cmd/
│   └── server/
│       └── main.go       // Entry point
├── internal/             // Private packages
│   ├── handler/          // HTTP handlers
│   ├── service/          // Business logic
│   ├── store/            // Database access
│   ├── storage/          // MinIO client
│   └── model/            // Data models
├── go.mod                // Dependencies
└── go.sum                // Checksums
```

### 📖 Import rules

```go
package service

import (
    // Standard library
    "context"
    "fmt"
    "time"
    
    // External packages
    "github.com/google/uuid"
    "github.com/minio/minio-go/v7"
    
    // Internal packages
    "github.com/yourname/large-blob-service/internal/model"
    "github.com/yourname/large-blob-service/internal/store"
)
```

### 📖 Visibility rules

```go
// Exported (public) - Viết hoa chữ cái đầu
type FileService struct { ... }
func (s *FileService) CreateFile(...) { ... }

// Unexported (private) - Viết thường chữ cái đầu
type fileHelper struct { ... }
func (s *FileService) validateInput(...) { ... }
```

### 🧠 Nhớ như thế này
> Viết hoa = Public
> Viết thường = Private

---

## 9. Slice & Map - "Collections cơ bản"

### 📖 Slice - Dynamic array

```go
// Khai báo
var parts []UploadPart
parts := make([]UploadPart, 0, 10)  // len=0, cap=10

// Append
parts = append(parts, newPart)

// Iterate
for i, part := range parts {
    fmt.Printf("Part %d: %s\n", i, part.ETag)
}

// Slice of slice
firstThree := parts[:3]
```

### 📖 Map - Key-value store

```go
// Khai báo
fileMap := make(map[uuid.UUID]*File)

// Set
fileMap[fileID] = file

// Get
file, exists := fileMap[fileID]
if !exists {
    return nil, errors.New("not found")
}

// Delete
delete(fileMap, fileID)

// Iterate
for id, file := range fileMap {
    fmt.Printf("%s: %s\n", id, file.Filename)
}
```

### 🔄 So sánh với Java

| Go | Java |
|----|------|
| `[]File` | `List<File>` |
| `map[string]File` | `Map<String, File>` |
| `append(slice, item)` | `list.add(item)` |
| `delete(map, key)` | `map.remove(key)` |

---

## 10. Testing - "Test đơn giản"

### 📖 Unit test

```go
// file_service_test.go
package service

import (
    "context"
    "testing"
)

func TestCreateFile(t *testing.T) {
    // Arrange
    service := NewFileService(mockStore, mockStorage)
    
    // Act
    file, err := service.CreateFile(context.Background(), "user1", "test.txt", "text/plain", 1024)
    
    // Assert
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if file.Filename != "test.txt" {
        t.Errorf("expected filename 'test.txt', got '%s'", file.Filename)
    }
}
```

### 📖 Table-driven tests

```go
func TestFileStatus(t *testing.T) {
    tests := []struct {
        name     string
        status   FileStatus
        expected bool
    }{
        {"pending is not complete", StatusPending, false},
        {"completed is complete", StatusCompleted, true},
        {"failed is not complete", StatusFailed, false},
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := tt.status.IsComplete()
            if result != tt.expected {
                t.Errorf("expected %v, got %v", tt.expected, result)
            }
        })
    }
}
```

### 📖 Run tests

```bash
# Run all tests
go test ./...

# Run with verbose
go test -v ./internal/service/...

# Run specific test
go test -run TestCreateFile ./internal/service/
```

---

## 📝 Tóm tắt so sánh Go vs Java

| Concept | Go | Java |
|---------|-----|------|
| Class | `struct` | `class` |
| Interface | Implicit | Explicit (`implements`) |
| Error | Return value | Exception |
| Null | `nil` | `null` |
| Generics | `[T any]` (Go 1.18+) | `<T>` |
| Visibility | Uppercase/lowercase | `public`/`private` |
| Dependency | `go.mod` | `pom.xml` |
| Concurrency | Goroutine + Channel | Thread + ExecutorService |

---

## 🎯 Bài tập thực hành

1. Đọc `file_service.go` và xác định các method với pointer receiver
2. Tìm tất cả các nơi sử dụng `context.Context`
3. Liệt kê các error được wrap với `fmt.Errorf`
4. Tìm các goroutine trong project (search `go func`)
