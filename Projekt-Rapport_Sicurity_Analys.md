# Projektrapport – DevSecOps & Säker Infrastruktur

**Grupp:** Camelia Ciuca, Mattias Hammarhorn, Haidar Alany, Shahzad Babar  
**Kurs:** DevSecOps & Säker Infrastruktur  
**Projekt:** DiscSecOps – Social webbapplikation med DevSecOps-pipeline  
**Datum:** April 2026

---

## 1. Introduktion

Det här projektet är en fortsättning på en social webbapplikation som utvecklades under den föregående DevOps-kursen. Applikationen heter DiscSecOps och är en plattform där användare kan registrera sig, logga in, skapa cirklar (grupper), bjuda in medlemmar och publicera inlägg.

Under den här kursen var uppgiften att ta applikationen från "fungerar lokalt" till att vara produktionsklar ur ett säkerhetsperspektiv. Det handlade om att:

- genomföra en strukturerad hotmodellering med STRIDE
- härda koden mot realistiska attackvektorer
- containerisera miljön så att alla fyra i gruppen jobbar identiskt
- bygga en automatiserad CI/CD-pipeline med inbyggda säkerhetskontroller
- driftsätta applikationen i molnet
- fundera på övervakning och incidenthantering

Arbetet har gjorts i grupp och alla fyra har bidragit till olika delar. Camelia har haft ett extra fokus på säkerhetsanalys och deployment-arkitektur, Mattias på CI/CD och workflow-optimering, Shahzad på backend-deployment och konfiguration, och Haidar på backend-säkerhet, rate limiting och testning.

---

## 2. Arkitektur – Före och Efter

### Före (DevOps-kursen)

Applikationen byggdes från grunden med en klassisk tre-lagers-arkitektur:

- **Frontend:** React 19 + Vite, SPA som körs i webbläsaren
- **Backend:** FastAPI (Python 3.12), REST API med asyncpg
- **Databas:** PostgreSQL 16

Det fanns en fungerande autentisering med sessionsbaserade cookies, grundläggande databasmodeller för användare, cirklar och inlägg, och en enkel CI-pipeline. Men ur ett säkerhetsperspektiv saknades mycket:

- Inga HTTP security headers
- Ingen rate limiting – login och register var öppna för brute force
- Lösenord hashades med en icke-optimal algoritm
- Deployment var manuell och ad hoc
- Inga automatiserade säkerhetsskanningar
- E2E-tester körde på varje PR mot en delad databas med icke-deterministisk process-cleanup via `pkill`

### Efter (DevSecOps-kursen)

Den nuvarande arkitekturen är väsentligt mer genomtänkt:

```
Internet
    │
    ├── GitHub Pages (React SPA, statisk hosting)
    │
    └── Render (FastAPI-backend, Python buildpack)
            │
            └── Render PostgreSQL 16 (privat nätverksanslutning)
```

**Vad som förändrades:**

- **Säkerhetsheaders** – ett custom middleware (`SecurityHeadersMiddleware`) sätter `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security` och `Referrer-Policy` på alla svar
- **Rate limiting** – `slowapi` begränsar `/auth/register` och `/auth/login` till 5 anrop per minut per IP-adress
- **Lösenordshashning** – uppgraderad till Argon2 via `pwdlib`, den algoritm som OWASP rekommenderar
- **CORS** – strikt konfigurerat med explicitbetydande lista av tillåtna origins, `allow_credentials=True` och separata inställningar för lokal- och produktionsmiljö
- **Session-cookies** – `httponly=True`, `secure=True` (produktion), `samesite="none"` (för cross-site requests i produktion) och `samesite="lax"` (lokalt)
- **Miljövariabler** – alla hemligheter hanteras via `.env`-filer och Render's secrets, aldrig hårdkodade
- **CI/CD** – sju separata GitHub Actions-workflows med tydlig separation av ansvar
- **Säkerhetsskanningar** – Trivy, bandit, pip-audit, npm audit, Gitleaks och CodeQL som automatiserade steg

---

## 3. Hotmodellering

