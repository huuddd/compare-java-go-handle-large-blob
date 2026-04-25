# Cloud Deployment & Production

> 📚 Triển khai Large Blob Service lên môi trường production

## 1. Cloud Architecture - "Kiến trúc đám mây"

### 📖 AWS Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    AWS ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Internet                                                    │
│      │                                                       │
│      ▼                                                       │
│  ┌─────────────┐                                             │
│  │ CloudFront  │  ← CDN (thay thế Nginx cache)               │
│  │    (CDN)    │                                             │
│  └──────┬──────┘                                             │
│         │                                                    │
│         ├─────────────────────────────────┐                  │
│         │                                 │                  │
│         ▼                                 ▼                  │
│  ┌─────────────┐                   ┌─────────────┐           │
│  │     ALB     │                   │     S3      │           │
│  │ (Load Bal.) │                   │  (Storage)  │           │
│  └──────┬──────┘                   └─────────────┘           │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────────────────────────────────────────┐        │
│  │              ECS / EKS Cluster                   │        │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐          │        │
│  │  │  App 1  │  │  App 2  │  │  App 3  │          │        │
│  │  └─────────┘  └─────────┘  └─────────┘          │        │
│  └─────────────────────────────────────────────────┘        │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                             │
│  │    RDS      │  ← PostgreSQL                               │
│  │ (Database)  │                                             │
│  └─────────────┘                                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Component Mapping

| Local (Docker) | AWS | GCP | Azure |
|----------------|-----|-----|-------|
| PostgreSQL | RDS | Cloud SQL | Azure SQL |
| MinIO | S3 | Cloud Storage | Blob Storage |
| Nginx CDN | CloudFront | Cloud CDN | Azure CDN |
| App Container | ECS/EKS | Cloud Run/GKE | AKS |
| Prometheus | CloudWatch | Cloud Monitoring | Azure Monitor |

---

## 2. AWS S3 - "Thay thế MinIO"

### 📖 S3 vs MinIO

```
┌─────────────────────────────────────────────────────────────┐
│                    S3 vs MinIO                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  MinIO (Development):                                        │
│  ├── Self-hosted                                             │
│  ├── Free                                                    │
│  ├── S3-compatible API                                       │
│  └── Cần quản lý infrastructure                              │
│                                                              │
│  S3 (Production):                                            │
│  ├── Managed service                                         │
│  ├── Pay-per-use                                             │
│  ├── 99.999999999% durability                                │
│  ├── Auto-scaling                                            │
│  └── Tích hợp CloudFront, Lambda                             │
│                                                              │
│  Code change: Chỉ đổi endpoint + credentials                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 S3 Configuration

```java
// application-prod.yml
minio:
  endpoint: https://s3.ap-southeast-1.amazonaws.com
  access-key: ${AWS_ACCESS_KEY_ID}
  secret-key: ${AWS_SECRET_ACCESS_KEY}
  bucket: my-app-uploads
  region: ap-southeast-1
```

```go
// Go - S3 configuration
func NewS3Storage() (*MinioStorage, error) {
    client, err := minio.New("s3.ap-southeast-1.amazonaws.com", &minio.Options{
        Creds:  credentials.NewStaticV4(
            os.Getenv("AWS_ACCESS_KEY_ID"),
            os.Getenv("AWS_SECRET_ACCESS_KEY"),
            "",
        ),
        Secure: true,
        Region: "ap-southeast-1",
    })
    return &MinioStorage{client: client}, err
}
```

### 📖 S3 Storage Classes

| Class | Use Case | Cost |
|-------|----------|------|
| Standard | Frequently accessed | $$$ |
| Intelligent-Tiering | Unknown access pattern | $$ |
| Standard-IA | Infrequent access | $ |
| Glacier | Archive | ¢ |

```java
// Set storage class for large files
PutObjectArgs.builder()
    .bucket(bucket)
    .object(key)
    .headers(Map.of("x-amz-storage-class", "INTELLIGENT_TIERING"))
    .build();
```

---

## 3. CloudFront CDN - "Thay thế Nginx"

### 📖 CloudFront Setup

```
┌─────────────────────────────────────────────────────────────┐
│                    CLOUDFRONT SETUP                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Distribution:                                               │
│  ├── Origin: S3 bucket (my-app-uploads)                      │
│  ├── Origin Access Identity (OAI)                            │
│  ├── Cache behavior: 7 days                                  │
│  └── Price class: Use all edge locations                     │
│                                                              │
│  URLs:                                                       │
│  ├── S3: https://my-app-uploads.s3.amazonaws.com/file.pdf    │
│  └── CDN: https://d1234.cloudfront.net/file.pdf              │
│                                                              │
│  Benefits:                                                   │
│  ├── Global edge locations                                   │
│  ├── Automatic HTTPS                                         │
│  ├── DDoS protection                                         │
│  └── Signed URLs/Cookies                                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Signed URLs (CloudFront)

