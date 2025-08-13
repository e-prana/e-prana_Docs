# e-Prana Backend API - Comprehensive Documentation

## 📋 Table of Contents

1. [Project Overview](#-project-overview)
2. [Technology Stack](#-technology-stack)
3. [Project Architecture](#-project-architecture)
4. [Database Schema](#-database-schema)
5. [Security Implementation](#-security-implementation)
6. [API Endpoints](#-api-endpoints)
7. [Configuration & Setup](#-configuration--setup)
8. [Email System](#-email-system)
9. [Role-Based Access Control](#-role-based-access-control)
10. [Error Handling](#-error-handling)
11. [Testing & Documentation](#-testing--documentation)
12. [Deployment & Environm ent](#-deployment--environment)

---

## 🏥 Project Overview

**e-Prana** is a comprehensive **Hospital Management System** backend API designed to streamline healthcare operations. The system manages hospitals, patients, medical staff (compounders), appointments, prescriptions, medicines, and provides advanced features like slot booking, reminder systems, and multi-language support.

### Core Features
- **Multi-Hospital Management**: Support for multiple hospitals with individual configurations
- **Role-Based Access Control**: Super Admin, Compounder, Patient, and Developer roles
- **Appointment Management**: Complete booking, scheduling, and tracking system
- **Medicine & Prescription Management**: Digital prescription handling with medicine logs
- **Slot-Based Scheduling**: Hospital-specific time slot management
- **Email Notifications**: Automated email system for account management and notifications
- **Multi-Language Support**: Configurable language preferences
- **Theme Customization**: Hospital-specific theme configurations
- **Service Quotas**: Resource management and limitations
- **JWT Authentication**: Secure token-based authentication system

---

## 🛠 Technology Stack

### Core Framework
- **Java 21**: Latest LTS version with modern language features
- **Spring Boot 3.5.4**: Modern Spring Boot with enhanced security and performance
- **Spring Security 6**: OAuth2 Resource Server with JWT authentication
- **Spring Data JPA**: Database abstraction layer
- **Maven**: Dependency management and build tool

### Database
- **PostgreSQL**: Primary database hosted on Neon.tech cloud
- **Hibernate**: ORM with automatic DDL updates

### Additional Libraries
- **Lombok**: Boilerplate code reduction
- **Validation**: Jakarta Bean Validation
- **Thymeleaf**: Email template engine
- **SpringDoc OpenAPI**: Swagger documentation
- **Nimbus JOSE + JWT**: JWT token handling

### Development Tools
- **Spring Boot DevTools**: Hot reload and development utilities
- **Maven Compiler Plugin**: Java 21 compilation support

---

## 🏗 Project Architecture

### Package Structure
```
src/main/java/ePrana/ePrana/
├── EPranaApplication.java          # Main application class
├── config/                         # Configuration classes
│   ├── CorsConfig.java            # CORS configuration
│   └── SecurityConfig.java        # Security and JWT configuration
├── controller/                     # REST Controllers
│   ├── AuthController.java        # Authentication endpoints
│   ├── AccountController.java     # User account management
│   ├── AppointmentManagementController.java
│   ├── CompounderController.java  # Medical staff management
│   ├── PatientController.java     # Patient management
│   ├── HospitalController.java    # Hospital management
│   ├── SuperAdminController.java  # Admin operations
│   ├── EmailController.java       # Email services
│   └── ... (other controllers)
├── DTO/                           # Data Transfer Objects
│   ├── AccountDto.java           # Account-related DTOs
│   ├── AppointmentDto.java       # Appointment-related DTOs
│   ├── PatientDto.java           # Patient-related DTOs
│   └── ... (other DTOs)
├── models/                        # JPA Entity classes
│   ├── Account.java              # User accounts
│   ├── Hospital.java             # Hospital entity
│   ├── Patient.java              # Patient entity
│   ├── Appointment.java          # Appointment entity
│   ├── Compounder.java           # Medical staff entity
│   └── ... (other entities)
├── repository/                    # JPA Repositories
│   ├── AccountRepository.java    # Account data access
│   ├── AppointmentRepository.java
│   └── ... (other repositories)
├── service/                       # Business Logic Layer
│   ├── AccountService.java       # Account business logic
│   ├── AppointmentService.java   # Appointment management
│   ├── EmailService.java         # Email operations
│   └── ... (other services)
└── util/                         # Utility classes
```

### Architecture Patterns
- **MVC Pattern**: Model-View-Controller separation
- **Repository Pattern**: Data access abstraction
- **DTO Pattern**: Data transfer between layers
- **Service Layer Pattern**: Business logic encapsulation
- **Dependency Injection**: Spring's IoC container

---

## 🗃 Database Schema

### Core Entities

#### 1. **accounts** table
```sql
accounts {
  id BIGINT PRIMARY KEY
  email VARCHAR UNIQUE NOT NULL
  phone VARCHAR(20) NOT NULL
  username VARCHAR(100) UNIQUE NOT NULL
  password VARCHAR NOT NULL
  role ENUM('SUPER_ADMIN', 'COMPOUNDER', 'PATIENT', 'DEVELOPER')
  account_non_expired BOOLEAN DEFAULT true
  account_non_locked BOOLEAN DEFAULT true
  credentials_non_expired BOOLEAN DEFAULT true
  enabled BOOLEAN DEFAULT true
  created_at TIMESTAMP
  updated_at TIMESTAMP
}
```

#### 2. **hospitals** table
```sql
hospitals {
  id BIGINT PRIMARY KEY
  name VARCHAR NOT NULL
  phone VARCHAR(20) NOT NULL
  email VARCHAR NOT NULL
  address TEXT NOT NULL
  theme_id BIGINT FOREIGN KEY
  language_id BIGINT FOREIGN KEY
  quota_id BIGINT FOREIGN KEY
  created_at TIMESTAMP
  updated_at TIMESTAMP
}
```

#### 3. **patients** table
```sql
patients {
  id BIGINT PRIMARY KEY
  account_id BIGINT FOREIGN KEY
  fullname VARCHAR NOT NULL
  gender ENUM('MALE', 'FEMALE', 'OTHER')
  date_of_birth DATE NOT NULL
  address TEXT NOT NULL
  hospital_id BIGINT FOREIGN KEY
  created_at TIMESTAMP
  updated_at TIMESTAMP
}
```

#### 4. **appointments** table
```sql
appointments {
  id BIGINT PRIMARY KEY
  junction_id BIGINT FOREIGN KEY
  hospital_slot_id BIGINT FOREIGN KEY
  date DATE NOT NULL
  time TIME NOT NULL
  status ENUM('SCHEDULED', 'CONFIRMED', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED')
  notes TEXT
  type ENUM('CONSULTATION', 'FOLLOW_UP', 'EMERGENCY')
  patient_message TEXT
  created_at TIMESTAMP
  updated_at TIMESTAMP
}
```

### Entity Relationships

#### One-to-One Relationships
- `Account` ↔ `SuperAdmin` (account_id)
- `Account` ↔ `Compounder` (account_id)
- `Account` ↔ `Patient` (account_id)

#### One-to-Many Relationships
- `Hospital` → `SuperAdmin[]` (hospital_id)
- `Hospital` → `Compounder[]` (hospital_id)
- `Hospital` → `Patient[]` (hospital_id)
- `Patient` → `Junction[]` (patient_id)
- `Compounder` → `Junction[]` (compounder_id)
- `Junction` → `Appointment[]` (junction_id)

#### Many-to-One Relationships
- `Hospital` → `Theme` (theme_id)
- `Hospital` → `Language` (language_id)
- `Hospital` → `ServiceQuota` (quota_id)

---

## 🔐 Security Implementation

### JWT Authentication
```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {
    // RSA key pair generation for JWT signing
    // JWT encoder/decoder configuration
    // Security filter chain configuration
}
```

### Security Features
1. **RSA-based JWT**: 2048-bit RSA key pair for token signing
2. **Stateless Sessions**: No server-side session storage
3. **Role-based Authorization**: Method-level security annotations
4. **CORS Configuration**: Cross-origin resource sharing setup
5. **Password Encryption**: BCrypt password encoding

### Public Endpoints
```
POST /api/auth/login          # User authentication
POST /api/auth/register       # User registration
GET  /api/quotas/status       # Service quota status
GET  /swagger-ui/**           # API documentation
```

### Protected Endpoints
All other endpoints require valid JWT token with appropriate roles.

---

## 🌐 API Endpoints

### Authentication APIs (`/api/auth`)
```
POST   /api/auth/login                    # User login
POST   /api/auth/register                 # User registration
POST   /api/auth/register-developer       # Developer registration (DEVELOPER role)
GET    /api/auth/me                       # Get current user info
```

### Account Management (`/api/accounts`)
```
GET    /api/accounts                      # List all accounts
POST   /api/accounts                      # Create new account
GET    /api/accounts/{id}                 # Get account by ID
PUT    /api/accounts/{id}                 # Update account
DELETE /api/accounts/{id}                 # Delete account
PUT    /api/accounts/{id}/status          # Update account status
```

### Hospital Management (`/api/hospitals`)
```
GET    /api/hospitals                     # List all hospitals
POST   /api/hospitals                     # Create new hospital
GET    /api/hospitals/{id}                # Get hospital by ID
PUT    /api/hospitals/{id}                # Update hospital
DELETE /api/hospitals/{id}                # Delete hospital
```

### Patient Management (`/api/patients`)
```
GET    /api/patients                      # List all patients
POST   /api/patients                      # Create new patient
GET    /api/patients/{id}                 # Get patient by ID
PUT    /api/patients/{id}                 # Update patient
DELETE /api/patients/{id}                 # Delete patient
GET    /api/patients/hospital/{hospitalId} # Patients by hospital
```

### Appointment Management (`/api/appointments`)
```
GET    /api/appointments/compounder/{id}           # Appointments by compounder
GET    /api/appointments/compounder/{id}/date/{date} # Appointments by compounder and date
GET    /api/appointments/by-status                 # Appointments by status
PUT    /api/appointments/{id}/status               # Update appointment status
POST   /api/appointments/allocate-slot             # Allocate hospital slot
```

### Compounder Management (`/api/compounders`)
```
GET    /api/compounders                   # List all compounders
POST   /api/compounders                   # Create new compounder
GET    /api/compounders/{id}              # Get compounder by ID
PUT    /api/compounders/{id}              # Update compounder
DELETE /api/compounders/{id}              # Delete compounder
```

### Super Admin APIs (`/api/super-admin`)
```
GET    /api/super-admin/analytics         # System analytics
GET    /api/super-admin/hospitals         # Hospital management
POST   /api/super-admin/hospitals         # Create hospital
PUT    /api/super-admin/hospitals/{id}    # Update hospital
```

---

## ⚙ Configuration & Setup

### Application Properties
```properties
# Application name
spring.application.name=ePrana

# Database configuration (PostgreSQL on Neon.tech)
spring.datasource.url=jdbc:postgresql://ep-dark-term-a1j1i2oz-pooler.ap-southeast-1.aws.neon.tech/neondb
spring.datasource.username=neondb_owner
spring.datasource.password=npg_ZvxsQ1u5EpFC
spring.datasource.driver-class-name=org.postgresql.Driver

# JPA/Hibernate configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Email configuration (Gmail SMTP)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=eprana.info@gmail.com
spring.mail.password=atruwzrawwkuubpt
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true

# Security debugging
logging.level.org.springframework.security=DEBUG
```

### Maven Dependencies
```xml
<dependencies>
    <!-- Core Spring Boot Starters -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-mail</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-thymeleaf</artifactId>
    </dependency>
    
    <!-- Database -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
    </dependency>
    
    <!-- Development Tools -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>
    
    <!-- Documentation -->
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        <version>2.8.9</version>
    </dependency>
</dependencies>
```

---

## 📧 Email System

### Email Templates
The system includes HTML email templates for:
1. **Welcome Email** (`welcome-email.html`)
2. **Password Reset** (`password-reset-email.html`)
3. **Account Status** (`account-status-email.html`)

### Email Service Features
```java
@Service
public class EmailService {
    // Send welcome emails with credentials
    // Send password reset emails
    // Send account status notifications
    // Template-based email rendering
}
```

### Email Configuration
- **SMTP Provider**: Gmail SMTP
- **Authentication**: App-specific password
- **Security**: TLS encryption
- **Templates**: Thymeleaf-based HTML templates

---

## 👥 Role-Based Access Control

### Roles and Permissions

#### 1. **SUPER_ADMIN**
- Full system access
- Hospital management
- User account management
- System analytics
- All CRUD operations

#### 2. **COMPOUNDER** (Medical Staff)
- Appointment management
- Patient record access
- Prescription management
- Medicine log management
- Hospital-specific operations

#### 3. **PATIENT**
- Personal profile management
- Appointment booking
- Prescription viewing
- Medicine log access

#### 4. **DEVELOPER**
- System debugging access
- Developer-specific endpoints
- Enhanced logging access

### Security Annotations
```java
@PreAuthorize("hasRole('SUPER_ADMIN')")
@PreAuthorize("hasRole('COMPOUNDER') or hasRole('SUPER_ADMIN')")
@PreAuthorize("hasRole('PATIENT')")
@PreAuthorize("hasRole('DEVELOPER')")
```

---

## 🛡 Error Handling

### Exception Handling Strategy
- **Global Exception Handler**: Centralized error handling
- **Validation Errors**: Bean validation with detailed messages
- **Security Exceptions**: Authentication and authorization errors
- **Database Exceptions**: Data integrity and constraint violations

### Response Format
```json
{
  "timestamp": "2025-08-13T10:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/patients"
}
```

---

## 📚 Testing & Documentation

### API Documentation
- **Swagger UI**: Available at `/swagger-ui/index.html`
- **OpenAPI Spec**: JSON format at `/v3/api-docs`
- **Interactive Testing**: Built-in API testing interface

### Testing Tools
- **Postman Collections**: Pre-configured API collections
- **Newman Configuration**: Automated testing setup
- **Test Data**: Sample data for testing scenarios

### Available Postman Collections
1. `e-Prana Backend API.postman_collection.json`
2. `e-Prana-Backend-API-Updated.postman_collection.json`
3. `e-Prana-SuperAdmin-APIs.postman_collection.json`

---

## 🚀 Deployment & Environment

### Environment Configuration
```properties
# Development Environment
e-Prana-Development.postman_environment.json

# Extended Development Environment  
e-Prana-Development-Extended.postman_environment.json
```

### Database Hosting
- **Provider**: Neon.tech (PostgreSQL cloud service)
- **Region**: Asia Pacific Southeast (Singapore)
- **Connection**: SSL-enabled with connection pooling
- **Backup**: Automated cloud backups

### Build Configuration
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>21</source>
                <target>21</target>
            </configuration>
        </plugin>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

### Running the Application
```bash
# Using Maven wrapper
./mvnw spring-boot:run

# Using Maven directly
mvn spring-boot:run

# Using Java directly
java -jar target/ePrana-0.0.1-SNAPSHOT.jar
```

---

## 🔄 Data Flow Architecture

### Request Processing Flow
1. **HTTP Request** → CORS Filter → Security Filter Chain
2. **Authentication** → JWT Token Validation → Role Extraction
3. **Controller** → Request Mapping → Method Security Check
4. **Service Layer** → Business Logic → Validation
5. **Repository** → JPA Query → Database Operation
6. **Response** → DTO Mapping → JSON Serialization

### Database Transaction Management
- **@Transactional** annotations for data consistency
- **Lazy Loading** for performance optimization
- **Cascade Operations** for related entity management
- **Audit Fields** for tracking creation and updates

---

## 📊 Advanced Features

### Analytics & Monitoring
- **System Analytics**: User activity tracking
- **Performance Metrics**: Response time monitoring
- **Error Tracking**: Exception logging and analysis
- **Usage Statistics**: API endpoint usage patterns

### Customization Features
- **Multi-Language Support**: Configurable language preferences
- **Theme Management**: Hospital-specific UI themes
- **Service Quotas**: Resource usage limitations
- **Hospital-Specific Configurations**: Customizable settings per hospital

### Integration Capabilities
- **RESTful APIs**: Standard HTTP methods and status codes
- **JSON Communication**: Structured data exchange
- **Email Integration**: SMTP-based email services
- **Database Integration**: PostgreSQL with connection pooling

---

## 🔧 Maintenance & Support

### Logging Configuration
```properties
# Security debugging
logging.level.org.springframework.security=DEBUG
logging.level.org.springframework.security.oauth2=DEBUG
logging.level.ePrana.ePrana.config.SecurityConfig=DEBUG
```

### Health Monitoring
- **Spring Boot Actuator**: Application health endpoints
- **Database Connection Monitoring**: Connection pool status
- **Email Service Status**: SMTP connectivity checks
- **JWT Token Validation**: Security token monitoring

### Backup & Recovery
- **Database Backups**: Automated daily backups on Neon.tech
- **Configuration Backups**: Version-controlled configuration files
- **Email Template Backups**: Stored email templates
- **Certificate Management**: RSA key pair management

---

## 📝 Development Guidelines

### Code Standards
- **Java 21 Features**: Modern Java syntax and APIs
- **Lombok Usage**: Reduced boilerplate code
- **Spring Annotations**: Proper annotation usage
- **RESTful Design**: Standard REST API principles

### Security Best Practices
- **Password Encryption**: BCrypt hashing
- **JWT Security**: RSA-based token signing
- **Input Validation**: Bean validation annotations
- **SQL Injection Prevention**: JPA parameterized queries

### Performance Optimization
- **Lazy Loading**: Efficient data fetching
- **Connection Pooling**: Database connection management
- **Caching Strategy**: Response caching where appropriate
- **Query Optimization**: Efficient JPA queries

---

This comprehensive documentation provides a complete overview of the e-Prana backend system, covering all technical aspects, architectural decisions, and implementation details necessary for understanding, maintaining, and extending the application.
