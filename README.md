# TeamSync - Real-Time Collaboration Platform

> A production-grade microservices-based real-time collaboration platform built with Spring Boot, WebSockets, Kafka, and Docker.

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue.svg)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-red.svg)](https://redis.io/)
[![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-3.6-black.svg)](https://kafka.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)

---

## 🎯 Project Overview

TeamSync is a real-time collaboration platform similar to Slack/Discord, built to demonstrate modern backend engineering practices using microservices architecture. This project showcases:

- **Microservices Architecture** - 6 independent services communicating via REST and Kafka
- **Real-time Communication** - WebSocket implementation for instant messaging
- **Event-Driven Design** - Asynchronous communication using Apache Kafka
- **Scalable Infrastructure** - Docker containerization with horizontal scaling capability
- **Production-Ready Code** - Comprehensive error handling, logging, testing, and security

---

## 🏗️ System Architecture

```
┌─────────────┐
│   Clients   │
│ (Web/Mobile)│
└──────┬──────┘
       │
       ▼
┌─────────────────┐
│  API Gateway    │ :8080
│  - Routing      │
│  - Rate Limit   │
│  - Auth Filter  │
└────────┬────────┘
         │
    ┌────┴────┬────────┬────────┬────────┐
    ▼         ▼        ▼        ▼        ▼
┌────────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────────┐
│  Auth  │ │ Chat │ │ User │ │ File │ │Notification│
│Service │ │Service│ │Service│ │Service│ │  Service   │
│ :8081  │ │ :8082│ │ :8083│ │ :8084│ │   :8085    │
└───┬────┘ └───┬──┘ └───┬──┘ └───┬──┘ └─────┬────┘
    │          │        │        │           │
    └──────┬───┴────────┴────────┴───────────┘
           │
    ┌──────┴────────┬─────────┬──────────┐
    ▼               ▼         ▼          ▼
┌──────────┐   ┌────────┐ ┌──────┐  ┌───────┐
│PostgreSQL│   │ Redis  │ │ Kafka│  │AWS S3 │
│  :5432   │   │ :6379  │ │ :9092│  │       │
└──────────┘   └────────┘ └──────┘  └───────┘
```

---

## 🚀 Features

### Core Features
- ✅ User authentication and authorization (JWT)
- ✅ Real-time messaging with WebSockets
- ✅ Workspace and channel management
- ✅ Message threads and replies
- ✅ File sharing and attachments
- ✅ User presence tracking (online/offline)
- ✅ Typing indicators
- ✅ Message reactions (emojis)
- ✅ Message search
- ✅ Email notifications
- ✅ User profiles and avatars

### Technical Features
- ✅ Microservices architecture
- ✅ Event-driven communication (Kafka)
- ✅ Redis caching for performance
- ✅ Database connection pooling
- ✅ Rate limiting
- ✅ Global exception handling
- ✅ Comprehensive logging
- ✅ Health check endpoints
- ✅ Docker containerization
- ✅ 70%+ test coverage

---

## 🛠️ Technology Stack

### Backend
- **Framework:** Spring Boot 3.2+
- **Security:** Spring Security + JWT
- **Real-time:** Spring WebSocket + STOMP
- **Data Access:** Spring Data JPA
- **API Documentation:** Swagger/OpenAPI

### Databases & Caching
- **Database:** PostgreSQL 15
- **Cache:** Redis 7
- **Message Broker:** Apache Kafka 3.6

### Storage & Infrastructure
- **Object Storage:** AWS S3 / MinIO
- **Containerization:** Docker + Docker Compose
- **Build Tool:** Maven

### Testing & Quality
- **Unit Testing:** JUnit 5 + Mockito
- **Integration Testing:** Spring Boot Test
- **Load Testing:** Apache JMeter
- **Code Coverage:** JaCoCo

---

## 📦 Microservices

| Service | Port | Description |
|---------|------|-------------|
| **API Gateway** | 8080 | Entry point, routing, authentication filter |
| **Auth Service** | 8081 | User authentication, JWT management |
| **Chat Service** | 8082 | Real-time messaging, WebSocket handler |
| **User Service** | 8083 | User profiles, workspace membership |
| **File Service** | 8084 | File uploads, S3 integration |
| **Notification Service** | 8085 | Email/push notifications, event processing |

---

## 🚦 Getting Started

### Prerequisites
- Java 17 or higher
- Docker & Docker Compose
- Maven 3.8+
- Git

### Quick Start

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/teamsync.git
cd teamsync
```

2. **Start infrastructure services**
```bash
docker-compose up -d postgres redis kafka
```

3. **Build all services**
```bash
./build-all.sh
```

4. **Start all microservices**
```bash
./start-all.sh
```

5. **Access the application**
- API Gateway: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui.html

### Running Individual Services

```bash
cd auth-service
mvn spring-boot:run
```

---

## 🔧 Configuration

Each service has its own `application.yml` configuration. Key environment variables:

```yaml
# Database
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/teamsync
SPRING_DATASOURCE_USERNAME=admin
SPRING_DATASOURCE_PASSWORD=password

# Redis
SPRING_REDIS_HOST=localhost
SPRING_REDIS_PORT=6379

# Kafka
SPRING_KAFKA_BOOTSTRAP_SERVERS=localhost:9092

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRATION=86400000

# AWS S3
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=teamsync-files
```

---

## 📡 API Documentation

### Auth Service Endpoints

```
POST   /api/auth/register        - Register new user
POST   /api/auth/login           - Login and get JWT token
POST   /api/auth/refresh         - Refresh access token
POST   /api/auth/logout          - Logout user
POST   /api/auth/forgot-password - Request password reset
POST   /api/auth/reset-password  - Reset password
```

### Chat Service Endpoints

```
POST   /api/workspaces           - Create workspace
GET    /api/workspaces           - List user workspaces
POST   /api/channels             - Create channel
GET    /api/channels/{id}/messages - Get message history
DELETE /api/messages/{id}        - Delete message

WebSocket Endpoints:
/ws                               - WebSocket connection
/app/chat.send                    - Send message
/topic/workspace/{id}             - Subscribe to workspace
```

### User Service Endpoints

```
GET    /api/users/{id}           - Get user profile
PUT    /api/users/{id}           - Update profile
GET    /api/users/search         - Search users
GET    /api/users/{id}/presence  - Get user presence
```

### File Service Endpoints

```
POST   /api/files/upload         - Upload file
GET    /api/files/{id}           - Download file
DELETE /api/files/{id}           - Delete file
GET    /api/files/presigned-url  - Get presigned URL
```

Full API documentation available at: `/swagger-ui.html`

---

## 🧪 Testing

Run all tests:
```bash
mvn test
```

Run with coverage:
```bash
mvn clean test jacoco:report
```

Integration tests:
```bash
mvn verify -P integration-tests
```

Load testing:
```bash
cd load-tests
jmeter -n -t chat-load-test.jmx -l results.jtl
```

---

## 🐳 Docker Deployment

Build all images:
```bash
docker-compose build
```

Start all services:
```bash
docker-compose up -d
```

Stop all services:
```bash
docker-compose down
```

View logs:
```bash
docker-compose logs -f [service-name]
```

---

## 📊 Database Schema

### Key Tables

**users**
- id (UUID, PK)
- email (unique)
- password_hash
- username
- full_name
- avatar_url
- created_at

**workspaces**
- id (UUID, PK)
- name
- created_by (FK → users)
- created_at

**channels**
- id (UUID, PK)
- workspace_id (FK → workspaces)
- name
- is_private
- created_at

**messages**
- id (UUID, PK)
- channel_id (FK → channels)
- user_id (FK → users)
- content
- parent_message_id (FK → messages)
- created_at

Full schema: See [database/schema.sql](database/schema.sql)

---

## 🔐 Security

- JWT-based authentication
- Password hashing with BCrypt
- HTTPS in production
- Rate limiting on all endpoints
- Input validation and sanitization
- SQL injection prevention
- XSS protection
- CORS configuration
- Secure WebSocket connections

---

## 📈 Performance Optimizations

- Redis caching for active users and sessions
- Database connection pooling
- Indexed queries for message history
- Lazy loading of relationships
- Message pagination (50 per page)
- WebSocket connection pooling
- Kafka batching for events
- Presigned URLs for file downloads

---

## 🎯 Key Design Decisions

### Why Microservices?
- Independent scaling of services
- Technology flexibility per service
- Fault isolation
- Team autonomy

### Why Kafka over RabbitMQ?
- Higher throughput for message events
- Built-in partitioning for scalability
- Message replay capability
- Better for event sourcing patterns

### Why PostgreSQL over MongoDB?
- ACID compliance for transactions
- Complex queries for message search
- Better for relational data (users, workspaces, channels)
- Mature tooling and ecosystem

### Why Redis for Caching?
- Sub-millisecond latency
- Pub/Sub for WebSocket scaling
- Rate limiting support
- Session management

---

## 🐛 Known Issues & Limitations

- WebSocket connections limited by server resources (consider Socket.IO for production)
- File uploads limited to 10MB (configurable)
- No video/audio call support yet
- Email notifications require SMTP configuration
- Search functionality is basic (consider Elasticsearch for production)

---

## 🚀 Future Enhancements

- [ ] Voice and video calls (WebRTC)
- [ ] Screen sharing
- [ ] Advanced search with Elasticsearch
- [ ] Message encryption (E2E)
- [ ] Mobile apps (React Native)
- [ ] Push notifications (FCM)
- [ ] Advanced analytics dashboard
- [ ] Bot integration support
- [ ] Kubernetes deployment
- [ ] CI/CD pipeline

---

## 📚 Learning Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring WebSocket Guide](https://spring.io/guides/gs/messaging-stomp-websocket/)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)

---

## 🤝 Contributing

This is a portfolio project, but feedback and suggestions are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)
- Email: your.email@example.com

---

## 🙏 Acknowledgments

- Built as a learning project for internship applications
- Inspired by Slack and Discord
- Thanks to the Spring Boot and Apache Kafka communities

---

## 📊 Project Stats

- **Lines of Code:** ~15,000+
- **Test Coverage:** 70%+
- **Services:** 6 microservices
- **Technologies:** 10+ core technologies
- **Development Time:** 6 weeks
- **Status:** ✅ Production Ready

---

**⭐ If this project helped you, please star the repository!**