```java
// Generate CloudFront signed URL
public String generateCdnUrl(String storageKey) {
    Date expiration = Date.from(Instant.now().plus(24, ChronoUnit.HOURS));
    
    return CloudFrontUrlSigner.getSignedURLWithCannedPolicy(
        "https://d1234.cloudfront.net/" + storageKey,
        "KEYPAIR_ID",
        privateKey,
        expiration
    );
}
```

---

## 4. Kubernetes Deployment - "Container Orchestration"

### 📖 Deployment YAML

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: large-blob-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: large-blob-service
  template:
    metadata:
      labels:
        app: large-blob-service
    spec:
      containers:
      - name: app
        image: myregistry/large-blob-service:v1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        - name: AWS_ACCESS_KEY_ID
          valueFrom:
            secretKeyRef:
              name: aws-credentials
              key: access-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

### 📖 Service & Ingress

```yaml
# service.yaml
apiVersion: v1
kind: Service
metadata:
  name: large-blob-service
spec:
  selector:
    app: large-blob-service
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP

---
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: large-blob-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - api.myapp.com
    secretName: api-tls
  rules:
  - host: api.myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: large-blob-service
            port:
              number: 80
```

### 📖 Horizontal Pod Autoscaler

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: large-blob-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: large-blob-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

---

## 5. Database in Production - "RDS/Cloud SQL"

### 📖 RDS Configuration

```
┌─────────────────────────────────────────────────────────────┐
│                    RDS BEST PRACTICES                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Instance:                                                   │
│  ├── Type: db.r6g.large (production)                         │
│  ├── Storage: gp3, 100GB, auto-scaling                       │
│  ├── Multi-AZ: Yes (high availability)                       │
│  └── Encryption: Yes (at rest)                               │
│                                                              │
│  Networking:                                                 │
│  ├── VPC: Private subnet only                                │
│  ├── Security group: Allow only app servers                  │
│  └── No public access                                        │
│                                                              │
│  Backup:                                                     │
│  ├── Automated backups: 7 days retention                     │
│  ├── Snapshot before major changes                           │
│  └── Point-in-time recovery enabled                          │
│                                                              │
│  Monitoring:                                                 │
│  ├── Enhanced monitoring                                     │
│  ├── Performance Insights                                    │
│  └── CloudWatch alarms                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Connection Pooling

```java
// Production connection pool settings
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      idle-timeout: 300000
      connection-timeout: 20000
      max-lifetime: 1800000
      leak-detection-threshold: 60000
```

---

## 6. CI/CD Pipeline - "Tự động hóa deployment"

### 📖 GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up JDK 21
      uses: actions/setup-java@v4
      with:
        java-version: '21'
        distribution: 'temurin'
    
    - name: Run tests
      run: mvn test
    
    - name: Build
      run: mvn package -DskipTests

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: ap-southeast-1
    
    - name: Login to ECR
      uses: aws-actions/amazon-ecr-login@v2
    
    - name: Build and push Docker image
      run: |
        docker build -t $ECR_REGISTRY/large-blob-service:${{ github.sha }} .
        docker push $ECR_REGISTRY/large-blob-service:${{ github.sha }}
    
    - name: Deploy to EKS
      run: |
        kubectl set image deployment/large-blob-service \
          app=$ECR_REGISTRY/large-blob-service:${{ github.sha }}
```

### 📖 Deployment Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                 DEPLOYMENT STRATEGIES                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Rolling Update (default):                                   │
│  ├── Gradually replace old pods with new                     │
│  ├── Zero downtime                                           │
│  └── Easy rollback                                           │
│                                                              │
│  Blue-Green:                                                 │
│  ├── Deploy new version alongside old                        │
│  ├── Switch traffic instantly                                │
│  └── Fast rollback                                           │
│                                                              │
│  Canary:                                                     │
│  ├── Route small % traffic to new version                    │
│  ├── Monitor metrics                                         │
│  └── Gradually increase traffic                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Monitoring & Alerting - "Giám sát production"

### 📖 CloudWatch Metrics

```java
// Custom CloudWatch metrics
@Component
public class CloudWatchMetrics {
    
    private final CloudWatchAsyncClient cloudWatch;
    
    public void recordUploadLatency(long milliseconds) {
        cloudWatch.putMetricData(PutMetricDataRequest.builder()
            .namespace("LargeBlobService")
            .metricData(MetricDatum.builder()
                .metricName("UploadLatency")
                .value((double) milliseconds)
                .unit(StandardUnit.MILLISECONDS)
                .build())
            .build());
    }
}
```

