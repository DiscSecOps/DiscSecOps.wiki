# DevSecOps - Statusinventering:
## Skicka en checklista med en hygienanalys på projektgenomförandet:

### 1. App & arkitektur

[X] Arkitektur stöttar fortsatt utveckling med features.  
[X] API med tydliga endpoints  
[X] Input valideras både i frontend och backend  
[X] DTO:er eller motsvarande kontrakt används  

### 2. Git & arbetssätt

[X] Git används genomgående  
[X] Feature branches (inte allt i main)  
[X] Begripliga commits  
[X] Arbetat feature-by-feature  
[X] Det går att spåra hur applikationen växt fram i git  

### 3. CI – bygg & test

[X] Pipeline körs automatiskt vid push / PR  
[X] Build + test körs i pipeline  
[X] Builden failar vid fel  
[X] Kod-/dependency-kontroll finns  

### 4. Konfiguration & secrets  

[X] Inga hemligheter i repo  
[ ] Miljövariabler används  
[X] Skillnad på Development och Production (Hantering av t ex deterministisk testdata, debuggers, variabler, etc)  
[ ] Pipeline & applikation/er går att köra utan att “hårdkoda något”  

### 5. Auth & behörighet

[X] Autentisering finns (t.ex. JWT eller Session)  
[X] Tokens valideras korrekt (JWT)  
[ ] Claims används (JWT)  
[ ] Auktorisering sker via policies / roller  
[X] Skyddade endpoints med auth/aukt  

### 6. API-säkerhet

[ ] Endpoints är inte öppna i onödan  
[ ] Utdata filtreras där det behövs för att förhindra läckage av känslig data  
[X] Input saneras / valideras  
[X] CORS är rimligt konfigurerat (om används, proxy eller same origin är att föredra)  
[ ] Vi har undersökt attack-vektorer mot vår applikation på ett uttömmande sätt  
[ ] Vi har planerat för vanliga attacker (injection, flood, manipulation) och vi har playbooks  

### 7. Deployment & moln

[X] Appen är deployad i Azure _(Render)_  
[X] Deployment sker via pipeline  
[ ] Miljöer är tydliga (dev/prod)  
[X] Vi förstår vad som händer vid en deploy  

### 8. API Management (konceptuellt eller praktiskt)

[ ] DDOS / Flooding / intrångs-skydd framför vårt API (APIM, API-proxy, Blackholing, Firewall, ..)  
[ ] Vi har rate limiting, quotas  
[ ] Backend exponeras inte “helt öppet”  
[ ] Vi har explicita policies implementerade i kod / pipeline / APIM  

### 9. Loggning & monitoring

[ ] Loggar / rapporter / larm finns för det vi vill bevaka  
[ ] Grundläggande monitoring/health finns  
[ ] Vi vet hur vi märker att något gått fel  

### 10. Integritet, Privacy & GDPR

[X] Vi vet vilken persondata vi hanterar  
[ ] Samlar inte in mer data än nödvändigt  
[ ] Kan hantera integritets-och personrisker på ett rimligt sätt i förhållande till tjänstens karaktär  
[ ] Loggar inte känslig data som vi inte måste ha  
[ ] Kan motivera vår databehandling och informera användarna  

### 11. Hardening

[ ] Dependencies är uppdaterade  
[X] Dependencies kan endast uppdateras explicit före pipeline  
[X] HTTPS används _(out-of-box Render)_  
[X] HSTS / säkerhetsheaders finns  
[ ] Authorization är korrekt satt  
[ ] Onödiga endpoints/features är borttagna  

### 12. Redo för demo

[X] Allt går att köra utan handpåläggning  
[ ] Vi kan visa:

- arkitektur
- pipeline
- deployment
- säkerhet

[ ] Alla i teamet kan förklara vad alla delar i processen gör  