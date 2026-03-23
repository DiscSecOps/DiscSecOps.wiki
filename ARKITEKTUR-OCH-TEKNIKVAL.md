![alt](url)Welcome to the DiscSecOps wiki!

[2_ARKITEKTUR_OCH_TEKNIKVAL.md](https://github.com/user-attachments/files/26089857/2_ARKITEKTUR_OCH_TEKNIKVAL.md)
---------------------
# Redovisning: Arkitektur och Teknikval
**Datum:** 3 mars 2026  
**Projekt:** DiscSecOps Social Application

---

## 🏗️ Systemarkitektur

### Översikt: Three-Tier Architecture

```
┌─────────────────────────────────────────────┐
│         Frontend (Presentation)             │
│    React + Vite + React Router              │
│         Port 3000/5173                      │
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

## 💻 Frontend-arkitektur

### Teknologier
- **React 18** - UI-bibliotek
- **Vite** - Modern build-tool (snabbare än Webpack)
- **React Router** - Client-side routing
- **Axios/Fetch** - HTTP-klient för API-anrop
- **JavaScript (ES6+)** - Programmeringsspråk

### Mapstruktur
```
frontend/
├── src/
│   ├── components/        # Återanvändbara komponenter
│   ├── pages/            # Sidor (LoginPage, RegisterPage, etc.)
│   ├── services/         # API-kommunikation
│   │   └── auth.service.js
│   ├── hooks/            # Custom React hooks
│   ├── context/          # React Context för state
│   ├── utils/            # Hjälpfunktioner
│   └── App.jsx           # Huvudkomponent
├── public/               # Statiska filer
├── index.html
├── package.json          # Dependencies
└── vite.config.js        # Build-konfiguration
```

### Design-mönster
- **Component-Based Architecture** - Modulära, återanvändbara komponenter
- **Single Page Application (SPA)** - Dynamisk sidladdning utan reload
- **State Management** - React Context + useState/useEffect
- **Service Layer** - Separerad API-logik från UI

---

## ⚙️ Backend-arkitektur

### Teknologier
- **FastAPI** - Modern Python web framework
- **Python 3.12** - Programmeringsspråk
- **Pydantic** - Data validering och serialisering
- **SQLAlchemy 2.0** - Async ORM för databasåtkomst
- **Alembic** - Databasmigrationer
- **Uvicorn** - ASGI-server

### Mapstruktur
```
backend/
├── app/
│   ├── api/
│   │   └── v1/
│   │       └── endpoints/
│   │           ├── auth.py         # Autentisering
│   │           ├── circles.py      # Circle CRUD
│   │           ├── circle_members.py
│   │           ├── posts.py        # Inlägg CRUD
│   │           └── users.py        # Användarsökning
│   ├── core/
│   │   ├── config.py              # Konfiguration
│   │   ├── security.py            # JWT, hashing
│   │   └── db.py                  # DB connection
│   ├── db/
│   │   ├── models.py              # SQLAlchemy models
│   │   └── database.py            # Session management
│   ├── schemas/
│   │   ├── auth.py                # Pydantic schemas
│   │   └── social.py
│   └── main.py                    # FastAPI app
├── tests/
│   ├── unit/                      # Enhetstester
│   ├── integration/               # Integrationstester
│   └── e2e/                       # End-to-end tester
├── alembic/                       # Databasmigrationer
└── pyproject.toml                 # Dependencies
```

### Design-mönster
- **Layered Architecture** - Separation of concerns
  - API Layer (endpoints)
  - Business Logic Layer (services)
  - Data Access Layer (models, database)
- **Dependency Injection** - FastAPI's DI-system
- **Repository Pattern** - Databasåtkomst abstraherad
- **Schema Pattern** - Pydantic för request/response validation

### API-design
- **RESTful API** - Standard HTTP-metoder (GET, POST, PUT, DELETE)
- **Versioned API** - `/api/v1/` för framtida kompatibilitet
- **JSON Format** - Standardiserat dataformat
- **HTTP Status Codes** - Semantiska statuskoder
  - 200 OK
  - 201 Created
  - 400 Bad Request
  - 401 Unauthorized
  - 404 Not Found
  - 500 Internal Server Error

---

## 🗄️ Databasarkitektur

### Teknologi
- **PostgreSQL 16** - Relationsdatabas
- **Alpine Linux** - Lättviktig container-image
- **Async SQLAlchemy** - Asynkron ORM

### Schema-design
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

### Indexering
- Primary keys (automatiskt indexerade)
- Unique constraints på username, email
- Foreign keys för relationell integritet
- Indexerade fält: session_token, user_id

---

## 🐳 Containerarkitektur (Docker)

### Docker Compose-struktur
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
- **Fluxbox Desktop** - Lätt desktop-miljö för Playwright
- **VNC Server** - Port 6080 för GUI-åtkomst
- **Python 3.12** - Med uv package manager
- **Node.js 22 LTS** - För frontend
- **Playwright** - Förinstallerade browsers

---

## 🔧 Teknikval och Motiveringar

Alpine - Secure & minimal

### Varför FastAPI?
✅ **Snabb** - En av de snabbaste Python-ramverken  
✅ **Modern** - Async/await support nativt  
✅ **Automatisk dokumentation** - OpenAPI/Swagger built-in  
✅ **Type hints** - Pydantic för validering  
✅ **Developer Experience** - Bra felmeddelanden och autocomplete  

### Varför React?
✅ **Populär** - Stor community och ekosystem  
✅ **Component-based** - Återanvändbar kod  
✅ **Virtual DOM** - Snabb rendering  
✅ **Flexibel** - Kan kombineras med andra bibliotek  

### Varför PostgreSQL?
✅ **ACID-compliant** - Dataintegrity  
✅ **Relationsdatabas** - Perfekt för social network-data  
✅ **JSON-support** - Flexibilitet när det behövs  
✅ **Robust** - Beprövad i produktion  
✅ **Open source** - Gratis och aktivt underhållet  

### Varför Vite (istället för Webpack)?
✅ **Snabbare** - Hot Module Replacement (HMR) i millisekunder  
✅ **Enklare konfiguration** - Mindre boilerplate  
✅ **Modern** - Använder native ES modules  
✅ **Bättre DX** - Instant server start  

### Varför Docker?
✅ **Konsistens** - Samma miljö överallt (dev, test, prod)  
✅ **Isolation** - Inga konflikter med host-system  
✅ **Reproducerbar** - Exakt samma setup för alla i teamet  
✅ **DevContainer** - Perfekt integration med VS Code  

---

## 🔄 Kommunikationsflöde

### Autentiseringsflöde
```
1. User → Frontend: Fyller i login-formulär
2. Frontend → Backend: POST /api/v1/auth/login
   {
     "username": "johndoe",
     "password": "SecurePass123!"
   }
3. Backend: Verifierar lösenord (Argon2)
4. Backend: Genererar JWT token
5. Backend → Frontend: 200 OK
   {
     "access_token": "eyJhbGc...",
     "token_type": "bearer"
   }
6. Frontend: Sparar token i localStorage/sessionStorage
7. Frontend: Alla efterföljande requests inkluderar:
   Authorization: Bearer eyJhbGc...
```

### Dataflöde (Create Post)
```
1. User → Frontend: Skriver inlägg i formulär
2. Frontend: Validerar input (titel, innehåll)
3. Frontend → Backend: POST /api/v1/posts
   Headers: Authorization: Bearer <token>
   Body: {
     "title": "Mitt inlägg",
     "content": "Detta är innehållet...",
     "circle_id": 123
   }
4. Backend: Validerar token (JWT decode)
5. Backend: Validerar schema (Pydantic)
6. Backend: Kontrollerar behörigheter (user är medlem i circle)
7. Backend → Database: INSERT INTO posts...
8. Database → Backend: Returnerar skapad post med ID
9. Backend → Frontend: 201 Created
   {
     "id": 456,
     "title": "Mitt inlägg",
     "author_id": 1,
     "created_at": "2026-03-01T10:30:00Z"
   }
10. Frontend: Uppdaterar UI med nya inlägget
```

---

## 🧪 Testarkitektur

### Testpyramid
```
         /\
        /E2E\          3 E2E-tester (Browser)
       /─────\
      /Integ-\        45 Integrationstester (API)
     /────────\
    /   Unit   \      127 Enhetstester (Logik)
   /───────────\
```

### Testtyper
1. **Unit Tests (127 st)**
   - Testar isolerade funktioner
   - Ingen databas/API
   - Snabbast (~15 sekunder)
   
2. **Integration Tests (45 st)**
   - Testar API-endpoints
   - Använder test-databas
   - Medel hastighet (~2 minuter)
   
3. **E2E Tests (3 st)**
   - Testar fullständiga användarflöden
   - Playwright browser automation
   - Långsammast (~5 minuter)

---

## 📊 Arkitekturdiagram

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

## 🎯 Viktiga Arkitekturbeslut

### 1. Async vs Sync
**Beslut:** Async (SQLAlchemy + FastAPI)  
**Motivering:** Bättre prestanda för I/O-tunga operationer (databas, API-calls)

### 2. Monolith vs Microservices
**Beslut:** Monolith  
**Motivering:** Enklare för mindre team, snabbare utveckling, färre deployment-problem

### 3. JWT vs Session
**Beslut:** JWT (med session-alternativ)  
**Motivering:** Stateless, skalbart, fungerar bra med SPA

### 4. ORM vs Raw SQL
**Beslut:** SQLAlchemy ORM  
**Motivering:** Type safety, migrationer, mindre SQL-injection risk

### 5. REST vs GraphQL
**Beslut:** REST  
**Motivering:** Enklare att implementera, mindre learning curve, tillräckligt för våra behov

---

## 📚 Teknisk Stack - Sammanfattning

| Lager | Teknologi | Version | Roll |
|-------|-----------|---------|------|
| Frontend | React | 18 | UI-framework |
| | Vite | 5.x | Build-tool |
| | JavaScript | ES6+ | Språk |
| Backend | FastAPI | Latest | Web framework |
| | Python | 3.12 | Språk |
| | Pydantic | 2.x | Validering |
| | SQLAlchemy | 2.0 | ORM |
| Database | PostgreSQL | 16 | Databas |
| Container | Docker | Latest | Containerisering |
| | Docker Compose | Latest | Orchestration |
| Testing | Pytest | 9.x | Test framework |
| | Playwright | 1.58 | E2E testing |
| Security | Argon2 | Latest | Password hashing |
| | PyJWT | Latest | JWT tokens |

---