### 📖 Alerting Rules

```yaml
# CloudWatch Alarm
Resources:
  HighErrorRateAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: HighErrorRate
      MetricName: 5XXError
      Namespace: AWS/ApplicationELB
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 5
      Threshold: 10
      ComparisonOperator: GreaterThanThreshold
      AlarmActions:
        - !Ref AlertSNSTopic
```

### 📖 Key Metrics to Monitor

| Metric | Threshold | Action |
|--------|-----------|--------|
| Error rate | > 1% | Alert |
| Latency p99 | > 5s | Alert |
| CPU usage | > 80% | Scale up |
| Memory usage | > 85% | Scale up |
| Disk usage | > 80% | Alert |
| Active connections | > 1000 | Alert |

---

## 8. Cost Optimization - "Tối ưu chi phí"

### 📖 Cost Breakdown

```
┌─────────────────────────────────────────────────────────────┐
│                    COST ESTIMATION                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Monthly cost for 10TB storage, 1M requests:                 │
│                                                              │
│  S3 Storage:                                                 │
│  ├── Standard: 10TB × $0.023/GB = $230                       │
│  ├── Intelligent-Tiering: ~$200                              │
│  └── Requests: 1M × $0.0004 = $0.40                          │
│                                                              │
│  CloudFront:                                                 │
│  ├── Data transfer: 5TB × $0.085 = $425                      │
│  └── Requests: 10M × $0.0075/10K = $7.50                     │
│                                                              │
│  RDS (db.r6g.large):                                         │
│  ├── Instance: $150/month                                    │
│  ├── Storage: 100GB × $0.115 = $11.50                        │
│  └── Backup: ~$10                                            │
│                                                              │
│  EKS:                                                        │
│  ├── Cluster: $72/month                                      │
│  └── EC2 (3 × t3.medium): $90/month                          │
│                                                              │
│  Total: ~$1,000/month                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📖 Cost Optimization Tips

| Area | Optimization |
|------|--------------|
| S3 | Use Intelligent-Tiering |
| S3 | Lifecycle rules for old files |
| CloudFront | Cache longer (7 days) |
| RDS | Reserved instances (1-3 years) |
| EC2 | Spot instances for non-critical |
| Data transfer | Keep in same region |

---

## 9. Disaster Recovery - "Khôi phục thảm họa"

### 📖 Backup Strategy

```
┌─────────────────────────────────────────────────────────────┐
│                    BACKUP STRATEGY                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  S3:                                                         │
│  ├── Cross-region replication                                │
│  ├── Versioning enabled                                      │
│  └── Object Lock for compliance                              │
│                                                              │
│  RDS:                                                        │
│  ├── Automated backups (7 days)                              │
│  ├── Manual snapshots before changes                         │
│  ├── Cross-region read replica                               │
│  └── Point-in-time recovery                                  │
│                                                              │
│  Application:                                                │
│  ├── Multi-AZ deployment                                     │
│  ├── Health checks                                           │
│  └── Auto-scaling                                            │
│                                                              │
│  RTO (Recovery Time Objective): 1 hour                       │
│  RPO (Recovery Point Objective): 5 minutes                   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 Production Checklist

```
┌─────────────────────────────────────────────────────────────┐
│                 PRODUCTION CHECKLIST                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Infrastructure                                              │
│  □ Multi-AZ deployment                                       │
│  □ Auto-scaling configured                                   │
│  □ Load balancer health checks                               │
│  □ CDN configured                                            │
│                                                              │
│  Security                                                    │
│  □ HTTPS only                                                │
│  □ Secrets in vault/secrets manager                          │
│  □ VPC private subnets                                       │
│  □ Security groups configured                                │
│                                                              │
│  Monitoring                                                  │
│  □ Metrics collection                                        │
│  □ Log aggregation                                           │
│  □ Alerting configured                                       │
│  □ Dashboards created                                        │
│                                                              │
│  Backup & Recovery                                           │
│  □ Database backups                                          │
│  □ S3 versioning/replication                                 │
│  □ Disaster recovery tested                                  │
│                                                              │
│  CI/CD                                                       │
│  □ Automated testing                                         │
│  □ Automated deployment                                      │
│  □ Rollback procedure documented                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 Bài tập thực hành

1. Deploy app lên AWS ECS với Terraform
2. Configure S3 + CloudFront cho file storage
3. Set up RDS PostgreSQL với Multi-AZ
4. Create CI/CD pipeline với GitHub Actions
5. Configure CloudWatch alarms và SNS notifications
