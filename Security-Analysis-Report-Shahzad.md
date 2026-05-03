# Security Analysis Report — DiscSecOps Project

**Author:** Shahzad Babar
**Course:** DevSecOps
**Team:** Camelia Ciuca, Mattias Hammarhorn, Haidar Alany, Shahzad Babar

---

## Introduction

This report documents the security work carried out during the DiscSecOps project — a social web application built with a FastAPI backend, React frontend, and PostgreSQL database. The project extended a previous DevOps course assignment by introducing a structured security layer across the entire development lifecycle.

My primary responsibilities in the project were backend deployment to Render, CI/CD pipeline maintenance, and security workflow configuration.

---

## Security Measures Implemented

### Password Security

Passwords are hashed using **Argon2** via the `pwdlib` library. Argon2 was chosen because it is memory-intensive by design, which means it resists GPU-accelerated brute-force attacks. This is especially important in the event of a database breach — even if an attacker obtains the hashed passwords, cracking them requires significant resources.

This follows the OWASP recommendation for modern password storage.

### Rate Limiting

The `slowapi` library was used to limit requests on authentication endpoints:

- `/auth/register` — 5 requests per minute per IP
- `/auth/login` — 5 requests per minute per IP

This directly mitigates **Denial of Service** and **brute-force** attacks without requiring external infrastructure such as Redis. It is a lightweight but effective first line of defense.

### Session-Based Authentication

Instead of storing JWT tokens in `localStorage` (vulnerable to XSS), the application uses **HTTP-only session cookies**:

- `httpOnly=True` — JavaScript cannot access the cookie
- `secure=True` — Only sent over HTTPS in production
- Session expiry enforced server-side

This approach eliminates a whole category of token-theft attacks that are common in single-page applications.

### Security Headers

A custom `SecurityHeadersMiddleware` was added to the FastAPI application, injecting the following headers into every response:

- `Content-Security-Policy` — restricts which resources the browser can load
- `X-Content-Type-Options: nosniff` — prevents MIME-type sniffing
- `X-Frame-Options: DENY` — prevents clickjacking
- `Strict-Transport-Security` — enforces HTTPS

---

## Threat Modeling — STRIDE

The team used the **STRIDE** framework to systematically identify threats during the design phase. STRIDE stands for Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege.

### Applied to Our System

| Threat | Component at Risk | Mitigation |
|---|---|---|
| **Spoofing** | Login endpoint | Argon2 hashing + rate limiting + secure cookies |
| **Tampering** | API inputs | Pydantic schema validation + SQLAlchemy ORM (parameterized queries) |
| **Repudiation** | Auth events | Logging of login/logout with timestamp and IP |
| **Information Disclosure** | API error responses | Security headers + controlled error messages |
| **Denial of Service** | Auth endpoints | Rate limiting via slowapi |
| **Elevation of Privilege** | Circle/post endpoints | Server-side role and ownership enforcement |

STRIDE was useful because it forced the team to think about each component from an attacker's perspective, not just a developer's perspective. The process revealed gaps that automated tools alone would not catch — particularly around repudiation and privilege escalation in the circle membership system.

---

## CI/CD Security Pipeline

One of the key architectural decisions was splitting the monolithic `ci-cd.yml` pipeline into seven focused workflows:

| Workflow | Purpose |
|---|---|
| `backend-ci.yml` | Linting (ruff), type checking (mypy), unit tests |
| `frontend-ci.yml` | ESLint, Vitest unit tests |
| `security-scans.yml` | Bandit, pip-audit, Trivy, Gitleaks, CodeQL |
| `codeql.yml` | Static analysis for Python and JavaScript |
| `backend-deploy.yml` | Deploys backend to Render on push to main |
| `frontend-deploy.yml` | Deploys frontend to GitHub Pages on push to main |
| `dependabot-auto-merge.yml` | Auto-merges safe dependency updates |

This separation means security scans run independently of feature CI — a failed security scan does not block unrelated frontend work, and expensive operations only run when relevant files change.

### Security Tools in the Pipeline

- **Bandit** — static analysis for common Python security issues
- **pip-audit** — scans Python dependencies against CVE databases
- **Trivy** — container and filesystem vulnerability scanner
- **Gitleaks** — detects accidentally committed secrets
- **CodeQL** — deep semantic analysis for both Python and JavaScript

---

## Infrastructure & Deployment

### Backend — Render

The backend runs on Render's Python runtime (not Docker). A key challenge during deployment was a mismatch between `uv`'s virtual environment and Render's managed environment. The fix was:

- **Build Command:** `pip install uv && uv sync --frozen --no-dev --active`
- **Start Command:** `python -m uvicorn app.main:app --host 0.0.0.0 --port $PORT`

The `--active` flag tells `uv` to install packages into the already-active environment rather than creating its own `.venv`, which was causing module-not-found errors in production.

### Database — PostgreSQL on Render

PostgreSQL runs as a managed Render service with private internal networking. The backend connects using the `asyncpg` driver via SQLAlchemy's async engine:

```
postgresql+asyncpg://user:password@host:5432/dbname
```

Render provides the connection URL in `postgres://` format — this must be manually converted to `postgresql+asyncpg://` for SQLAlchemy to select the correct driver.

### Package Management — uv

The project adopted `uv`, a Rust-based Python package manager, replacing pip. Key benefits:
- Significantly faster dependency installation in CI
- Deterministic builds via `uv.lock`
- Compatible with `pyproject.toml` standard

---

## Identified Gaps & Future Work

Despite the security measures in place, the following areas were identified as needing further attention:

1. **Audit logging** — login events are logged but structured JSON logging to an external system (e.g. Grafana, Loki) is not yet in place
2. **Rate limiting on all endpoints** — currently only auth endpoints are rate-limited; write endpoints like post creation are not
3. **Secrets rotation** — no automated process exists for rotating `SECRET_KEY` or database credentials
4. **Render free tier cold starts** — the service sleeps after 15 minutes of inactivity, causing ~30 second delays on first request

---

## Course Reflection

This course gave me a concrete understanding of what it means to build security into a system rather than bolt it on afterward. Before this course, security felt like a separate concern — something that security teams handled. Working through this project changed that perspective.

The most valuable insight for me was understanding that **deployment is a security boundary**. Getting the backend running on Render surfaced issues that never appeared locally: environment variable mismatches, wrong database URL formats, package manager conflicts. Each of these failures was, at its core, a configuration security problem — misconfigured systems are vulnerable systems.

Working with the CI/CD pipeline also made the value of automation concrete. The security scans running on every push are not just a checkbox — they are the mechanism by which the team stays informed about vulnerabilities introduced through dependencies or code changes. Without them, we would be relying on manual review, which does not scale.

I also found STRIDE genuinely useful in a way I did not expect. Going through each threat category systematically forced conversations the team would not have had otherwise — particularly around repudiation (audit logging) and elevation of privilege (role enforcement). These are not the kinds of issues that automated scanners find.

If I were to change one thing about how the project was approached, it would be to do the threat modeling earlier — at the start of the project rather than mid-way through. By the time we applied STRIDE, some architectural decisions were already made and harder to revisit.

---

## Summary

The DiscSecOps project demonstrated that security in a real application is an integrated practice spanning code, infrastructure, automation, and process. The measures implemented — password hashing, rate limiting, session security, security headers, and automated scanning — address realistic threats against a production web application. The remaining gaps are known and prioritized, which is itself a sign of a mature security posture.
