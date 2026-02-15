# Day 1 - Quick Start Guide

## ✅ What We've Done Today

1. ✅ Created system architecture diagram
2. ✅ Set up complete project structure
3. ✅ Created Docker Compose configuration
4. ✅ Initialized Auth Service with Maven
5. ✅ Created comprehensive documentation

---

## 🚀 What You Need to Do Now

### 1. Install Required Software (if not already installed)

**Java 17:**
```bash
# Check if installed
java -version

# If not installed:
# Ubuntu/Debian: sudo apt install openjdk-17-jdk
# Mac: brew install openjdk@17
# Windows: Download from https://adoptium.net/
```

**Maven:**
```bash
# Check if installed
mvn -version

# If not installed:
# Ubuntu/Debian: sudo apt install maven
# Mac: brew install maven
# Windows: Download from https://maven.apache.org/download.cgi
```

**Docker & Docker Compose:**
```bash
# Check if installed
docker --version
docker-compose --version

# If not installed:
# Visit: https://docs.docker.com/get-docker/
```

**Git:**
```bash
# Check if installed
git --version

# If not installed:
# Ubuntu/Debian: sudo apt install git
# Mac: brew install git
# Windows: https://git-scm.com/download/win
```

**IDE (Choose one):**
- IntelliJ IDEA (Recommended) - https://www.jetbrains.com/idea/download/
- VS Code with Java extensions - https://code.visualstudio.com/
- Eclipse - https://www.eclipse.org/downloads/

---

### 2. Set Up Your Development Environment

**Step 1: Copy the project files**
```bash
# Navigate to your development directory
cd ~/projects  # or wherever you keep projects

# Copy the teamsync folder
# (The files are in /home/claude/teamsync)
```

**Step 2: Start infrastructure services**
```bash
cd teamsync

# Start PostgreSQL, Redis, and Kafka
docker-compose up -d postgres redis zookeeper kafka minio

# Wait 30 seconds for everything to start

# Check if services are running
docker-compose ps
```

You should see all services as "Up":
```
NAME                    STATUS
teamsync-postgres       Up
teamsync-redis          Up
teamsync-zookeeper      Up
teamsync-kafka          Up
teamsync-minio          Up
```

**Step 3: Create database**
```bash
# Connect to PostgreSQL
docker exec -it teamsync-postgres psql -U admin -d teamsync

# You should see the PostgreSQL prompt: teamsync=#
# Type \q to exit
```

---

### 3. Set Up GitHub Repository

Follow the `GITHUB_SETUP.md` guide:

```bash
# Inside teamsync directory

# Initialize git
git init

# Add remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/teamsync.git

# Add all files
git add .

# Commit
git commit -m "Initial commit: Project structure and documentation"

# Push to GitHub
git push -u origin main
```

---

### 4. Verify Your Setup

**Check Java:**
```bash
java -version
# Should show: openjdk version "17.x.x"
```

**Check Maven:**
```bash
mvn -version
# Should show: Apache Maven 3.x.x
```

**Check Docker services:**
```bash
docker-compose ps
# All services should be "Up"
```

**Check PostgreSQL:**
```bash
docker exec -it teamsync-postgres psql -U admin -d teamsync -c "SELECT version();"
# Should show PostgreSQL version
```

**Check Redis:**
```bash
docker exec -it teamsync-redis redis-cli ping
# Should return: PONG
```

---

### 5. Open Project in IDE

**IntelliJ IDEA:**
1. Open IntelliJ
2. File → Open
3. Select the `teamsync` folder
4. IntelliJ will detect Maven projects
5. Wait for Maven to download dependencies (first time takes 5-10 minutes)

**VS Code:**
1. Open VS Code
2. File → Open Folder
3. Select `teamsync`
4. Install Java Extension Pack if prompted
5. Let Maven sync

---

### 6. What to Study Tonight (Homework)

Before we start coding tomorrow, spend 1-2 hours learning these concepts:

**1. JWT Basics (30 minutes):**
- Watch: "What is JWT? JSON Web Token Explained" on YouTube
- Read: https://jwt.io/introduction

