# Java Fundamentals - Kiến thức cơ bản

> 📚 Tài liệu theo phong cách Head First - học qua ví dụ thực tế từ project

## 1. Annotations - "Nhãn dán thông minh"

### 🎯 Vấn đề
Làm sao để Spring biết class nào là Service, class nào là Controller?

### 💡 Giải pháp: Annotations

```java
@Service                    // "Tôi là Service!"
@RequiredArgsConstructor    // "Tự tạo constructor cho tôi!"
@Slf4j                      // "Cho tôi logger!"
public class UploadService {
    // ...
}
```

### 📖 Các Annotation quan trọng trong project

| Annotation | Ý nghĩa | Ví dụ |
|------------|---------|-------|
| `@Service` | Đánh dấu class là business logic | `UploadService` |
| `@Controller` | Xử lý HTTP request | `UploadController` |
| `@Repository` | Truy cập database | `FileRepository` |
| `@Transactional` | Quản lý transaction | `requestUpload()` |
| `@Value` | Inject config value | `@Value("${upload.threshold}")` |

### 🧠 Nhớ như thế này
> Annotation = Post-it note cho Spring đọc
> Spring scan code, thấy annotation → biết phải làm gì

---

## 2. Dependency Injection - "Tiêm thuốc tự động"

### 🎯 Vấn đề
```java
// ❌ Cách cũ - tự tạo dependency
public class UploadService {
    private FileRepository repo = new FileRepository(); // Khó test!
}
```

### 💡 Giải pháp: Constructor Injection

```java
// ✅ Cách đúng - Spring inject cho bạn
@Service
@RequiredArgsConstructor  // Lombok tạo constructor
public class UploadService {
    private final FileRepository fileRepository;  // Spring inject
    private final MinioService minioService;      // Spring inject
}
```

### 🔄 Flow hoạt động

```
1. Spring khởi động
   ↓
2. Scan tìm @Service, @Repository, @Controller
   ↓
3. Tạo instance (Bean) cho mỗi class
   ↓
4. Inject dependency qua constructor
   ↓
5. Sẵn sàng sử dụng!
```

### 🧠 Nhớ như thế này
> DI = Bạn khai báo "tôi cần gì", Spring lo việc "tạo và đưa cho bạn"

---

## 3. Builder Pattern - "Xây nhà từng viên gạch"

### 🎯 Vấn đề
```java
// ❌ Constructor dài dòng, dễ nhầm thứ tự
FileEntity file = new FileEntity(
    "user1", "test.pdf", 1024, "application/pdf", 
    "key", FileStatus.PENDING, null, null
);
```

### 💡 Giải pháp: Builder Pattern (Lombok)

```java
// ✅ Rõ ràng, dễ đọc
FileEntity file = FileEntity.builder()
    .userId("user1")
    .filename("test.pdf")
    .sizeBytes(1024)
    .contentType("application/pdf")
    .storageKey(storageKey)
    .status(FileStatus.PENDING)
    .build();
```

### 📝 Cách khai báo

```java
@Builder  // Lombok tạo builder
@Data     // Lombok tạo getter/setter
public class FileEntity {
    private String userId;
    private String filename;
    // ...
}
```

### 🧠 Nhớ như thế này
> Builder = Menu order - chọn món nào thì gọi món đó

---

## 4. Optional - "Có thể có, có thể không"

### 🎯 Vấn đề
```java
// ❌ NullPointerException chờ bạn!
FileEntity file = fileRepository.findById(id);
file.getFilename();  // 💥 Nếu file = null
```

### 💡 Giải pháp: Optional

```java
// ✅ An toàn với Optional
FileEntity file = fileRepository.findById(fileId)
    .orElseThrow(() -> new RuntimeException("File not found: " + fileId));
```

### 📖 Các cách xử lý Optional

