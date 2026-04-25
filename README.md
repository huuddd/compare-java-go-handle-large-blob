# So sánh Java vs Go - Large Blob Service

Tài liệu học tập và so sánh hai implementation của Large Blob Service.

## Cấu trúc thư mục

```
compare-java-go/
├── cores/                    # Kiến thức cơ bản
│   ├── 01-java-basics.md     # Java fundamentals
│   ├── 02-go-basics.md       # Go fundamentals
│   └── 03-project-concepts.md # Các khái niệm trong project
│
├── advanced/                 # Kiến thức nâng cao
│   ├── 01-infrastructure.md  # Infra: Docker, MinIO, PostgreSQL
│   ├── 02-security.md        # Security best practices
│   └── 03-cloud-deployment.md # Cloud & Production
│
└── compare/                  # So sánh chi tiết
    ├── 01-overview.md        # Tổng quan so sánh
    ├── 02-code-structure.md  # Cấu trúc code
    ├── 03-performance.md     # Hiệu năng
    └── 04-recommendation.md  # Khuyến nghị
```

## Mục tiêu

1. **Cores**: Hiểu kiến thức nền tảng Java/Go được sử dụng trong project
2. **Advanced**: Nắm vững infrastructure, security, cloud deployment
3. **Compare**: Đánh giá và chọn solution phù hợp

## Tech Stack

| Component | Java | Go |
|-----------|------|-----|
| Framework | Spring Boot 3.2 | Chi Router |
| Database | JPA/Hibernate | pgx (raw SQL) |
| Storage | MinIO SDK | MinIO SDK |
| Metrics | Micrometer | Prometheus client |
| Migration | Flyway | golang-migrate |

## Bắt đầu

1. Đọc `cores/` để nắm kiến thức cơ bản
2. Đọc `advanced/` để hiểu infrastructure
3. Đọc `compare/` để đánh giá và chọn solution
