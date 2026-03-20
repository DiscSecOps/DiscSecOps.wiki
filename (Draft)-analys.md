# DevSecOps & Virtualiserad infrastruktur

### Förord

DiscSecOps är en social nätverkstjänst tillåter folk med intresse för DevSecOps att registrera sig och skapa grupper där de kan dela meddelanden mellan varandra. Tech-stacken består av en multi-containeriserad Docker-miljö med tre containrar: `app-1` som innehåller ett Python-baserat backend-API och ett React-baserat användargränssnitt, `db-1` som innehåller en Postgres-databas, samt `test_db-1` som innehåller en efemär testdatabas. Syftet med detta dokument är att utforska existerande och möjliga säkerhetsluckor som kan uppstå under en tid då applikationen gör sin flytt till molnet.
- Molnleverantör har ej bestämts än.
- Övriga medlemmar känn er fria att lägga till/ta bort punkter från dokumentet

***

### Tänkbara sårbarhetsytor

**A5:2025 Cross-Site Scripting (XSS)**, en sårbarhet som tillåter hackare att injicera skript (oftast JavaScript) i data som sparas till en databas (t.ex. ett användarnamn) och sedan exekveras när en användare öppnar programmet i sin webbläsare.

**Potentiella lösningar:** React har inbyggt skydd mot XSS i form av sanering som ”tar bort HTML-karaktärer från data innan det renderas… [och] visar endast upp det som text” [1]. Det är även viktigt att aldrig använda JavaScript-kommandon som manipulerar DOM:en direkt i webbläsaren som `setInnerHTML` och `dangerouslySetInnerHTML`.

**Potentiella förbättringar:** OWASP 10 rekommenderar att använda ”Content Security Policies”, instruktioner som instruerar webbläsaren hur vissa sårbarheter ska hanteras, för att t.ex. begränsa hur och var ifrån skript får exekveras. Genom att sätta en CSP till att bara tillåta skript som kommer från programmet själv kan vi lägga till ett säkerhetslager.


**A4:2025 Environment secrets**: Omfattar variabler som pekar mot värden vi använder i utvecklingsmiljöer och gärna vill hålla gömda från användare. Detta kan handla om användarnamn och lösenord till databaser eller säkerhetstokens i produktions- och utvecklingsmiljöer.

**Potentiella lösningar:** Genom att definiera hemligheter i som GitHub.

***

### Källhänvisning:
1.	 https://www.invicti.com/blog/web-security/is-react-vulnerable-to-xss