Vi genomförde en strukturerad hotmodellering med **STRIDE-metoden** (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege). Hotmodelleringen täckte autentiseringsflödet, API-endpointsen och databaslagret.

### Identifierade hot och åtgärder

**Spoofing (identitetsförfalskning)**  
*Hot:* En angripare försöker logga in som annan användare via brute force eller stulna sessioner.  
*Åtgärd:* Rate limiting (5 försök/minut per IP), Argon2-hashning som är beräkningstung och motverkar offline-cracking, session-cookies med `httponly` och `secure` som förhindrar JavaScript-åtkomst och transport i klartext.

**Tampering (manipulation)**  
*Hot:* Manipulation av HTTP-requests för att injicera SQL eller ändra data man inte har rätt till.  
*Åtgärd:* SQLAlchemy med parametriserade queries (inga raw SQL-strängar), Pydantic v2-validering som slänger bort ogiltiga indata redan i API-lagret, rollbaserad åtkomstkontroll (circle owner/moderator/member).

**Repudiation (förnekande)**  
*Hot:* Användare förnekar att de utfört en åtgärd.  
*Åtgärd:* Strukturerad loggning via Pythons `logging`-modul, alla autentiseringshändelser loggas med IP och tidsstämpel.

**Information Disclosure (informationsläckage)**  
*Hot:* API returnerar för mycket information, eller känsliga data exponeras i felmeddelanden.  
*Åtgärd:* Security headers begränsar vad som läcks via browser-API:er. Felmeddelandena är generiska mot klienten. `X-Content-Type-Options: nosniff` och CSP förhindrar MIME-sniffing och XSS.

**Denial of Service**  
*Hot:* Massanrop mot registrering eller login lägger ner servern eller blockerar legitima användare.  
*Åtgärd:* Rate limiting via `slowapi`. Render's infrastruktur hanterar lastbalansering, men vi är medvetna om att in-memory storage inte skalar horisontellt – ett Redis-backend vore nästa steg om trafiken ökar.

**Elevation of Privilege (privilegieeskalering)**  
*Hot:* En vanlig användare försöker utföra adminåtgärder (t.ex. ta bort andras inlägg, ändra cirkelroller).  
*Åtgärd:* Varje endpoint kontrollerar användarens roll i cirkeln. Rollerna definieras i databasen och kan inte manipuleras via API:et utan rätt behörighet.

### Hotstatus

| Hot | Allvarlighetsgrad | Status |
|---|---|---|
| Brute force mot login | Hög | ✅ Åtgärdad (rate limiting + Argon2) |
| SQL-injektion | Hög | ✅ Åtgärdad (ORM + parameteriserade queries) |
| XSS via inlägg | Medium | ✅ Åtgärdad (CSP + nosniff) |
| Session-hijacking | Hög | ✅ Åtgärdad (httponly + secure cookies) |
| Privilege escalation | Medium | ✅ Åtgärdad (rollbaserad kontroll) |
| DoS mot API | Medium | ✅ Åtgärdad (rate limiting) |
| Secrets i kod | Hög | ✅ Åtgärdad (env-filer + Gitleaks) |
| Föråldrade beroenden | Medium | ✅ Åtgärdad (pip-audit + Trivy) |

---

## 4. Säkerhetsåtgärder

### 4.1 Argon2-lösenordshashning

Vi valde **Argon2** (via `pwdlib`) framför bcrypt och scrypt eftersom det är OWASPs nuvarande rekommendation för lösenordshashning. Argon2 är minneskrävande, vilket gör det extremt svårt att köra parallellt på GPU:er – det skyddar mot offline-cracking om databasen skulle läcka.

```python
# backend/app/core/security.py
from pwdlib import PasswordHash
from pwdlib.hashers.argon2 import Argon2Hasher

pwd_hasher = PasswordHash([Argon2Hasher()])
```

### 4.2 Rate Limiting med slowapi

Rate limiting implementerades på `/auth/register` och `/auth/login` med biblioteket **slowapi**, som är det rekommenderade valet för FastAPI (bygger på `limits`-biblioteket och stöder WSGI/ASGI).

