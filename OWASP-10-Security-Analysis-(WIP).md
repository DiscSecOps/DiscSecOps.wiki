# DevSecOps & Virtualized infrastructure

## Preface

DiscSecOps is a social networking service that allows people interested in DevSecOps to register and create groups where they can share messages with each other. The tech stack consists of a multi-containerized Docker environment with three containers: `app-1` which contains a Python-based backend API and a React-based user interface, `db-1` which contains a Postgres database, and `test_db-1` which contains an ephemeral test database. The purpose of this document is to explore existing and potential security vulnerabilities that may arise during a time when the application is migrating to the cloud.
- Cloud provider has not been decided yet (though Neon, Vercel/Supabase have been suggested).
- Any member is free to add/remove points from the document

***

## Potential Vulnerabilities

### A01:2025 Broken Access Control
Relates to unauthorized users gaining access to sensitive information or heightened privileges to perform business functions that should be outside of their intended permissions. There are many examples where poorly secured applications can lead to broken access controls:
-	An application which only checks access controls at frontend-level can be bypassed by hostile actors manipulating API payloads via tools like Postman.
-	A hostile actor brute-guessing their way via testing different URLs in order to gain access to unsecured authenticated pages.
-	A hostile actor tampering with metadata inside JWT Web Tokens, cookies or changing a hidden data field to elevate privileges [2].  

**Current status:**  
We currently enforce session-based authentication and role-based access controls on various endpoints, making sure that any user making requests towards authenticated endpoints actually exist and have the appropriate privileges.  

**Potential improvements:**
-	OWASP 10 recommends among other things to validate access controls on both client and server-side, while adhering to the principle of least privilege i.e. ‘deny by default’.
-	It is also recommended to impose rate limits on the API to prevent automated attacks.
-	Log failed authentication/authorisation requests and alarm administrator on multiple fails.

***

### A02:2025 Security misconfigurations
Security misconfigurations include wrongly and poorly configured settings that allow for sensitive information such as excessive exception handling information or underlying server structure to leak out. Other threats posed include out-of-date third party libraries or default credentials being left on live servers.

**Current status:**  
We currently enable any HTTP traffic between our frontend, backend and database in our CORS-middleware configuration, as well as open access to API documentation tools (Swagger & Redoc).

**Potential Solutions:**  
-	OWASP recommends centralising configuration
-	Disable directory listing on the live server to prevent too much information from leaking.
-	Disable `/docs` and `/redocs` command on the live server to prevent sensitive endpoint information from leaking.

***

### A03:2025 Software Supply Chain failures
Software supply chain failures refer to breakdowns and compromises in the process of building, distributing and updating software. If a software distributor’s build or distribution pipeline isn’t properly secured, or if the software itself has security holes, malicious users can exploit said weaknesses in any organisation that use this software.  

**Current status:**
We currently require our entire test suite to pass before completing our Github Actions workflow, ensuring that past functionality does not break on package upgrades. We also include `npm audit` and `uv run bandit` commands which ensures code and package vulnerability scanning as part of our CI/CD pipeline.  

**Potential improvements:**
-	OWASP recommends implementing careful tracking of any third party libraries or packages used in the codebase.
-	It is recommended to implement a process for patching known vulnerabilities and verifying that they do not break compatibility, alternatively – stop the pipeline if the security analyses find warnings of critical levels.

***

### A04:2025 Environment secrets
Environment secrets are variables that point to sensitive information we use in development environments and would like to keep hidden from users. This could be usernames and passwords for databases or security tokens in production and development environments.  

**Current status:**
We currently use locally defined `.env`-files in our project both for development inside frontend and backend, and for connecting to our database.  

**Potential improvements:**  
By defining environment variables in local `.env`-files (one for staging, one for dev, one for test) that aren’t sent to our code repository, we can assure on a level local that sensitive information doesn’t get leaked during any of the stages.

***

### A05:2025 Cross-Site Scripting (XSS)
A vulnerability that allows hackers to inject scripts (usually JavaScript) into data that is saved to a database (such as a username) and then executed when a user opens the application in their browser.  

**Current status:**  
We currently do not use any additional security in form of sanitation or CSP headers, instead relying on React’s built-in protection.

**Potential improvements:**
-	OWASP 10 recommends using “Content Security Policies”, instructions that instruct the browser how to handle certain vulnerabilities, for example, to restrict how and where scripts can be executed. By setting a CSP to only allow scripts that come from the application itself, we add an additional layer of security against XSS attacks.
-	Although React comes with built-in HTML sanitation, there are still possible vectors for script injection, such as when using the aforementioned `setInnerHTML` and `dangerouslySetInnerHTML` attributes, or when using the `eval()`command with user-fed input [3].
(Camelia is currently implementing this)

***

### A06:2025 Insecure Design
An Insecure Design refers to a broad category of system weaknesses often associated with “missing or ineffective control design” [4]. Such controls often include implementing proper security controls for data flow, access control and X. OWASP is clear to point out the difference between an insecure design vs. an insecure implementation, whereby the latter can be fixed while the former cannot.

**Current status:**  
We currently integrate session-based authentication and RBAC as a way of ensuring appropriate access controls. Our user stories also have detailed use and misuse-cases o.

**Potential improvements:**
-	OWASP 10 recommends establishing business security requirements early-on, changing from a “shift left” mindset to a more proactive, pre-development planning process.
-	Use threat modelling for critical parts of the application, such as authentication, access control, business logic and key flows.
-	They also recommend holding security sessions as part of the development cycle with the goal of fostering a security-aware culture among developers.

***

### A07:2025 Authentication Failures
This point refers to failures in preventing attackers from tricking a system into recognising it as valid user. This can be caused by automated brute force attacks using exposed credentials or guessing other credentials based on them (credential stuffing). Weakly encrypted or hashed password data stores 

**Current status:**
We currently enforce strong password validation (8-50 chars, at least one upper- and lower-case letter, as well as a number and a special character) to minimise the risk of passwords being brute forced. On top of that, we also use Argon2 for password hashing before storing to the database, ensuring user accounts won’t be easily compromised if passwords leak. Our session-based authentication cookies are sent via HTTP-only and thus unexposed to JavaScript manipulation.

**Potential Improvements:**
-	OWASP recommends implementing multi-factor authentication where it’s possible, to prevent credential stuffing, brute force and stolen credentials attacks.
-	They also recommend the use of password managers, and checking new passwords against lists of weak and previously breached credentials.
-	Removing default credentials for admin users.
-	Limiting the amount of failed login attempts while logging them and alerting administrators for suspicious activity (credential stuffing, etc.).
-	Clearing session identifiers after a user has logged out, have been idle for too long or timed-out.

***

### A08:2025 Software or Data Integrity Failures
**Current status:**

**Potential Improvements:**

***

### A09:2025 Security Logging and Alerting Failures
**Current status:**

**Potential Improvements:**

***

### A10:2025 Mishandling of Exceptional Conditions
**Current status:**

**Potential Improvements:**

***

## Source reference:
1.	https://www.invicti.com/blog/web-security/is-react-vulnerable-to-xss
2.	https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control
3.	https://web-security-react.readthedocs.io/en/latest/pages/xss_in_react.html