```java
Optional<FileEntity> optFile = fileRepository.findById(id);

// Cách 1: Throw exception nếu không có
FileEntity file = optFile.orElseThrow(() -> new NotFoundException());

// Cách 2: Trả về giá trị mặc định
FileEntity file = optFile.orElse(defaultFile);

// Cách 3: Kiểm tra trước
if (optFile.isPresent()) {
    FileEntity file = optFile.get();
}

// Cách 4: Functional style
optFile.ifPresent(file -> processFile(file));
```

### 🧠 Nhớ như thế này
> Optional = Hộp quà - phải mở ra mới biết có gì bên trong

---

## 5. Stream API - "Dây chuyền xử lý"

### 🎯 Vấn đề
```java
// ❌ Vòng lặp truyền thống - dài dòng
List<String> result = new ArrayList<>();
for (UploadPart part : parts) {
    if (part.getEtag() != null) {
        result.add(part.getEtag());
    }
}
```

### 💡 Giải pháp: Stream API

```java
// ✅ Functional style - gọn gàng
List<String> etags = parts.stream()
    .filter(part -> part.getEtag() != null)
    .map(UploadPart::getEtag)
    .collect(Collectors.toList());
```

### 📖 Các operation phổ biến

```java
// Filter - Lọc
.filter(file -> file.getStatus() == PENDING)

// Map - Biến đổi
.map(file -> file.getFilename())
.map(FileEntity::getFilename)  // Method reference

// Collect - Thu thập kết quả
.collect(Collectors.toList())
.collect(Collectors.toMap(f -> f.getId(), f -> f))

// Count - Đếm
.count()

// FindFirst - Lấy phần tử đầu
.findFirst()
```

### 🧠 Nhớ như thế này
> Stream = Băng chuyền nhà máy: Input → Xử lý → Output

---

## 6. JPA/Hibernate - "ORM tự động"

### 🎯 Vấn đề
Viết SQL thủ công cho mọi thao tác CRUD?

### 💡 Giải pháp: JPA Repository

```java
// Chỉ cần khai báo interface
public interface FileRepository extends JpaRepository<FileEntity, UUID> {
    
    // Spring tự tạo query từ tên method!
    Optional<FileEntity> findByStorageKey(String storageKey);
    
    List<FileEntity> findByStatusAndCreatedAtBefore(
        FileStatus status, 
        LocalDateTime before
    );
}
```

### 📖 Entity mapping

```java
@Entity
@Table(name = "files")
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

### 🔄 Query method naming

| Method name | Generated SQL |
|-------------|---------------|
| `findByStatus(s)` | `WHERE status = s` |
| `findByStatusAndUserId(s, u)` | `WHERE status = s AND user_id = u` |
| `findByCreatedAtBefore(d)` | `WHERE created_at < d` |
| `countByStatus(s)` | `SELECT COUNT(*) WHERE status = s` |

### 🧠 Nhớ như thế này
> JPA = Phiên dịch viên Java ↔ SQL

---

## 7. Transaction Management - "Tất cả hoặc không gì cả"

### 🎯 Vấn đề
```java
// Nếu bước 2 fail, bước 1 đã save rồi → Data inconsistent!
fileRepository.save(file);      // Bước 1: OK
minioService.upload(data);      // Bước 2: FAIL!
```

### 💡 Giải pháp: @Transactional

```java
@Transactional  // Rollback nếu có exception
public UploadResponse requestUpload(UploadRequest request) {
    FileEntity file = FileEntity.builder()...build();
    file = fileRepository.save(file);  // Chưa commit
    
    String url = minioService.generateUrl(file.getStorageKey());
    // Nếu fail ở đây → rollback save ở trên
    
    return response;  // Commit khi method kết thúc thành công
}
```

### 📖 Các thuộc tính quan trọng

```java
// Chỉ đọc - tối ưu performance
@Transactional(readOnly = true)
public FileEntity getFile(UUID id) { ... }