Vi valde slowapi framför alternativ som `fastapi-limiter` (kräver Redis) och manuell middleware-lösning, eftersom:
- Det kräver ingen extern infrastruktur (in-memory storage räcker för vår skala)
- Det dekoratorbaserade API:et är rent och läsbart
- Det integrerar sömlöst med FastAPI:s request-lifecycle

```python
# backend/app/core/limiter.py
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)
```

```python
# backend/app/api/v1/endpoints/auth.py
@router.post("/register")
@limiter.limit("5/minute")
async def register(request: Request, ...):
    ...
```

Vid överträdelse returneras HTTP 429 med felmeddelande. Undantagshanteraren är typad för att satisfiera mypy:s striktare typkontroll.

### 4.3 Security Headers Middleware

Ett custom middleware sätter säkerhetsheaders på alla HTTP-svar:

| Header | Värde | Syfte |
|---|---|---|
| `Content-Security-Policy` | `default-src 'self'` m.fl. | Förhindrar XSS och data injection |
| `X-Frame-Options` | `DENY` | Förhindrar clickjacking |
| `X-Content-Type-Options` | `nosniff` | Förhindrar MIME-sniffing |
| `Strict-Transport-Security` | `max-age=31536000` | Tvingar HTTPS |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Begränsar referrer-läckage |

### 4.4 Session-baserad autentisering

Vi använder sessionsbaserade HTTP-only cookies istället för JWT-tokens i localStorage. Motivet är enkelt: cookies med `httponly=True` kan inte läsas av JavaScript, vilket eliminerar en hel klass av XSS-attacker. JWT i localStorage är ett vanligt mönster men ett säkerhetsproblem i praktiken.

Cookie-konfigurationen skiljer sig mellan miljöer:

```python
# Produktion
response.set_cookie(
    key="session_id",
    value=session_token,
    httponly=True,
    secure=True,        # Kräver HTTPS
    samesite="none",    # Krävs för cross-origin (GitHub Pages → Render)
    max_age=86400,
)
# Lokalt: secure=False, samesite="lax"
```

### 4.5 Miljöhantering

Alla hemligheter (databaslösenord, secret key, miljövariabler) hanteras via:
- `.env`-filer lokalt (exkluderade från Git via `.gitignore`)
- Render Environment Groups i produktion
- GitHub Actions Secrets för CI/CD

Vi använde `python-dotenv` och Pydantic `BaseSettings` för att ladda och validera miljövariabler vid startup. Om en obligatorisk variabel saknas kraschar applikationen direkt med ett tydligt felmeddelande – hellre ett tidigt krasch än ett tyst säkerhetsproblem.

---

## 5. Containerisering och Utvecklingsmiljö

### Dev Container

Hela gruppen jobbade i en **Dev Container** (VSCode Remote Containers). Det innebär att alla fyra körde exakt samma operativsystem (Ubuntu 24.04), Python-version (3.12), Node-version och verktygsuppsättning – oavsett om man har Mac, Windows eller Linux lokalt.

Fördelarna:
- Inga "works on my machine"-problem
- Alla har rätt verktyg installerade direkt
- Enkelt att onboarda nya teammedlemmar

### Docker Compose för lokal databas

Lokalt används `docker-compose.yaml` för att starta en PostgreSQL 16-instans. Testmiljön startar en separat PostgreSQL-instans på port 5434 för att undvika konflikter med utvecklingsdatabasen.

```yaml
services:
  db:
    image: postgres:16
    ports: ["5433:5432"]
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: app_db
```

### Varför inte Docker i produktion?

Det var ett tidigt beslut att inte köra Docker i produktion. Render erbjuder ett **Python buildpack** som hanterar beroenden, Alembic-migrationer och process-management utan att vi behöver underhålla en Dockerfile. Det förenklar deployment-pipelinen och minskar attackytan (ingen container runtime att säkra).

### Pakethantering med uv

