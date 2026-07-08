# MCQBuddy Starter - Spring Boot Microservice

A comprehensive Spring Boot 3.5.4 microservice starter template with enterprise-grade features.

## 📋 Project Overview

This is a production-ready Spring Boot application template built with:
- **Java 17** for modern language features
- **Spring Boot 3.5.4** with Spring Cloud integration
- **PostgreSQL/MySQL/Oracle** database support
- **Redis** for caching and sessions
- **RabbitMQ** for asynchronous messaging
- **MinIO** for object storage
- **PDF/Excel** generation capabilities
- **JobRunr** for job scheduling
- **Swagger/OpenAPI** documentation

## 🚀 Quick Start

### Prerequisites

- **Java 17+**
- **Maven 3.6+**
- **PostgreSQL 12+** (or MySQL/Oracle)
- **Redis 6+**
- **RabbitMQ 3+** (optional)

### Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/airskyrobot-sys/starter.git
   cd starter
   ```

2. **Install dependencies**
   ```bash
   mvn clean install
   ```

3. **Configure environment**
   - Copy and configure `application-dev.yml` with your database credentials
   - Set up PostgreSQL database: `mcqbuddy_dev`

4. **Run the application**
   ```bash
   mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
   ```

5. **Access the application**
   - API: `http://localhost:8080/api`
   - Swagger UI: `http://localhost:8080/api/swagger-ui.html`
   - Actuator: `http://localhost:8080/api/actuator/health`

## 📦 Key Dependencies

### Core Framework
- Spring Boot Web, Data JPA, Validation, AOP
- Spring Cloud 2025.0.0

### Data & Storage
- JPA/Hibernate ORM
- PostgreSQL, MySQL, Oracle JDBC drivers
- Redis (caching & sessions)
- MinIO (object storage)

### Messaging & Async
- RabbitMQ/AMQP
- JobRunr (7.4.0) - Advanced job scheduling
- Quartz Scheduler

### File Processing
- iText 8.0.5 (PDF generation)
- Apache POI (Excel)
- Apache Commons Compress (ZIP)
- Google Zxing (QR codes)
- Apache PDFBox (PDF manipulation)

### Utilities & API
- Lombok (code generation)
- MapStruct 1.6.3 (object mapping)
- RSQL (dynamic query language)
- SpringDoc OpenAPI 2.8.9 (Swagger)
- Spring Mail (email support)

### Testing
- Spring Boot Test with JUnit 5

## 🏗️ Project Structure

```
src/
├── main/
│   ├── java/com/mcqbuddy/
│   │   ├── StarterApplication.java
│   │   ├── config/           # Configuration classes
│   │   ├── controller/       # REST controllers
│   │   ├── service/          # Business logic
│   │   ├── repository/       # Data access layer
│   │   ├── entity/           # JPA entities
│   │   ├── dto/              # Data transfer objects
│   │   ├── mapper/           # MapStruct mappers
│   │   ├── exception/        # Custom exceptions
│   │   ├── util/             # Utility classes
│   │   └── job/              # JobRunr jobs
│   └── resources/
│       ├── application.yml
│       ├── application-dev.yml
│       └── db/migration/     # Flyway migrations (optional)
└── test/
    └── java/com/mcqbuddy/
```

## ⚙️ Configuration

### Database Configuration

Edit `src/main/resources/application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mcqbuddy
    username: postgres
    password: postgres
```

### Redis Configuration

```yaml
spring:
  redis:
    host: localhost
    port: 6379
```

### RabbitMQ Configuration

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
```

### MinIO Configuration

```yaml
minio:
  url: http://localhost:9000
  accessKey: minioadmin
  secretKey: minioadmin
  bucketName: mcqbuddy
```

## 🔧 Common Features

### 1. Caching
```java
@Cacheable(cacheNames = "users", key = "#id")
public User getUser(Long id) { ... }
```

### 2. Async Processing
```java
@Async
public void sendEmailAsync(String email) { ... }
```

### 3. Scheduled Tasks
```java
@Scheduled(cron = "0 0 * * * *")
public void scheduledTask() { ... }
```

### 4. Job Scheduling (JobRunr)
```java
jobScheduler.enqueue(() -> myService.longRunningTask());
```

### 5. PDF Generation
```java
Document document = new Document();
// Add content...
PdfWriter.getInstance(document, outputStream);
```

### 6. Excel Generation
```java
Workbook workbook = new XSSFWorkbook();
Sheet sheet = workbook.createSheet("Data");
// Populate sheet...
```

## 📊 Monitoring

### Actuator Endpoints
- Health: `/api/actuator/health`
- Metrics: `/api/actuator/metrics`
- Prometheus: `/api/actuator/prometheus`

### JobRunr Dashboard
Access JobRunr dashboard at `http://localhost:8000`

### Swagger API Documentation
Access Swagger UI at `http://localhost:8080/api/swagger-ui.html`

## 🧪 Testing

Run all tests:
```bash
mvn test
```

Run specific test class:
```bash
mvn test -Dtest=StarterApplicationTests
```

## 🐳 Docker Setup (Optional)

Create a `docker-compose.yml` for local development:

```yaml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: mcqbuddy_dev
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
  
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
  
  minio:
    image: minio/minio
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    command: server /data --console-address ":9001"
```

Run with:
```bash
docker-compose up -d
```

## 📝 Environment Variables

Create a `.env` file in the project root:

```env
MAIL_USERNAME=your-email@gmail.com
MAIL_PASSWORD=your-app-password
SPRING_PROFILES_ACTIVE=dev
```

## 🔐 Security Considerations

> **Note**: Security features (Spring Security, OAuth2) are currently commented out in `pom.xml`. 
> Uncomment when implementing authentication/authorization.

## 📚 Additional Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
- [Spring Cloud](https://spring.io/projects/spring-cloud)
- [JobRunr Documentation](https://www.jobrunr.io/)
- [iText Documentation](https://itextpdf.com/)

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📞 Support

For questions or support, please create an issue in the GitHub repository.
