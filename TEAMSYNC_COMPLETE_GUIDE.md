# TeamSync - Complete Setup & Development Guide
## Real-Time Collaboration Platform for Your Resume

---

## 🎯 PROJECT OVERVIEW

**What You're Building:**
A production-grade real-time collaboration platform (like Slack/Discord) with 6 microservices.

**Why This Gets You Internships:**
- Shows microservices architecture knowledge
- Demonstrates real-time systems (WebSockets)
- Proves you can build scalable backends
- Production-ready with Docker deployment
- Great interview talking points

**Timeline:** 6 weeks
**Tech Stack:** Spring Boot, PostgreSQL, Redis, Kafka, Docker, WebSockets

---

## 📋 SYSTEM ARCHITECTURE

```
         Clients (Web/Mobile)
                 ↓
         API Gateway :8080
         (Routing, Auth)
                 ↓
    ┌────────────┼────────────┐
    ↓            ↓            ↓
Auth Service  Chat Service  User Service
  :8081         :8082         :8083
    ↓            ↓            ↓
File Service  Notification
  :8084         :8085
    ↓
PostgreSQL + Redis + Kafka + S3
```

**6 Microservices:**
1. **API Gateway** (8080) - Entry point, routing
2. **Auth Service** (8081) - User authentication, JWT
3. **Chat Service** (8082) - Real-time messaging
4. **User Service** (8083) - User profiles
5. **File Service** (8084) - File uploads
6. **Notification Service** (8085) - Email/push notifications

---

## 🚀 STEP 1: INSTALL REQUIRED SOFTWARE

### 1. Java 17
```bash
# Check if installed
java -version

# Download from: https://adoptium.net/
# Or install via package manager:
# Ubuntu: sudo apt install openjdk-17-jdk
# Mac: brew install openjdk@17
```

### 2. Maven
```bash
# Check if installed
mvn -version

# Download from: https://maven.apache.org/download.cgi
# Or: 
# Ubuntu: sudo apt install maven
# Mac: brew install maven
```

### 3. Docker & Docker Compose
```bash
# Check if installed
docker --version
docker-compose --version

# Download from: https://docs.docker.com/get-docker/
```

### 4. Git
```bash
# Check if installed
git --version

# Download from: https://git-scm.com/downloads
```

### 5. IDE
- **IntelliJ IDEA** (Recommended): https://www.jetbrains.com/idea/download/
- **VS Code**: https://code.visualstudio.com/ (install Java Extension Pack)

### 6. Postman (for API testing)
- Download from: https://www.postman.com/downloads/

---

## 📁 STEP 2: CREATE PROJECT STRUCTURE

Create this folder structure on your computer:

```
teamsync/
├── api-gateway/
├── auth-service/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/teamsync/authservice/
│   │   │   │   ├── controller/
│   │   │   │   ├── service/
│   │   │   │   ├── repository/
│   │   │   │   ├── model/
│   │   │   │   ├── dto/
│   │   │   │   ├── security/
│   │   │   │   ├── exception/
│   │   │   │   └── AuthServiceApplication.java
│   │   │   └── resources/
│   │   │       └── application.yml
│   │   └── test/
│   └── pom.xml
├── chat-service/
├── user-service/
├── file-service/
├── notification-service/
├── common/
├── docker-compose.yml
└── README.md
```

---

## 🐳 STEP 3: CREATE DOCKER-COMPOSE.YML

Create `docker-compose.yml` in the root `teamsync` folder:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: teamsync-postgres
    environment:
      POSTGRES_DB: teamsync
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    container_name: teamsync-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

  zookeeper:
    image: confluentinc/cp-zookeeper:7.5.0
    container_name: teamsync-zookeeper
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
    ports:
      - "2181:2181"

  kafka:
    image: confluentinc/cp-kafka:7.5.0
    container_name: teamsync-kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

volumes:
  postgres-data:
  redis-data:
```

---

## 📝 STEP 4: CREATE AUTH SERVICE POM.XML

Create `auth-service/pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.1</version>
    </parent>
    
    <groupId>com.teamsync</groupId>
    <artifactId>auth-service</artifactId>
    <version>1.0.0</version>
    <name>TeamSync Auth Service</name>
    
    <properties>
        <java.version>17</java.version>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
        </dependency>
        
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>0.12.5</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>0.12.5</version>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-jackson</artifactId>
            <version>0.12.5</version>
            <scope>runtime</scope>
        </dependency>
        
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## ⚙️ STEP 5: CREATE APPLICATION.YML

Create `auth-service/src/main/resources/application.yml`:

```yaml
spring:
  application:
    name: auth-service
  
  datasource:
    url: jdbc:postgresql://localhost:5432/teamsync
    username: admin
    password: password
    driver-class-name: org.postgresql.Driver
  
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect

server:
  port: 8081

jwt:
  secret: mySecretKey123456789mySecretKey123456789mySecretKey123456789
  expiration: 86400000

logging:
  level:
    com.teamsync: DEBUG
```