Vi valde **uv** som Python-pakethanterare istället för pip. uv är skrivet i Rust och är 10–100× snabbare än pip. Det genererar en `uv.lock`-fil som garanterar reproducerbara installationer – samma paketversioner i dev, CI och produktion. Det är ett av de mer pragmatiska verktygen vi tog in och det lönade sig direkt i CI-tid.

---

## 6. CI/CD-pipeline

### Arkitektur: Separation of Concerns

Det ursprungliga CI-upplägget var monolitiskt – backend, frontend, databas och E2E-tester körde i ett enda flöde på varje PR. Det var dyrt, långsamt och instabilt (delad databas, `pkill` för processkill, icke-deterministisk ordning).

Vi refaktorerade till sju separata workflows med tydliga ansvarsområden:

| Workflow | Trigger | Innehåll |
|---|---|---|
| `backend-ci.yml` | PR till main | ruff, mypy, pytest (unit + integration) |
| `frontend-ci.yml` | PR till main | ESLint, Vitest |
| `e2e-tests.yml` | Push till main, manuellt | Playwright E2E mot live-miljö |
| `security-scans.yml` | PR till main, nightly | Trivy, bandit, pip-audit, npm audit, Gitleaks |
| `codeql.yml` | Push till main, weekly | GitHub CodeQL static analysis |
| `backend-deploy.yml` | Push till main | Deploy till Render |
| `frontend-deploy.yml` | Push till main | Deploy till GitHub Pages |

Dessutom är **Dependabot** konfigurerat för att automatiskt skapa PRs när beroenden har säkerhetsuppdateringar.

### Backend CI i detalj

Backend-CI:n körs på varje PR och inkluderar:

1. **ruff** – linting och import-sortering (snabbare än flake8/isort separat)
2. **mypy** – statisk typkontroll med `--strict`-inställningar
3. **pytest** – unit-tester + integrationstester mot en ephemeral PostgreSQL-instans (skapad i CI-jobbet, inte delad)
4. **uv** – snabb installation av beroenden med lockfile

En viktig detalj: integrationstesterna kör mot en riktig databas (inte mockar). Det gör att vi fångar SQL-relaterade buggar, migrationsfel och ORM-inkonsekvenser som enbart unit-tester missar.

### Säkerhetsskanningar

Vi valde en **kostnadsoptimerad** approach för säkerhetsskanningarna. Det ursprungliga upplägget körde tunga skanningar på varje push, vilket snabbt tömt GitHub Actions-minuter och artifact-lagring.

Det nuvarande upplägget kör:
- **Trivy** – sårbarhetsskanning av Python- och Node.js-beroenden (high/critical only)
- **bandit** – statisk analys av Python-kod för vanliga säkerhetsmönster
- **pip-audit** – kontroll av kända CVE:er i Python-beroenden
- **npm audit** – motsvarande för frontend-beroenden
- **Gitleaks** – detektion av hårdkodade hemligheter i Git-historiken
- **CodeQL** – Githubs egna deep static analysis (kör veckovis, inte per PR)

Skanningarna körs på PRs mot main och i ett nattligt schemalagt jobb. Artifact-retention är satt till tre dagar för att spara lagring.

### E2E-tester med Playwright

E2E-testerna är skrivna med **Playwright** och körs mot den deployade miljön (GitHub Pages + Render). De kör bara vid push till main eller manuellt – inte på varje PR. Det var ett medvetet val för att undvika den tidigare problematiken med instabila E2E-tester i CI.

Testscenarierna är specifikationsdrivna med Gherkin (`.feature`-filer i `docs/features/`), vilket gör dem läsbara för icke-tekniska teammedlemmar.

---

## 7. Deployment

### Railway → Render

Det tidiga planen var att deploya på **Railway**. Vi satte upp projektet och konfigurerade PostgreSQL-instanser, men stötte på ett genomgående problem: Railway's gratisnivå pausar databaser efter 30 dagars inaktivitet och har inkonsekvent PostgreSQL-stöd för det specifika setup vi hade. DATABASE_URL-formatet förväntades i ett specifikt format och konfigurationsdokumentationen var otydlig.

Efter utvärdering bytte vi till **Render**, som visade sig vara mer stabilt för vår use-case:

