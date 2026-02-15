# GitHub Repository Setup Guide

Follow these steps to set up your GitHub repository for TeamSync.

---

## Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com)
2. Click the **+** icon in the top right → **New repository**
3. Fill in the details:
   - **Repository name:** `teamsync` (or your preferred name)
   - **Description:** "Real-time collaboration platform built with Spring Boot microservices, WebSockets, Kafka, and Docker"
   - **Visibility:** Public (recommended for portfolio projects)
   - **DO NOT** initialize with README (we already have one)
4. Click **Create repository**

---

## Step 2: Initialize Git Locally

Open terminal in your project directory:

```bash
cd teamsync

# Initialize git repository
git init

# Create .gitignore file
cat > .gitignore << 'EOF'
# Compiled class files
*.class

# Log files
*.log

# Package Files
*.jar
*.war
*.nar
*.ear
*.zip
*.tar.gz
*.rar

# Maven
target/
pom.xml.tag
pom.xml.releaseBackup
pom.xml.versionsBackup
pom.xml.next
release.properties
dependency-reduced-pom.xml
buildNumber.properties
.mvn/timing.properties
.mvn/wrapper/maven-wrapper.jar

# Gradle
.gradle
build/
!gradle/wrapper/gradle-wrapper.jar
!**/src/main/**/build/
!**/src/test/**/build/

# IDE Files
.idea/
*.iws
*.iml
*.ipr
.vscode/
.settings/
.project
.classpath

# OS Files
.DS_Store
Thumbs.db

# Spring Boot
HELP.md
.attach_pid*

# Logs
logs/
*.log

# Environment variables
.env
.env.local
application-local.yml

# Docker volumes
postgres-data/
redis-data/
kafka-data/
minio-data/

# Test coverage
.jacoco/
EOF

# Add all files
git add .

# Make initial commit
git commit -m "Initial commit: Project structure and documentation"
```

---

## Step 3: Connect to GitHub

Replace `YOUR_USERNAME` with your GitHub username:

```bash
git remote add origin https://github.com/YOUR_USERNAME/teamsync.git
git branch -M main
git push -u origin main
```

---

## Step 4: Set Up GitHub Project Board (Optional but Recommended)

This helps track your progress:

1. Go to your repository on GitHub
2. Click **Projects** tab → **New project**
3. Choose **Board** template
4. Name it "TeamSync Development"
5. Create columns:
   - **Backlog** (To Do)
   - **In Progress**
   - **Testing**
   - **Done**

---

## Step 5: Create Issues for Each Feature

Create GitHub issues for tracking. Here are some starter issues:

### Week 1 Issues:
```markdown
## Issue 1: Set up project structure
- [ ] Create all service directories
- [ ] Add Maven/Gradle files
- [ ] Set up Docker Compose
- [ ] Configure PostgreSQL, Redis, Kafka

## Issue 2: Implement Auth Service
- [ ] User registration endpoint
- [ ] Login with JWT generation
- [ ] Token validation
- [ ] Password hashing
- [ ] Unit tests

## Issue 3: Set up API Gateway
- [ ] Configure Spring Cloud Gateway
- [ ] Add routing rules
- [ ] Implement authentication filter
- [ ] Add rate limiting
```

---

## Step 6: Set Up GitHub Actions (CI/CD) - Optional

Create `.github/workflows/ci.yml`:

```yaml
name: CI Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
    
    - name: Build with Maven
      run: |
        cd auth-service && mvn clean install
        cd ../chat-service && mvn clean install
        cd ../user-service && mvn clean install
    
    - name: Run Tests
      run: |
        cd auth-service && mvn test
        cd ../chat-service && mvn test
        cd ../user-service && mvn test
    
    - name: Build Docker Images
      run: docker-compose build
```

---

## Step 7: Add Useful GitHub Labels

Go to **Issues** → **Labels** and create:

- `enhancement` - New features
- `bug` - Bug fixes
- `documentation` - Documentation updates
- `high-priority` - Critical tasks
- `in-progress` - Currently working on
- `week-1`, `week-2`, etc. - Week-based labels

---

## Step 8: Write Good Commit Messages

Follow this format:

