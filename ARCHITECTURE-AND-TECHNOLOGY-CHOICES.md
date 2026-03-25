[2_ARCHITECTURE_AND_TECHNOLOGY_CHOICES.md](https://github.com/user-attachments/files/26219850/2_ARCHIITECTURE_AND_TECHNOLOGY_CHOICES.md)
---------------------
# Presentation: Architecture and Technology choices
**Date:** 3 March 2026  
**Last Edited:** 24 March 2026  
**Project:** DiscSecOps Social Application

---

## 🏗️ System architecture

### Overview: Three-Tier Architecture

```
┌─────────────────────────────────────────────┐
│         Frontend (Presentation)             │
│    React + Vite + React Router              │
│         Port 3000/6080                      │
└─────────────────┬───────────────────────────┘
                  │ HTTP/REST API
                  │ JSON
┌─────────────────▼───────────────────────────┐
│         Backend (Application)               │
│    FastAPI + Python 3.12                    │
│         Port 8000                           │
└─────────────────┬───────────────────────────┘
                  │ SQL Queries
                  │ Async I/O
┌─────────────────▼───────────────────────────┐
│         Database (Data)                     │
│    PostgreSQL 16 + Alpine                   │
│         Port 5432                           │
└─────────────────────────────────────────────┘
```

---

## 💻 Frontend architecture

### Technologies
- **React 19** - UI library
- **Vite** - Modern build-tool (faster than Webpack)
- **React Router** - Client-side routing
- **Axios/Fetch** - HTTP client for API calls
- **JavaScript (ES6+)** - Programming language

### Folder Structure
```
frontend/
├── src/
│   ├── components/       # Re-usable components
│   ├── config/           # Environment variable configuration
│   ├── contexts/         # React Context for state
│   ├── hooks/            # Custom React hooks
│   ├── pages/            # Pages (LoginPage, RegisterPage, etc.)
│   ├── routes/           # Route protection
│   ├── services/         # API communication
│   │   └── auth.service.js
│   ├── utils/            # Help functions
│   └── App.jsx           # Main component
├── public/               # Static files
├── index.html
├── package.json          # Dependencies
├── vite.config.js        # Build configuration
└── tests/
    └── unit/             # Unit tests
```

### Design patterns
- **Component-Based Architecture** - Modular, reusable components
- **Single Page Application (SPA)** - Dynamic page loading without reload
- **State Management** - React Context + useState/useEffect
- **Service Layer** - Separated API logic from UI

---

## ⚙️ Backend architecture

### Technologies
- **FastAPI** - Modern Python web framework
- **Python 3.12** - Programming Language
- **Pydantic** - Data Validation and Serialization
- **SQLAlchemy 2.0** - Async ORM for Database Access
- **Alembic** - Database Migrations
- **Uvicorn** - ASGI Server

### Folder structure
```
backend/
├── app/
│   ├── api/
│   │   └── v1/
│   │       └── endpoints/
│   │           ├── auth.py         # Authentication
│   │           ├── circles.py      # Circle CRUD
│   │           ├── circle_members.py
│   │           ├── posts.py        # Post CRUD
│   │           └── users.py        # User search
│   ├── core/
│   │   ├── config.py              # Configuration
│   │   ├── security.py            # JWT, hashing
│   │   └── db.py                  # DB connection
│   ├── db/
│   │   ├── models.py              # SQLAlchemy models
│   │   └── database.py            # Session management
│   ├── schemas/
│   │   ├── auth.py                # Pydantic schemas for user related requests/responses
│   │   └── social.py              # Pydantic schemas for circles and posts related requests/responses
│   └── main.py                    # FastAPI app
├── tests/
│   ├── unit/                      # Unit tests
│   ├── integration/               # Integration tests
│   ├── e2e/                       # End-to-end tests
│   └── conftest.py                # Configuration for tests
├── alembic/                       # Database migrations
└── pyproject.toml                 # Dependencies
```

### Design patterns
- **Layered Architecture** - Separation of concerns
  - API Layer (endpoints)
  - Business Logic Layer (services)
  - Data Access Layer (models, database)
- **Dependency Injection** - FastAPI's DI-system
- **Repository Pattern** - Database access abstracted
- **Schema Pattern** - Pydantic for request/response validation

### API-design
- **RESTful API** - Standard HTTP methods (GET, POST, PUT, DELETE)
- **Versioned API** - `/api/v1/` for future compatibility
- **JSON Format** - Standardized data format
- **HTTP Status Codes** - Semantic status codes
  - 200 OK
  - 201 Created
  - 400 Bad Request
  - 401 Unauthorized
  - 404 Not Found
  - 500 Internal Server Error

---

## 🗄️ Database Architecture

### Technology
- **PostgreSQL 16** - Relational Database
- **Alpine Linux** - Lightweight Container Image
- **Async SQLAlchemy** - Asynchronous ORM

### Schema design
```sql
-- User table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    hashed_password VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE
);

-- Circle table
CREATE TABLE circles (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    description VARCHAR(255),
    owner_id INTEGER REFERENCES users(id),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- CircleMember (many-to-many)
CREATE TABLE circle_members (
    circle_id INTEGER REFERENCES circles(id),
    user_id INTEGER REFERENCES users(id),
    role VARCHAR(20) DEFAULT 'member',
    joined_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    PRIMARY KEY (circle_id, user_id)
);

-- Post table
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    content TEXT NOT NULL,
    author_id INTEGER REFERENCES users(id),
    circle_id INTEGER REFERENCES circles(id),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE
);
```

### Indexing
- Primary keys (automatically indexed)
- Unique constraints on username, email
- Foreign keys for relational integrity
- Indexed fields: session_token, user_id

---

## 🐳 Container architecture (Docker)

### Docker Compose structure
```yaml
services:
  app:                    # Dev container (VS Code)
    build: .devcontainer
    volumes:
      - ../:/workspace
    network_mode: service:db
    
  db:                     # Development database
    image: postgres:16-alpine
    ports:
      - "5433:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    
  test_db:                # Test database (in-memory)
    image: postgres:16-alpine
    ports:
      - "5434:5432"
    tmpfs:
      - /var/lib/postgresql/data
```

### Dev Container Features
- **Fluxbox Desktop** - Lightweight desktop environment for Playwright
- **VNC Server** - Port 6080 for GUI access
- **Python 3.12** - With uv package manager
- **Node.js 22 LTS** - For frontend
- **Playwright** - Pre-installed browsers

---

## 🔧 Technology choices and Motivations

Alpine - Secure & minimal

### Why FastAPI?
✅ **Fast** - One of the fastest Python frameworks  
✅ **Modern** - Async/await support natively  
✅ **Automatic documentation** - OpenAPI/Swagger built-in  
✅ **Type hints** - Pydantic for validation  
✅ **Developer Experience** - Good error messages and autocomplete  

### Why React?
✅ **Popular** - Large community and ecosystem  
✅ **Component-based** - Reusable code  
✅ **Virtual DOM** - Fast rendering  
✅ **Flexible** - Can be combined with other libraries 

### Why PostgreSQL?
✅ **ACID-compliant** - Data integrity  
✅ **Relational database** - Perfect for social network data  
✅ **JSON support** - Flexibility when needed  
✅ **Robust** - Proven in production  
✅ **Open source** - Free and actively maintained  

### Why Vite (instead of Webpack)?
✅ **Faster** - Hot Module Replacement (HMR) in milliseconds  
✅ **Easier configuration** - Less boilerplate  
✅ **Modern** - Uses native ES modules  
✅ **Better DX** - Instant server start 

### Why Docker?
✅ **Consistency** - Same environment everywhere (dev, test, prod)  
✅ **Isolation** - No conflicts with host systems  
✅ **Reproducible** - Exactly the same setup for everyone in the team  
✅ **DevContainer** - Perfect integration with VS Code  

---

## 🔄 Communication Flow

### Session-based Authentication Flow
```
1. User → Frontend: Fills in login form
2. Frontend → Backend: POST /api/v1/auth/login
   {
     "username": "johndoe",
     "password": "SecurePass123!"
   }
3. Backend: Verifies password (Argon2)
4. Backend: Generates session token
5. Backend: Stores session in database
5. Backend → Frontend: 200 OK
   {
     "success": "true",
     "username": "johndoe",
     "session_token": "ZJSr..."
   }
6. Frontend: Saves token in cookie on browser
7. Frontend: All subsequent requests include:
   session_token: ZJSr...
```

### JWT Authentication Flow
```
1. User → Frontend: Fills in login form
2. Frontend → Backend: POST /api/v1/auth/login
   {
     "username": "johndoe",
     "password": "SecurePass123!"
   }
3. Backend: Verifies password (Argon2)
4. Backend: Generates JWT token
5. Backend → Frontend: 200 OK
   {
     "access_token": "eyJhbGc...",
     "token_type": "bearer"
   }
6. Frontend: Saves token in localStorage/sessionStorage
7. Frontend: All subsequent requests include:
   Authorization: Bearer eyJhbGc...
```

### Dataflow (Create Post)
```
1. User → Frontend: Writes post in form
2. Frontend: Validates input (title, content)
3. Frontend → Backend: POST /api/v1/posts
   Headers: Authorization: Bearer <token>
   Body: {
      "title": "My post",
      "content": "This is the content...",
      "circle_id": 123
   }
4. Backend: Validates token (JWT decode)
5. Backend: Validates schema (Pydantic)
6. Backend: Checks permissions (user is a member of circle)
7. Backend → Database: INSERT INTO posts...
8. Database → Backend: Returns created post with ID
9. Backend → Frontend: 201 Created
   {
     "id": 456,
     "title": "My post
     "author_id": 1,
     "created_at": "2026-03-01T10:30:00Z"
   }
10. Frontend: Updates UI with new post
```

---

## 🧪 Test Architecture

### Test Pyramid
```
         /\
        /E2E\          3 E2E-tester (Browser)
       /─────\
      /Integ-\        45 Integration tests (API)
     /────────\
    /   Unit   \      127 Unit tests (Logic)
   /───────────\
```

### Test types
1. **Unit Tests (127 st)**
   - Tests isolated functions
   - No database/API
   - Fastest (~15 seconds)
   
2. **Integration Tests (45 st)**
   - Tests API endpoints
   - Uses test database
   - Average speed (~2 minutes)
   
3. **E2E Tests (3 st)**
   - Tests full user flows
   - Playwright browser automation
   - Slowest (~5 minutes)

---

## 📊 Architecture diagram

### Deployment Architecture
```
┌──────────────────────────────────────────────────────┐
│                    GitHub                            │
│              (Source Code Repository)                │
└────────────┬─────────────────────────────────────────┘
             │
             │ git push
             │
┌────────────▼─────────────────────────────────────────┐
│               GitHub Actions                         │
│         (CI/CD Pipeline)                             │
│  - Run tests                                         │
│  - Build containers                                  │
│  - Security scans                                    │
└────────────┬─────────────────────────────────────────┘
             │
             │ deploy
             │
┌────────────▼─────────────────────────────────────────┐
│            Production Environment                    │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐      │
│  │  Frontend  │  │  Backend   │  │  Database  │      │
│  │   Container│  │  Container │  │  Container │      │
│  └────────────┘  └────────────┘  └────────────┘      │
└──────────────────────────────────────────────────────┘
```

---

## 🎯 Key Architecture Decisions

### 1. Async vs Sync
**Decision:** Async (SQLAlchemy + FastAPI)  
**Reason:** Better performance for I/O-heavy operations (database, API calls)  

### 2. Monolith vs Microservices
**Decision:** Monolith  
**Reason:** Easier for smaller teams, faster development, fewer deployment issues  

### 3. JWT vs Session
**Decision:** Session (with JWT option)  
**Reason:** Stateful, easier for smaller teams, works well with full-stack applications  

### 4. ORM vs Raw SQL
**Decision:** SQLAlchemy ORM  
**Motivation:** Type safety, migrations, less SQL injection risk  

### 5. REST vs GraphQL
**Decision:** REST  
**Motivation:** Easier to implement, less learning curve, sufficient for our needs  

---

## 📚 Technical Stack - Summary

| Layer | Technology | Version | Roll |
|-------|-----------|---------|------|
| Frontend | React | 19 | UI-framework |
| | Vite | 5.x | Build-tool |
| | JavaScript | ES6+ | Language |
| Backend | FastAPI | Latest | Web framework |
| | Python | 3.12 | Language |
| | Pydantic | 2.x | Validation |
| | SQLAlchemy | 2.0 | ORM |
| Database | PostgreSQL | 16 | Database |
| Container | Docker | Latest | Containerization |
| | Docker Compose | Latest | Orchestration |
| Testing | Pytest | 9.x | Test framework |
| | Pytest-BDD | 8.1 | BDD plugin
| | Playwright | 1.58 | E2E testing |
| Security | Argon2 | Latest | Password hashing |
| | PyJWT | Latest | JWT tokens |

---

