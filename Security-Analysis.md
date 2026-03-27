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

**Current status**  
We currently enforce session-based authentication and role-based access controls on various endpoints, making sure that any user making requests towards authenticated endpoints actually exist and have the appropriate privileges.  

**Potential improvements**
-	OWASP 10 recommends among other things to validate access controls on both client and server-side, while adhering to the principle of least privilege i.e. ‘deny by default’.
-	It is also recommended to impose rate limits on the API to prevent automated attacks.
-	Log failed authentication/authorisation requests and alarm administrator on multiple fails.


### A02:2025 Security misconfigurations
Security misconfigurations include poorly configured security settings for sensitive information such as development variables and Text

**Current status**  
We currently allow HTTP traffic from CORS origin.

**Potential Solutions:**  
-	OWASP recommends centralising configuration
-	Disable directory listing on the live server to prevent too much information from leaking.
-	Disable /docs and /redocs command on the live server to prevent sensitive endpoint information from leaking.


### A04:2025 Environment secrets
Environment secrets are variables that point to sensitive information we use in development environments and would like to keep hidden from users. This could be usernames and passwords for databases or security tokens in production and development environments.  

**Potential improvements**  
By defining environment variables in local `.env`-files (one for staging, one for dev, one for test) that aren’t sent to our code repository, we can assure on a level local that sensitive information doesn’t get leaked during any of the stages.


### A05:2025 Cross-Site Scripting (XSS)
A vulnerability that allows hackers to inject scripts (usually JavaScript) into data that is saved to a database (such as a username) and then executed when a user opens the application in their browser.  

**Potential Solutions**  
React has built-in protection against XSS in the form of sanitization that “removes HTML characters from data before it is rendered… [and] displays it as text only” [1]. It is also important to never use JavaScript commands that manipulate the DOM directly in the browser, such as `setInnerHTML` and `dangerouslySetInnerHTML`.

**Current status**  
We currently do not use any additional security in form of sanitation or CSP headers, instead relying on React’s built-in protection.
Potential improvements
-	OWASP 10 recommends using “Content Security Policies”, instructions that instruct the browser how to handle certain vulnerabilities, for example, to restrict how and where scripts can be executed. By setting a CSP to only allow scripts that come from the application itself, we add an additional layer of security against XSS attacks.
-	Although React comes with built-in HTML sanitation, there are still possible vectors for script injection, such as when using the aforementioned `setInnerHTML` and `dangerouslySetInnerHTML` attributes, or when using the `eval()`command with user-fed input [3].
(Camelia is currently implementing this)


***

## Source reference:
1.	https://www.invicti.com/blog/web-security/is-react-vulnerable-to-xss
2.	https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control
3.	https://web-security-react.readthedocs.io/en/latest/pages/xss_in_react.html