- PostgreSQL 16 med privat nätverksanslutning (intern URL, ingen exponering på internet)
- Python buildpack hanterar automatiskt `pip install` och Alembic-migrationer
- Free tier pausar inte aktiva databaser på samma aggressiva sätt
- Miljövariabler hanteras via Render Dashboard och kan grupperas (Environment Groups)

**Deployment-flöde (backend):**
1. Push till `main` triggar `backend-deploy.yml`
2. Render detekterar ändringen via webhook
3. Render kör `uv pip install -r requirements.txt`
4. `alembic upgrade head` körs som release command (migrerar databasen)
5. Uvicorn startar FastAPI-appen

**Deployment-flöde (frontend):**
1. Push till `main` triggar `frontend-deploy.yml`
2. GitHub Actions kör `npm run build`
3. Den statiska outputen (dist/) publiceras till GitHub Pages
4. Klart inom ~2 minuter

### Konfigurationshantering

En av de mer irriterande problemen vi stötte på var att `DATABASE_URL` i Render innehöll ett extra mellanslag i början av strängen, vilket orsakade en kryptisk anslutningsfel. Det här är ett typexempel på att miljöhantering kräver noggrannhet – ett osynligt tecken kan bryta hela deploymenten.

Lärdomen: validera alltid environment variables vid startup och logga anslutningssträngen (maskad) för debugging.

---

## 8. Övervakning och Incidenthantering

### Nuläge

Applikationen har grundläggande loggning via Pythons `logging`-modul. Alla autentiseringshändelser (inloggning, misslyckad inloggning, utloggning, registrering) loggas med IP-adress och tidsstämpel. Render samlar dessa loggar och gör dem tillgängliga i dashboarden under ~24 timmar.

### Vad vi hade velat ha

Ur ett produktionsperspektiv är loggning i ett dashboard inte tillräckligt. Vi diskuterade följande förbättringar som skulle vara naturliga nästa steg:

**Strukturerad loggning:** Exportera loggar i JSON-format till ett externt system (t.ex. Grafana Loki, Datadog eller en ELK-stack). Det gör det möjligt att söka, filtrera och sätta upp alerts.

**Metrics:** Exponera Prometheus-metrics via ett `/metrics`-endpoint. Det ger insyn i antal requests per endpoint, svarstider, felfrekvens och rate limit-träffar.

**Alerting:** Sätt upp alerts för:
- Ovanligt hög frekvens av 429-svar (aktiv brute force)
- Hög felfrekvens på 500-svar (applikationsfel)
- Lång svarstid (performance-degradering)

**Health checks:** `/health`-endpointen returnerar `{"status": "ok"}` och används av Render för att avgöra om instansen är live. Det är en grundläggande form av readiness check.

### Incidenthantering

Vi har ingen formell incidentprocess för det här projektet, men vi diskuterade hur en sådan skulle se ut i en verklig miljö:

1. **Detektion** – automatisk alert triggas (t.ex. spike i 429-responses)
2. **Triage** – se loggar för att identifiera källa (IP-adress, tidsmönster)
3. **Begränsning** – IP-blockering (t.ex. via Cloudflare eller nginx-regler)
4. **Utredning** – gå igenom loggar för att förstå om attacken lyckades
5. **Återhämtning** – verifiera att systemet fungerar normalt
6. **Post-mortem** – dokumentera och förbättra

---

## 9. Slutlig Reflektion

### Om projektet

DiscSecOps startade som en ganska vanlig webbapplikation och är nu något vi faktiskt kan kalla säker och produktionsklar. Det är inte en trivial förändring. Security headers, rate limiting, Argon2-hashning, strukturerade CI/CD-workflows, automatiserade säkerhetsskanningar, och en reproducerbar deployment-pipeline – varje del är liten för sig, men tillsammans utgör de ett försvar på djupet.

Det som överraskar oss mest i efterhand är hur mycket säkerhet handlar om *process* snarare än enskilda tekniska lösningar. Rate limiting är en teknik, men det är processen (hotmodellering → identifiera DoS-risk → implementera → testa → verifiera i CI) som ger den verkliga effekten. Utan den processen hade vi förmodligen missat det.

