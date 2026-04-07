# ☁️ Cloud Environment Comparison – DiscSecOps Social App
**Haidar Alany | 2026-04-07**

---

## Projektets krav (från vår stack)

| Komponent | Teknologi |
|-----------|-----------|
| Frontend | React 19 + Vite (statiska filer) |
| Backend | FastAPI + Python 3.12 (Uvicorn) |
| Databas | PostgreSQL 16 |
| Container | Docker / Docker Compose |
| CI/CD | GitHub Actions |
| Auth | JWT + Sessions |

**Krav på molnplattform:**
- Stöd för Docker-containers (eller alternativ deploy)
- PostgreSQL-databas
- Hantering av environment variables/secrets
- HTTPS automatiskt
- Gratis tier eller låg kostnad (skolprojekt)
- Helst automatiserad deployment från GitHub

---

## Jämförelse – 5 alternativ

### 1. 🟦 Railway
| | |
|--|--|
| **Pris** | Gratis tier: $5 kredit/månad (räcker för dev) |
| **PostgreSQL** | ✅ Inbyggd PostgreSQL-service |
| **Docker** | ✅ Deployar automatiskt från Dockerfile |
| **HTTPS** | ✅ Automatiskt |
| **GitHub integration** | ✅ Auto-deploy vid push |
| **Env vars/secrets** | ✅ Dashboard + CLI |
| **Svårighetsgrad** | ⭐ Enkel |

**Passar oss:** Perfekt – deployar backend (FastAPI), frontend och PostgreSQL på samma plattform med minimal konfiguration.

---

### 2. 🟣 Fly.io
| | |
|--|--|
| **Pris** | Gratis tier: 3 shared VMs + 3 GB storage |
| **PostgreSQL** | ✅ Managed Postgres (Fly Postgres) |
| **Docker** | ✅ Deployar via Dockerfile |
| **HTTPS** | ✅ Automatiskt |
| **GitHub integration** | ✅ via GitHub Actions |
| **Env vars/secrets** | ✅ `fly secrets set` |
| **Svårighetsgrad** | ⭐⭐ Medel (CLI-baserad) |

**Passar oss:** Bra – ger mer kontroll, bra för fullstack-docker deploy. Lite mer CLI-arbete. Bra prestandaprofil för async FastAPI.

---

### 3. 🟠 Render
| | |
|--|--|
| **Pris** | Gratis tier: Web service (spinner ner efter 15 min inaktivitet) |
| **PostgreSQL** | ✅ Managed PostgreSQL (gratis 90 dagar) |
| **Docker** | ✅ Dockerfile eller native Python/Node |
| **HTTPS** | ✅ Automatiskt |
| **GitHub integration** | ✅ Auto-deploy |
| **Env vars/secrets** | ✅ Dashboard |
| **Svårighetsgrad** | ⭐ Enkel |

**Passar oss:** Enkel att sätta upp. **OBS:** Gratis tier "sover" – långsam första request. Inte idealisk för demo men fungerar för skolprojekt.

---

### 4. 🔵 Azure (Student)
| | |
|--|--|
| **Pris** | Azure for Students: $100 kredit/år (gratis med skolmail) |
| **PostgreSQL** | ✅ Azure Database for PostgreSQL |
| **Docker** | ✅ Azure Container Apps / App Service |
| **HTTPS** | ✅ Automatiskt |
| **GitHub integration** | ✅ Azure DevOps / GitHub Actions |
| **Env vars/secrets** | ✅ Azure Key Vault + App Settings |
| **Svårighetsgrad** | ⭐⭐⭐ Komplex (mycket konfiguration) |

**Passar oss:** Kraftfullt och professionellt. **Overkill för skolprojekt** men imponerar i presentation. Bra om vi vill visa DevSecOps i enterprise-miljö.

---

### 5. 🟡 Vercel + Neon (Combo)
| | |
|--|--|
| **Pris** | Båda helt gratis tier |
| **PostgreSQL** | ✅ Neon (serverless Postgres) – `config.py` nämner Neon redan! |
| **Docker** | ❌ Vercel deployar inte Docker direkt |
| **HTTPS** | ✅ Automatiskt |
| **GitHub integration** | ✅ Auto-deploy (Vercel) |
| **Env vars/secrets** | ✅ Vercel dashboard + Neon connection string |
| **Svårighetsgrad** | ⭐⭐ Medel (kräver separation frontend/backend) |

**Passar oss:** Frontend på Vercel, backend som serverless eller separat service. **Neon är redan nämnt i vår `config.py`** – databasen är halvt förberedd! Men Docker-arkitekturen måste byggas om.

---

## Sammanfattande jämförelse

| Platform        | Pris         | Postgres | Docker | Enkel? | Rekommendation       |
|-----------------|--------------|----------|--------|--------|----------------------|
| **Railway**     | Gratis/$5    | ✅       | ✅    | ⭐     | 🥇 **Bäst för oss** |
| **Fly.io**      | Gratis       | ✅       | ✅    | ⭐⭐   | 🥈 Bra alternativ   |
| **Render**      | Gratis       | ✅       | ✅    | ⭐      | 🥉 Enkel men sover  |
| **Azure**       | $100 kredit  | ✅       | ✅    | ⭐⭐⭐ | Enterprise-demo     |
| **Vercel+Neon** | Gratis       | ✅       | ❌    | ⭐⭐   | Neon redan i koden   |

---

## 🏆 Rekommendation: Railway

**Varför Railway passar DiscSecOps bäst:**

1. **Deployar vår exakta stack** – FastAPI-container + React + PostgreSQL på en plattform
2. **Auto-deploy från GitHub** – passar vår CI/CD pipeline direkt
3. **Gratis för skolprojekt** – $5/mån kredit täcker dev-miljön
4. **Secrets-hantering** – miljövariabler via dashboard (ersätter `.env`)
5. **Minimal omkonfiguration** – vår `Dockerfile` och `docker-compose` fungerar nästan direkt
6. **HTTPS ingår** – uppfyller kursplanens krav

**Alternativ om Railway inte fungerar:** Fly.io – ger mer kontroll och är också Docker-native.

---

## Praktiska nästa steg för deployment

```bash
# Railway CLI
npm install -g @railway/cli
railway login
railway init
railway up
railway variables set SECRET_KEY=xxx SESSION_SECRET_KEY=xxx
```

Eller via GitHub Actions:
```yaml
- name: Deploy to Railway
  uses: bervProject/railway-deploy@main
  with:
    railway_token: ${{ secrets.RAILWAY_TOKEN }}
    service: backend
```
