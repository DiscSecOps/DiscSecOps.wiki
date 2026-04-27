# Slutprojekt – DevSecOps & Säker Infrastruktur (Projekt, rapport, presentation)

## Bakgrund  
I föregående kurs utvecklade ni en social webbapplikation med fokus på DevOps-kultur, processer och automation.

I denna kurs ska ni vidareutveckla samma applikation genom att:

* Säkerställa den enligt moderna säkerhetsprinciper (DevSecOps)
* Containerisera och paketera applikationen
* Implementera en säker CI/CD-pipeline
* Deploya den i en molnmiljö
* Arbeta med övervakning, logging och incidenthantering

Målet är att ta er applikation från fungerande till levererbar i betydelsen **produktionsmässig, säker och driftsatt**.

## Uppgift
Ni ska vidareutveckla er befintliga applikation till en **säker, containeriserad och deployad tjänst** enligt DevSecOps-principer.

Du ska individuellt skriva en rapport som följer och dokumenterar arbetet.

## Delmoment
_Arbetet med delmomenten är tänkt att göras parallellt med när de förekommer i undervisningen (se kursplaneringen), men självklart får ni utforska och arbeta med områdena när det passar er._

### Säkerhetsanalys & hotmodellering
* Genomför en hotmodellering / riskanalys

* Identifiera:

  * Attackytor
  * Risker
  * Potentiella sårbarheter

* Dokumentera:

  * Konkreta hot
  * Riskbedömning (sannolikhet/konsekvens)
  * Föreslagna åtgärder

**Resultat**
> Skapa en säkerhetsrapport, som en del av rapporten du ska lämna in.

### Säkerhetsförbättringar i applikationen
Implementera förbättringar baserat på analysen:

Exempel:

* Input-validering och output encoding
* Skydd mot XSS / SQL injection
* Säker autentisering
* Auktorisering
* Hantering av secrets (inga hårdkodade känsliga uppgifter direkt i repot)

**Resultat**
> Genomför säkerhetsförbättringar i projektet.  

> Komplettera säkerhetsrapporten med vad som åtgärdats och varför.

### Containerisering (Docker)
* Skapa Dockerfile för applikationen

* Använd:

  * multi-stage builds
  * minimal base image
  * non-root user
* Skapa docker-compose (vid behov)

Säkerhetskrav:
* Inga credentials i image
* `.dockerignore` används korrekt
* Environment variables hanteras säkert

**Resultat**
> Skapa en Dockerfile + ev. docker-compose till projektet.  

> Dokumentera kortfattat i din rapport.

### CI/CD med säkerhetskontroller
Implementera pipeline (t.ex. GitHub Actions):

Pipeline ska innehålla:

* Build
* Test
* Security scanning:
  * Dependency scanning (SCA)
  * Container scanning (t.ex. Trivy)
* Deploy

**Resultat**
> Skapa en pipeline-definition (YAML) till projektet.  

> Dokumentera kortfattat en beskrivning av CI/CD-flödet in din rapport.

### Deployment (moln)
Deploya applikationen till valfri plattform/plattformar, t.ex.:

* Vercel, Fly.io, Railway, Azure, Supabase, eller en annan relevant molntjänst som passar projektets teknologier.
Krav:

* Automatiserad deployment från Git

* Hantering av environment variables/secrets

* Säker konfiguration:

  * HTTPS
  * CORS
  * CSP (om relevant)

**Resultat**
> En driftsatt publik applikation till projektet  

> Beskriv kortfattat deployment-lösningen i din rapport.

### Logging & övervakning
Implementera:

* Strukturerad logging av:

  * autentisering
  * fel
  * säkerhetshändelser

Beskriv:

* Vad loggas / inte loggas
* Hur incidenter kan upptäckas

**Resultat**
> Loggning i projektet.  

> Beskriv loggningen enlig ovan i din rapport.

### Incidenthantering
* Beskriv en tänkt incident (t.ex. dataläcka, intrång)

* Definiera:

  * Hur den upptäcks
  * Hur den hanteras
  * Hur man lär av den (post-mortem)

**Resultat**
> Diskutera incidenthanteringen i din rapport.

# Inlämning
## Källkod / Teknisk lösning
* Git-repo med:

  * Applikation
  * Docker-konfiguration
  * CI/CD pipeline

## Rapport (ca 5–10 sidor)
Förslag på struktur:

1. Introduktion
2. Arkitektur (före/efter)
3. Hotmodellering
4. Säkerhetsåtgärder
5. Containerisering
6. CI/CD
7. Deployment
8. Övervakning & incidenthantering
9. Slutlig reflektion över projektet och utbildningen

## Presentation (10–15 min)
* Demo

  * Visa applikationen driftsatt
  * Visa relevanta förändringar i applikationen. (delade på workflow, introducerade CSP-headers, )
* Berätta om arbete med

  * Säkerhet
  * Relevanta förändringar i pipeline
  * Deployment

# Bedömningskriterier
## Godkänt (G)
* Applikationen är containeriserad och deployad
* Grundläggande säkerhetsåtgärder är implementerade
* CI/CD pipeline fungerar
* Rapport täcker alla delar enligt ovan
## Väl godkänt (VG)
* Genomtänkt hotmodellering och riskanalys
* Säkerhet integrerad i hela pipeline (DevSecOps)
* Välmotiverade tekniska val
* Reflekterad och analys av säkerhet och drift
* Tydlig koppling mellan teori och implementation