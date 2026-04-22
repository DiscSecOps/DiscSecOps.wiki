```yaml
# ============================================================================
# GITHUB ACTIONS – KOMPLETT GUIDE FÖR DISCSECOPS
# ============================================================================
#
# Denna fil förklarar och demonstrerar alla GitHub Actions-koncept
# som används i vårt projekt (DiscSecOps / FastAPI + React).
#
# STRUKTUR:
#   1.  name:        → Vad heter workflowen?
#   2.  on:          → NÄR ska den köra? (triggers)
#   3.  permissions: → VAD får den göra?
#   4.  env:         → Globala miljövariabler
#   5.  concurrency: → Förhindra parallella dubbelkörningar
#   6.  jobs:        → VILKA steg ska köras?
#
# VÅRA BEFINTLIGA WORKFLOWS (för referens):
#   - backend-ci.yml         → Python/FastAPI tester
#   - frontend-ci.yml        → React/Vite tester
#   - e2e-tests.yml          → Playwright E2E (körs vid push → main)
#   - security-scans.yml     → Bandit, Trivy, Gitleaks (weekly + PR)
#   - codeql.yml             → Statisk kodanalys (daglig + PR)
#   - dependabot-auto-merge  → Automatisk merge av säkra uppdateringar
# ============================================================================

# ============================================================================
# STEG 1: NAMN
# Visas i GitHub UI under "Actions"-fliken
# ============================================================================
name: GitHub Actions Guide (Exempel)

# ============================================================================
# STEG 2: TRIGGERS (on:)
# Bestämmer NÄR workflowen ska köra automatiskt
# ============================================================================
on:

  # --- TRIGGER 1: Vid push till specifik branch ---
  push:
    branches: [main, develop]   # Kör när kod pushas till main eller develop
    paths:
      - "backend/**"            # KUN om filer i backend/ ändrades (sparar tid/pengar!)
      - "frontend/**"

  # --- TRIGGER 2: Vid Pull Request ---
  pull_request:
    branches: [main]            # Kör när PR skapas mot main
    types: [opened, synchronize, reopened]  # Vilka PR-händelser triggar?

  # --- TRIGGER 3: Schemalagd körning (cron) ---
  schedule:
    # Format: minut timme dag-i-månaden månad dag-i-veckan
    - cron: "0 2 * * 1"         # Varje måndag kl 02:00 UTC
    # Exempel:
    # "0 8 * * *"   = Varje dag kl 08:00
    # "0 2 * * 0"   = Varje söndag kl 02:00
    # "30 1 * * 0"  = Varje söndag kl 01:30 (vår gamla ci-cd.yml)

  # --- TRIGGER 4: Manuell körning från GitHub UI ---
  workflow_dispatch:
    inputs:
      environment:
        description: "Vilken miljö? (dev/staging/prod)"
        required: false
        default: "dev"
        type: choice
        options: [dev, staging, prod]

# ============================================================================
# STEG 3: PERMISSIONS
# Minsta möjliga behörigheter (säkerhetsprincip: least privilege)
# ============================================================================
permissions:
  contents: read          # Läsa kod från repot
  security-events: write  # Krävs för CodeQL att ladda upp resultat
  pull-requests: write    # Krävs för att kommentera på PRs
  # actions: read         # Läsa workflow-filer
  # packages: write       # Pusha Docker-images

# ============================================================================
# STEG 4: GLOBALA MILJÖVARIABLER
# Tillgängliga i ALLA jobs och steps
# ============================================================================
env:
  PYTHON_VERSION: "3.12"
  NODE_VERSION: "20"
  POSTGRES_USER: postgres
  POSTGRES_PASSWORD: postgres
  POSTGRES_DB: app_db

# ============================================================================
# STEG 5: CONCURRENCY
# Förhindrar att samma workflow körs parallellt (sparar GitHub Actions-minuter)
# ============================================================================
concurrency:
  group: ci-${{ github.ref }}       # Unikt per branch
  cancel-in-progress: true          # Avbryt äldre körning om ny startar

# ============================================================================
# STEG 6: JOBS
# Varje job körs i EN SEPARAT container (isolerat från andra jobs)
# Jobs körs PARALLELLT som standard, om inte "needs:" anges
# ============================================================================
jobs:

  # ==========================================================================
  # JOB 1: BACKEND CI
  # Kör Python-tester med PostgreSQL-databas
  # ==========================================================================
  backend-ci:
    name: "🐍 Backend CI"
    runs-on: ubuntu-latest          # Gratis Linux-runner från GitHub

    # --- DATABAS-SERVICE ---
    # Startar en PostgreSQL-container som körs bredvid jobbet
    services:
      db:
        image: postgres:15
        env:
          POSTGRES_USER: ${{ env.POSTGRES_USER }}
          POSTGRES_PASSWORD: ${{ env.POSTGRES_PASSWORD }}
          POSTGRES_DB: ${{ env.POSTGRES_DB }}
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:

      # STEG A: Hämta källkoden
      - name: "📥 Checkout kod"
        uses: actions/checkout@v6
        # "uses:" = använd en färdig action från GitHub Marketplace
        # @v6 = specifik version (säkert, undviker oväntade ändringar)

      # STEG B: Installera Python med caching
      - name: "🐍 Installera uv (Python package manager)"
        uses: astral-sh/setup-uv@v7
        with:
          # "with:" = parametrar till actionen
          python-version: ${{ env.PYTHON_VERSION }}
          enable-cache: true
          cache-dependency-glob: "backend/uv.lock"
          # Caching = installerar INTE om uv.lock inte ändrats → snabbare CI

      # STEG C: Skapa .env-fil och installera dependencies
      - name: "⚙️ Sätt upp backend-miljö"
        run: |
          # "run:" = kör shell-kommandon direkt
          # Skapar .env med hårdkodade CI-värden (inga secrets behövs för tester)
          echo "DATABASE_URL=postgresql+asyncpg://postgres:postgres@127.0.0.1:5432/app_db" > backend/.env
          echo "TEST_DATABASE_URL=postgresql+asyncpg://postgres:postgres@127.0.0.1:5432/app_db" >> backend/.env
          echo "SECRET_KEY=ci-test-secret-key-not-used-in-production" >> backend/.env
          make install-backend

      # STEG D: Lägg in testdata
      - name: "🌱 Seed databas"
        run: make seed-database

      # STEG E: Linting (kodstiil + syntax)
      - name: "🔍 Lint (ruff)"
        run: make lint-backend

      # STEG F: Kör tester med coverage-rapport
      - name: "✅ Kör backend-tester"
        run: make test-backend

      # STEG G: Spara testresultat som artefakt (nedladdningsbar 3 dagar)
      - name: "📊 Ladda upp coverage-rapport"
        if: always()              # Kör ALLTID, även om tester misslyckas
        uses: actions/upload-artifact@v7
        with:
          name: backend-coverage
          path: backend/htmlcov/
          retention-days: 3

  # ==========================================================================
  # JOB 2: FRONTEND CI
  # Kör React-tester med Vitest
  # ==========================================================================
  frontend-ci:
    name: "⚛️ Frontend CI"
    runs-on: ubuntu-latest

    steps:
      - name: "📥 Checkout kod"
        uses: actions/checkout@v6

      - name: "⚛️ Installera Node.js"
        uses: actions/setup-node@v6
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: "npm"
          cache-dependency-path: "frontend/package-lock.json"

      - name: "📦 Installera npm-paket"
        run: make install-frontend

      - name: "🔍 Lint (ESLint)"
        run: make lint-frontend

      - name: "✅ Kör unit-tester (Vitest)"
        run: make test-frontend-unit

  # ==========================================================================
  # JOB 3: SÄKERHETSKONTROLL (Security Gate)
  # Körs EFTER backend och frontend (needs:)
  # Blockerar merge om kritiska sårbarheter hittas
  # ==========================================================================
  security-gate:
    name: "🔒 Security Gate"
    runs-on: ubuntu-latest
    needs: [backend-ci, frontend-ci]    # Väntar på att båda ovan är klara
    # "needs:" skapar ett BEROENDE → jobs körs sekventiellt

    steps:
      - name: "📥 Checkout kod"
        uses: actions/checkout@v6

      - name: "🐍 Installera säkerhetsverktyg"
        run: pip install bandit pip-audit uv

      # Bandit = Python statisk säkerhetsanalys
      - name: "🔍 Bandit (Python security)"
        continue-on-error: true     # Kraschar INTE pipelinen, samlar bara info
        run: |
          bandit -r backend/ -x tools -f json -o bandit-report.json || true

      # pip-audit = kollar kända CVEs i Python-paket
      - name: "🔍 pip-audit (Python CVEs)"
        continue-on-error: true
        run: |
          cd backend
          uv export --format requirements-txt --no-hashes > /tmp/requirements.txt
          pip-audit -r /tmp/requirements.txt -f json -o ../pip-audit-report.json || true

      # npm audit = kollar kända CVEs i npm-paket
      - name: "🔍 npm audit (JS CVEs)"
        continue-on-error: true
        run: |
          cd frontend
          npm audit --json > npm-audit-report.json || true

      # Security Gate = läser rapporterna och blockerar vid kritiska fynd
      - name: "🚦 Utvärdera säkerhetsrapporter"
        run: |
          echo "🔍 Analyserar säkerhetsrapporter..."
          BLOCK=0

          # Kontroll 1: Kritiska CVEs i Python-paket
          if grep -q "\"severity\": \"critical\"" pip-audit-report.json 2>/dev/null; then
            echo "❌ KRITISKA sårbarheter hittade i Python-paket!"
            BLOCK=1
          fi

          # Kontroll 2: Kritiska CVEs i npm-paket (high severity)
          if grep -q "\"severity\":\"critical\"" npm-audit-report.json 2>/dev/null; then
            echo "❌ KRITISKA sårbarheter hittade i npm-paket!"
            BLOCK=1
          fi

          # Beslut
          if [ "$BLOCK" -eq 1 ]; then
            echo "🚫 Security Gate MISSLYCKADES – merge blockerad!"
            exit 1
          else
            echo "✅ Security Gate GODKÄND – säkert att merga!"
          fi

      # Ladda upp alla rapporter som artefakter
      - name: "📊 Ladda upp säkerhetsrapporter"
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: security-reports-${{ github.run_id }}
          path: |
            bandit-report.json
            pip-audit-report.json
            npm-audit-report.json
          retention-days: 3

  # ==========================================================================
  # JOB 4: NOTIFIKATION
  # Skickar statusmeddelande när hela pipelinen är klar
  # ==========================================================================
  notify:
    name: "📢 Pipeline Status"
    runs-on: ubuntu-latest
    needs: [backend-ci, frontend-ci, security-gate]
    if: always()    # Kör ALLTID, oavsett om andra jobs misslyckades

    steps:
      - name: "✅ Pipeline klar"
        run: |
          # Kontrollera om något job misslyckades
          if [[ "${{ needs.backend-ci.result }}" == "failure" || \
                "${{ needs.frontend-ci.result }}" == "failure" || \
                "${{ needs.security-gate.result }}" == "failure" ]]; then
            echo "❌ Pipeline MISSLYCKADES!"
            echo "Backend CI: ${{ needs.backend-ci.result }}"
            echo "Frontend CI: ${{ needs.frontend-ci.result }}"
            echo "Security Gate: ${{ needs.security-gate.result }}"
            exit 1
          else
            echo "✅ Hela pipelinen GODKÄND!"
            echo "Branch: ${{ github.ref_name }}"
            echo "Commit: ${{ github.sha }}"
            echo "Kördes av: ${{ github.actor }}"
          fi

# ============================================================================
# SAMMANFATTNING AV NYCKELKONCEPT
# ============================================================================
#
#  KONCEPT          BESKRIVNING                    EXEMPEL I DENNA FIL
#  ─────────────────────────────────────────────────────────────────────
#  on:              Triggers (när?)                push, PR, schedule, dispatch
#  jobs:            Grupper av steps               backend-ci, frontend-ci
#  steps:           Enskilda uppgifter             checkout, install, test
#  uses:            Färdig action (Marketplace)    actions/checkout@v6
#  run:             Shell-kommando                 make test-backend
#  with:            Parametrar till action         python-version: "3.12"
#  env:             Miljövariabler                 PYTHON_VERSION: "3.12"
#  secrets:         Känsliga värden                ${{ secrets.DB_PASSWORD }}
#  needs:           Jobberoende (ordning)          needs: [backend-ci]
#  if:              Villkorlig körning             if: always()
#  continue-on-error: Fortsätt trots fel           continue-on-error: true
#  services:        Sidotjänster (t.ex. DB)        postgres:15
#  concurrency:     Förhindra dubbelkörning        group: ci-${{ github.ref }}
#  artifacts:       Spara filer från körning       upload-artifact@v7
#
# ============================================================================
```
