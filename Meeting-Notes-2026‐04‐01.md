# ☕ Meeting notes 01/04/2026 4:15 - 4:30PM

* 🛢️ Benjamin thought it's a good idea to remove the test database and only keep the development db
  * Remove all references and environment variables related to the test-db
  * Adjust E2E and integrationtests accordingly

* 🔧 Mattias will first fix E2E/integration tests on feature/frontend-security
  * Branched into `feature/frontend-security-e2e` for cleaner history(?)
Cloud

* ☁️ Haidar can check on which cloud environment would fit nicely for our project
  * Gratis is good
  * Don't list too many pros & cons since we're short on time
  * 3/4 of us have AWS education, so that's a possibility too

* 🔒 Shahzad look can into the following points from the blog (Securing the CI/CD pipeline):
  * Implement a pipeline (e.g. GitHub Actions):
  * Pipeline should include:
    * Build
    * Test
  * Security scanning: Dependency scanning (SCA)
  * Container scanning (t.ex. Trivy) - Thomas will look into an alternative since Trivy was recently compromised
  * Deploy

* 📚 Please upload any findings on documentation on Wiki
* 🐋 We may need to look into how we can disassemble the DevContainer architecture