---

## 💻 STEP 6: START INFRASTRUCTURE

Open terminal in `teamsync` folder:

```bash
# Start all infrastructure services
docker-compose up -d

# Check if running
docker-compose ps

# You should see:
# teamsync-postgres  Up
# teamsync-redis     Up
# teamsync-zookeeper Up
# teamsync-kafka     Up

# To stop services
docker-compose down

# To view logs
docker-compose logs postgres
```

---

## 📚 STEP 7: CREATE GITHUB REPOSITORY

1. Go to https://github.com → Click "+" → "New repository"
2. Name: `teamsync`
3. Description: "Real-time collaboration platform with Spring Boot microservices"
4. Make it **Public** (for portfolio)
5. DON'T initialize with README
6. Click "Create repository"

In your terminal:
```bash
cd teamsync
git init
git add .
git commit -m "Initial commit: Project setup"
git remote add origin https://github.com/YOUR_USERNAME/teamsync.git
git push -u origin main
```

---

## 🗓️ 6-WEEK DEVELOPMENT PLAN

### **Week 1: Auth Service**
**Days 1-2:** Setup + User registration
**Days 3-4:** Login with JWT
**Days 5-6:** Token refresh + password reset
**Day 7:** Testing + documentation

### **Week 2: Chat Service**
**Days 8-9:** WebSocket setup
**Days 10-11:** Real-time messaging
**Days 12-13:** Channels + message history
**Day 14:** Testing + integration

### **Week 3: User & File Services**
**Days 15-16:** User service (profiles, search)
**Days 17-18:** File service (upload to S3)
**Days 19-20:** Integration with chat
**Day 21:** Testing

### **Week 4: Notification Service + Features**
**Days 22-23:** Notification service + Kafka
**Days 24-25:** Advanced chat features
**Days 26-27:** Performance optimization
**Day 28:** Load testing

### **Week 5: Production Ready**
**Days 29-30:** Error handling + logging
**Days 31-32:** Security hardening
**Days 33-34:** Testing + documentation
**Day 35:** Docker images

### **Week 6: Deployment**
**Days 36-37:** Deploy to Railway/Render
**Days 38-39:** Monitoring + observability
**Days 40-41:** Demo video + polish
**Day 42:** Final testing

---

## 📖 DAY 2: BUILD AUTH SERVICE

### What You'll Build:

**1. User Entity** (`model/User.java`)
```java
package com.teamsync.authservice.model;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;
import java.util.UUID;

@Entity
@Table(name = "users")
@Data
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Column(nullable = false)
    private String passwordHash;
    
    @Column(unique = true, nullable = false)
    private String username;
    
    private String fullName;
    
    @Column(updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();
    
    private LocalDateTime updatedAt = LocalDateTime.now();
}
```

**2. User Repository** (`repository/UserRepository.java`)
```java
package com.teamsync.authservice.repository;

import com.teamsync.authservice.model.User;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;
import java.util.UUID;

public interface UserRepository extends JpaRepository<User, UUID> {
    Optional<User> findByEmail(String email);
    Optional<User> findByUsername(String username);
    boolean existsByEmail(String email);
    boolean existsByUsername(String username);
}
```

**3. DTOs** (`dto/request/RegisterRequest.java`)
```java
package com.teamsync.authservice.dto.request;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.Data;

@Data
public class RegisterRequest {
    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;
    
    @NotBlank(message = "Password is required")
    @Size(min = 8, message = "Password must be at least 8 characters")
    private String password;
    
    @NotBlank(message = "Username is required")
    @Size(min = 3, max = 50, message = "Username must be 3-50 characters")
    private String username;
    
    private String fullName;
}
```

**4. Auth Service** (`service/AuthService.java`)
```java
package com.teamsync.authservice.service;

import com.teamsync.authservice.dto.request.RegisterRequest;
import com.teamsync.authservice.model.User;
import com.teamsync.authservice.repository.UserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class AuthService {
    
    private final UserRepository userRepository;
    private final BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
    
    public User register(RegisterRequest request) {
        // Check if email exists
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Email already exists");
        }
        
        // Check if username exists
        if (userRepository.existsByUsername(request.getUsername())) {
            throw new RuntimeException("Username already exists");
        }
        
        // Create user
        User user = new User();
        user.setEmail(request.getEmail());
        user.setUsername(request.getUsername());
        user.setFullName(request.getFullName());
        user.setPasswordHash(passwordEncoder.encode(request.getPassword()));
        
        return userRepository.save(user);
    }
}
```