**2. Spring Security Basics (30 minutes):**
- Watch: "Spring Security Tutorial for Beginners" (first 20 minutes)
- Focus on: Authentication vs Authorization

**3. REST API Design (30 minutes):**
- Read: https://restfulapi.net/http-methods/
- Understand: POST, GET, PUT, DELETE
- Learn: HTTP status codes (200, 201, 400, 401, 404, 500)

---

### 7. Tomorrow's Plan (Day 2)

We'll build the Auth Service with these features:
- User Registration (POST /api/auth/register)
- User Login (POST /api/auth/login)
- JWT Token Generation
- Password Hashing with BCrypt
- Database Schema Creation

---

## 📋 Day 1 Checklist

Before ending today, make sure you have:

- [ ] Installed Java 17
- [ ] Installed Maven
- [ ] Installed Docker & Docker Compose
- [ ] Installed Git
- [ ] Installed an IDE (IntelliJ/VS Code)
- [ ] Started Docker services (postgres, redis, kafka)
- [ ] Verified all services are running
- [ ] Created GitHub repository
- [ ] Pushed initial commit to GitHub
- [ ] Studied JWT basics (homework)
- [ ] Read Spring Security basics (homework)

---

## 🆘 Troubleshooting

### Docker services won't start:
```bash
# Check Docker is running
docker info

# If not running, start Docker Desktop (Windows/Mac) or Docker service (Linux)
sudo systemctl start docker  # Linux

# Clean up and restart
docker-compose down
docker-compose up -d postgres redis zookeeper kafka
```

### Port already in use:
```bash
# Check what's using port 5432 (PostgreSQL)
lsof -i :5432

# Kill the process or change port in docker-compose.yml
```

### Maven dependencies not downloading:
```bash
# Clear Maven cache and retry
rm -rf ~/.m2/repository
cd auth-service
mvn clean install
```

### Can't connect to GitHub:
```bash
# Set up Git credentials
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Use SSH instead of HTTPS (optional)
git remote set-url origin git@github.com:YOUR_USERNAME/teamsync.git
```

---

## 📚 Useful Commands Reference

**Docker:**
```bash
docker-compose up -d              # Start all services
docker-compose down               # Stop all services
docker-compose ps                 # List running services
docker-compose logs service-name  # View logs
docker exec -it container-name sh # Access container shell
```

**Maven:**
```bash
mvn clean install    # Build project
mvn clean test       # Run tests
mvn spring-boot:run  # Run Spring Boot app
mvn dependency:tree  # Show dependencies
```

**Git:**
```bash
git status           # Check changes
git add .            # Stage all changes
git commit -m "msg"  # Commit with message
git push             # Push to remote
git pull             # Pull from remote
git log --oneline    # View commit history
```

**PostgreSQL:**
```bash
# Connect to database
docker exec -it teamsync-postgres psql -U admin -d teamsync

# Useful commands in psql:
\dt                  # List tables
\d table_name        # Describe table
\l                   # List databases
\q                   # Quit
```

---

## 🎯 Success Metrics for Day 1

You've successfully completed Day 1 if:

✅ Docker services are running without errors
✅ You can access PostgreSQL database
✅ GitHub repository is created and code is pushed
✅ IDE is set up and can open the project
✅ You understand what JWT tokens are
✅ You have a basic understanding of Spring Security

---

## 💪 Motivation

You've just completed the foundation! Tomorrow we start building actual features. The hardest part of any project is setting up the infrastructure - you've already done that!

**Remember:**
- Don't try to understand everything at once
- Google errors and learn from them
- Every senior developer started exactly where you are
- This project will set you apart from 95% of internship applicants

---

## 📞 Need Help?

If you're stuck:
1. Check the error message carefully
2. Google the exact error message
3. Check Stack Overflow
4. Ask ChatGPT or Claude for help
5. Check project documentation

---

## 🎉 Day 1 Complete!

**Congratulations! You've completed Day 1!** 🚀

Tomorrow, we build the Auth Service and you'll see your first API working!

Get some rest and see you tomorrow! 💪