// Rollback cho checked exception
@Transactional(rollbackFor = Exception.class)
public void process() throws Exception { ... }

// Propagation - transaction lồng nhau
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void auditLog() { ... }
```

### 🧠 Nhớ như thế này
> Transaction = Ctrl+Z cho database

---

## 8. Lombok - "Viết ít, làm nhiều"

### 📖 Các annotation Lombok trong project

```java
@Data           // Getter + Setter + toString + equals + hashCode
@Builder        // Builder pattern
@NoArgsConstructor  // Constructor không tham số
@AllArgsConstructor // Constructor đầy đủ tham số
@RequiredArgsConstructor // Constructor cho final fields
@Slf4j          // Logger: log.info(), log.error()
@Value          // Immutable class (final fields, no setters)
```

### 🔄 Trước và sau Lombok

```java
// ❌ Không có Lombok - 50+ dòng
public class FileEntity {
    private String filename;
    private long sizeBytes;
    
    public String getFilename() { return filename; }
    public void setFilename(String f) { this.filename = f; }
    public long getSizeBytes() { return sizeBytes; }
    public void setSizeBytes(long s) { this.sizeBytes = s; }
    // ... toString, equals, hashCode
}

// ✅ Có Lombok - 5 dòng
@Data
public class FileEntity {
    private String filename;
    private long sizeBytes;
}
```

---

## 9. Enum - "Tập hợp giá trị cố định"

### 💡 Sử dụng trong project

```java
public enum FileStatus {
    PENDING,    // Chờ upload
    UPLOADING,  // Đang upload
    COMPLETED,  // Hoàn thành
    FAILED      // Thất bại
}

// Sử dụng
if (file.getStatus() == FileStatus.COMPLETED) {
    // ...
}
```

### 📖 Enum với JPA

```java
@Entity
public class FileEntity {
    @Enumerated(EnumType.STRING)  // Lưu dạng text: "PENDING"
    private FileStatus status;
    
    // Hoặc
    @Enumerated(EnumType.ORDINAL) // Lưu dạng số: 0, 1, 2
    private FileStatus status;
}
```

### 🧠 Nhớ như thế này
> Enum = Dropdown list trong code

---

## 10. Exception Handling - "Xử lý lỗi văn minh"

### 💡 Pattern trong project

```java
// Service layer - throw exception
public FileEntity getFile(UUID fileId) {
    return fileRepository.findById(fileId)
        .orElseThrow(() -> new RuntimeException("File not found: " + fileId));
}

// Controller layer - catch và trả response
@GetMapping("/{id}")
public ResponseEntity<?> getFile(@PathVariable UUID id) {
    try {
        return ResponseEntity.ok(uploadService.getFile(id));
    } catch (RuntimeException e) {
        return ResponseEntity.notFound().build();
    }
}
```

### 📖 Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ErrorResponse> handleRuntime(RuntimeException e) {
        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(new ErrorResponse(e.getMessage()));
    }
}
```

---

## 📝 Tóm tắt

| Concept | Mục đích | Keyword |
|---------|----------|---------|
| Annotations | Metadata cho Spring | `@Service`, `@Transactional` |
| DI | Loose coupling | Constructor injection |
| Builder | Tạo object phức tạp | `@Builder`, `.build()` |
| Optional | Null safety | `.orElseThrow()` |
| Stream | Xử lý collection | `.filter().map().collect()` |
| JPA | ORM | `JpaRepository` |
| Transaction | ACID | `@Transactional` |
| Lombok | Giảm boilerplate | `@Data`, `@Slf4j` |

---

## 🎯 Bài tập thực hành

1. Đọc `UploadService.java` và xác định các annotation được sử dụng
2. Tìm tất cả các nơi sử dụng Builder pattern
3. Liệt kê các method trong `FileRepository` và đoán SQL tương ứng
4. Tìm các method có `@Transactional` và giải thích tại sao cần transaction