### Teknologival – Sammanfattning och Motivering

| Teknologi | Varför vi valde det |
|---|---|
| **FastAPI** | Async-first, automatisk OpenAPI-dokumentation, Pydantic-integration, snabbt |
| **Python 3.12** | Teamets starkaste språk, utmärkt ekosystem för säkerhetsverktyg |
| **Pydantic v2** | Validering i API-lagret – säkerhetsbarriär mot ogiltig input |
| **SQLAlchemy 2.0 async** | ORM med parametriserade queries (SQL-injektion-skydd), async-stöd |
| **Alembic** | Versionshantering av databasschemat, kan köras som release command |
| **Argon2 (pwdlib)** | OWASPs rekommendation, minneskrävande, svår att cracka offline |
| **slowapi** | Rate limiting för FastAPI, ingen Redis krävs, rent dekoratorbaserat API |
| **React 19 + Vite** | Modern SPA, snabb HMR under utveckling, liten produktionsbundle |
| **JavaScript ES6+** | Teamets befintliga kompetens från föregående kurs |
| **PostgreSQL 16** | ACID-kompatibel, öppen källkod, utmärkt stöd i SQLAlchemy |
| **asyncpg** | Snabbaste asynkrona PostgreSQL-drivern för Python |
| **Docker + Dev Containers** | Reproducerbar miljö för alla fyra i teamet |
| **uv** | 10-100× snabbare än pip, lockfile för reproducerbara builds |
| **GitHub Actions** | Inbyggt i GitHub, gratis för öppen källkod, stort ekosystem |
| **Render** | Stabil gratisnivå, Python buildpack, privat nätverksanslutning till DB |
| **GitHub Pages** | Gratis statisk hosting, automatiserat via Actions |
| **ruff** | Snabbaste Python-lintaren, ersätter flake8 + isort + pyupgrade |
| **mypy** | Statisk typkontroll, fångar fel innan runtime |
| **bandit** | Python-specifik säkerhetsanalys, letar efter vanliga säkerhetsmissar |
| **pip-audit** | Kontrollerar beroenden mot kända CVE-databaser |
| **Trivy** | Bred sårbarhetsskanner (beroenden + container-images) |
| **Gitleaks** | Förhindrar att hemligheter committas till Git-historiken |
| **CodeQL** | Djup statisk analys av GitHub, kör veckovis |
| **pytest + httpx** | Komplett testpyramid: unit → integration → system |
| **Playwright** | E2E-tester mot verklig webbläsare, BDD-kompatibelt |

### Om utbildningen

Kursen har gett oss ett säkerhetstänkande som vi inte hade från DevOps-kursen. Det handlar inte om att lära sig en specifik teknik – det handlar om att förändra hur man tänker på ett system. Frågan "fungerar det?" ersätts av "fungerar det, och vad händer när någon försöker missbruka det?".

Det som vi tar med oss mest:
- **Hotmodellering är inte en akademisk övning.** Det är ett konkret verktyg för att prioritera säkerhetsarbete. Utan STRIDE hade vi förmodligen inte implementerat rate limiting – det är inte uppenbart att det behövs förrän man faktiskt analyserar attackvektorer.
- **Security in CI är billigare än security i produktion.** Att hitta ett säkerhetshål i en automatiserad skanning kostar noll. Att hitta det efter ett intrång kostar mycket mer.
- **Separation of concerns gäller CI/CD också.** Det monolitiska pipeline-upplägget var ett problem – inte bara för prestanda, utan för säkerhetsauditabilitet. Separata workflows gör det enkelt att se vad som kontrollerar vad.
- **Miljöhantering är underskattat.** Vi spenderade ovanligt mycket tid på `DATABASE_URL`-problem, saknade mellanslag, fel format på anslutningssträngar. En robust startup-validering (crash early, crash loud) hade sparat oss tid.

Det var ett ambitiöst projekt med mycket att lära, och vi är nöjda med vad vi lyckades bygga och driftsätta.