```bash
# Feature
git commit -m "feat(auth): Add user registration endpoint"

# Bug fix
git commit -m "fix(chat): Fix WebSocket connection timeout"

# Documentation
git commit -m "docs: Update API documentation"

# Refactoring
git commit -m "refactor(user): Improve user service performance"

# Test
git commit -m "test(auth): Add unit tests for JWT validation"
```

---

## Step 9: Create Development Branches

```bash
# Create develop branch
git checkout -b develop
git push -u origin develop

# Create feature branches from develop
git checkout -b feature/auth-service
git checkout -b feature/chat-service
git checkout -b feature/user-service
```

**Workflow:**
- `main` - Production-ready code
- `develop` - Integration branch
- `feature/*` - Feature development
- `bugfix/*` - Bug fixes

---

## Step 10: Add Repository Badges

Update your README.md with badges at the top:

```markdown
[![Build Status](https://github.com/YOUR_USERNAME/teamsync/workflows/CI%20Pipeline/badge.svg)](https://github.com/YOUR_USERNAME/teamsync/actions)
[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
```

---

## Step 11: Regular Commits

Commit frequently with meaningful messages:

```bash
# End of each day
git add .
git commit -m "feat(auth): Complete user registration and login"
git push origin feature/auth-service

# When feature is complete
git checkout develop
git merge feature/auth-service
git push origin develop
```

---

## Best Practices

### DO:
✅ Commit small, focused changes
✅ Write clear commit messages
✅ Create pull requests for code review (even self-review)
✅ Keep main branch stable
✅ Update README as you build
✅ Add comments to complex code

### DON'T:
❌ Commit build artifacts (target/, .class files)
❌ Commit sensitive data (.env files, API keys)
❌ Make huge commits with 50+ file changes
❌ Use vague commit messages like "fixed stuff"
❌ Push directly to main without testing

---

## Recommended GitHub Repository Structure

```
teamsync/
├── .github/
│   └── workflows/
│       └── ci.yml
├── api-gateway/
├── auth-service/
├── chat-service/
├── user-service/
├── file-service/
├── notification-service/
├── common/
├── docs/
│   ├── architecture.md
│   ├── api-documentation.md
│   └── deployment-guide.md
├── database/
│   └── schema.sql
├── postman/
│   └── TeamSync-API.postman_collection.json
├── .gitignore
├── docker-compose.yml
├── README.md
├── PROJECT_ROADMAP.md
└── LICENSE
```

---

## Daily Workflow Example

```bash
# Morning - Start new feature
git checkout develop
git pull origin develop
git checkout -b feature/add-message-reactions

# Work on code...
# Make changes to chat-service

# Test locally
mvn test
docker-compose up -d

# Afternoon - Commit progress
git add chat-service/
git commit -m "feat(chat): Add emoji reactions to messages"
git push origin feature/add-message-reactions

# Evening - Merge when complete
git checkout develop
git merge feature/add-message-reactions
git push origin develop

# Update main when stable
git checkout main
git merge develop
git push origin main
```

---

## Quick Reference Commands

```bash
# Check status
git status

# See commit history
git log --oneline

# Create branch
git checkout -b feature/name

# Switch branch
git checkout branch-name

# Merge branch
git merge feature/name

# Delete branch
git branch -d feature/name

# Undo last commit (keep changes)
git reset --soft HEAD~1

# View remote
git remote -v

# Pull latest changes
git pull origin main
```

---

## Pro Tips for Portfolio Projects

1. **Pin your repository** on your GitHub profile
2. **Add topics/tags**: java, spring-boot, microservices, websocket, kafka, docker
3. **Star count matters** - ask friends to star it
4. **Add a demo video** in README (Loom, YouTube)
5. **Screenshot showcase** - Add images of your architecture
6. **Keep main branch green** - Don't push broken code
7. **Write a CHANGELOG.md** to track progress
8. **Add LICENSE file** (MIT is common for portfolio)

---

## Next Steps

Once your repository is set up:

1. ✅ Clone on your machine
2. ✅ Start with Auth Service (Week 1)
3. ✅ Commit daily
4. ✅ Push to GitHub every evening
5. ✅ Update README with progress

**Your GitHub repository is now ready to showcase your work!** 🚀