**5. Controller** (`controller/AuthController.java`)
```java
package com.teamsync.authservice.controller;

import com.teamsync.authservice.dto.request.RegisterRequest;
import com.teamsync.authservice.model.User;
import com.teamsync.authservice.service.AuthService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {
    
    private final AuthService authService;
    
    @PostMapping("/register")
    public ResponseEntity<User> register(@Valid @RequestBody RegisterRequest request) {
        User user = authService.register(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(user);
    }
}
```

**6. Main Application** (`AuthServiceApplication.java`)
```java
package com.teamsync.authservice;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class AuthServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(AuthServiceApplication.class, args);
    }
}
```

**7. Security Config** (`security/SecurityConfig.java`)
```java
package com.teamsync.authservice.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            );
        
        return http.build();
    }
}
```

### Run the Service:

```bash
cd auth-service
mvn clean install
mvn spring-boot:run
```

### Test with Postman:

**POST** `http://localhost:8081/api/auth/register`

Body (JSON):
```json
{
  "email": "john@example.com",
  "password": "SecurePass123!",
  "username": "johndoe",
  "fullName": "John Doe"
}
```

Expected Response (201 Created):
```json
{
  "id": "uuid-here",
  "email": "john@example.com",
  "username": "johndoe",
  "fullName": "John Doe",
  "createdAt": "2024-01-15T10:30:00"
}
```

---

## 🎯 KEY LEARNING RESOURCES

### Videos (YouTube):
1. "Spring Boot Tutorial for Beginners" - 30 mins
2. "What is JWT?" - 10 mins
3. "Microservices Architecture Explained" - 15 mins
4. "Docker Crash Course" - 20 mins

### Reading:
1. Spring Boot Documentation: https://spring.io/guides
2. JWT.io Introduction: https://jwt.io/introduction
3. REST API Best Practices
4. Microservices Patterns

---

## 🐛 COMMON ISSUES & SOLUTIONS

### Issue 1: Port 8081 already in use
```bash
# Find process using port
lsof -i :8081

# Kill it
kill -9 <PID>

# Or change port in application.yml
```

### Issue 2: Docker services won't start
```bash
# Restart Docker
# Check logs
docker-compose logs

# Clean restart
docker-compose down
docker-compose up -d
```

### Issue 3: Database connection failed
```bash
# Ensure PostgreSQL is running
docker-compose ps

# Check credentials in application.yml match docker-compose.yml
```

### Issue 4: Maven dependencies not downloading
```bash
# Clear cache
rm -rf ~/.m2/repository

# Retry
mvn clean install -U
```

---

## 📊 INTERVIEW TALKING POINTS

When discussing this project:

1. **Architecture**: "I built a microservices-based system with 6 independent services communicating via REST and Kafka"

2. **Real-time**: "I implemented WebSocket connections for instant messaging, handling concurrent users with Redis pub/sub"

3. **Security**: "I used JWT tokens with refresh mechanism, BCrypt password hashing, and implemented CORS and rate limiting"

4. **Scalability**: "Each service can scale independently, with Redis caching for performance and Kafka for async events"

5. **Challenges**: "I faced race conditions in message ordering, which I solved using optimistic locking and event sequencing"

6. **Testing**: "I achieved 70%+ test coverage with unit tests, integration tests, and load testing with JMeter"

---

## ✅ DAILY CHECKLIST

**Day 1:**
- [ ] Install all required software
- [ ] Create project structure
- [ ] Start Docker services
- [ ] Create GitHub repo
- [ ] Study JWT and Spring Security basics

**Day 2:**
- [ ] Create User entity and repository
- [ ] Implement registration logic
- [ ] Create REST controller
- [ ] Test with Postman
- [ ] Commit to GitHub

**Day 3:**
- [ ] Implement JWT service
- [ ] Add login endpoint
- [ ] Test authentication flow
- [ ] Write unit tests
- [ ] Commit to GitHub

---

## 🎉 SUCCESS METRICS

By end of 6 weeks:
- ✅ 6 working microservices
- ✅ Real-time messaging functional
- ✅ Deployed and accessible online
- ✅ 70%+ test coverage
- ✅ Professional documentation
- ✅ Demo video created
- ✅ Ready for interviews

---

## 💪 FINAL MOTIVATION

This project will make you stand out from 95% of internship applicants. Most candidates show basic CRUD apps - you'll show:
- Distributed systems knowledge
- Real-time programming skills
- Production-ready code
- System design thinking

**Every senior engineer started where you are now.**

Take it one day at a time. Test frequently. Don't be afraid to make mistakes.

**You've got this! Start today! 🚀**

---

## 📞 NEED HELP?

1. Google the exact error message
2. Check Stack Overflow
3. Ask ChatGPT or Claude
4. Check Spring Boot documentation
5. Review this guide

Remember: Every error is a learning opportunity!

**Good luck with your project!** 💪
