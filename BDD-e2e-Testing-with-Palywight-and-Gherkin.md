## The Stack: 

We use: 

- Playwright for browser automation,
- driven by Pytest-BDD. 

This allows us to: 

- write highly readable Gherkin .feature files that translate directly into automated UI actions.

## The Environment: 

These tests execute against a fully live local stack. 

The CI pipeline spins up: 
- the React frontend, 
- the FastAPI backend, 
- and a dedicated PostgreSQL test database 

….so that Playwright interacts with the real application just like a user would.

## State Control: 

To prevent flaky tests, we take absolute control of the database. 
Before every single scenario, an automated Pytest fixture nukes the database using a TRUNCATE TABLE ... CASCADE command. 
We then use synchronous Python factories to seed the exact data needed for that specific test (like users, circles, and posts) before Playwright even opens the page.

## Why TEST_DATABASE_URL / Separate Test DB? 

### Aggressive Data Wiping: 

Our Playwright End-to-End tests require a completely blank slate for every single scenario to prevent flaky tests. We use an automated fixture that runs TRUNCATE TABLE ... CASCADE before every E2E test. If we ran this against our main development database, it would instantly delete all the manual data we use for building the UI.

### Absolute Isolation: 

Automated tests are highly sensitive. If a developer is clicking around the local app and creating users at the exact same time a test is running, it will cause the test assertions to fail. A dedicated database guarantees total isolation.

### Pipeline Parity: 

It perfectly mirrors our CI/CD pipeline, which spins up its own ephemeral, isolated PostgreSQL container for test runs.

