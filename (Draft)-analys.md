# DevSecOps & Virtualiserad infrastruktur

## Preface

DiscSecOps is a social networking service that allows people interested in DevSecOps to register and create groups where they can share messages with each other. The tech stack consists of a multi-containerized Docker environment with three containers: `app-1` which contains a Python-based backend API and a React-based user interface, `db-1` which contains a Postgres database, and `test_db-1` which contains an ephemeral test database. The purpose of this document is to explore existing and potential security vulnerabilities that may arise during a time when the application is migrating to the cloud.
- Cloud provider has not been decided yet (though Neon, Vercel/Supabase have been suggested).
- Other members feel free to add/remove points from the document

***

## Potential Vulnerabilities

**A5:2025 Cross-Site Scripting (XSS)**, a vulnerability that allows hackers to inject scripts (usually JavaScript) into data that is saved to a database (such as a username) and then executed when a user opens the application in their browser.

**Potential Solutions:** React has built-in protection against XSS in the form of sanitization that “removes HTML characters from data before it is rendered… [and] displays it as text only” [1]. It is also important to never use JavaScript commands that manipulate the DOM directly in the browser, such as `setInnerHTML` and `dangerouslySetInnerHTML`.

**Potential improvements:** OWASP 10 recommends using “Content Security Policies”, instructions that instruct the browser how to handle certain vulnerabilities, for example, to restrict how and where scripts can be executed. By setting a CSP to only allow scripts that come from the application itself, we can add a layer of security.



**A4:2025 Environment secrets**: Includes variables that point to values ​​we use in development environments and would like to keep hidden from users. This could be usernames and passwords for databases or security tokens in production and development environments.

**Potential solutions:** By defining secrets in GitHub.

***

## Source reference:
1.	 https://www.invicti.com/blog/web-security/is-react-vulnerable-to-xss