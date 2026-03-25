# ☕ Meeting notes 2026-03‐24 10:00 - 10:45 AM
 
## Camelia
Working with security in frontend (writing tests), ran into problem with E2E tests - had to change feature-files and create separate `conftest.py`-files for each test type. Will Try to fix E2E tests and continue work with integration tests. Wants to remove the markdown files in the projects in order to reduce the spread of information storaging.
 
## Mattias
Decided to scrap `feature/searchpage-additions` branch due to redundancy (Camelia has offered to work on it when she has time). Working on making sure Wiki pages are accurate (will consult repo docs) and will expand the security analysis draft with general knowledge + look into threat modelling (will consult with GPT since we're short on time). Also summarise dependencies inside `pyproject.toml` to gain a better understanding of all backend dependencies.
 
## 💭 Reflections:
* Placing E2E testing in the Backend creates complex coupling between the Frontend, we could've avoided backend problems creeping up in frontend-related areas if we had defined tests in the root folder.
* We should keep morning notes more clean and straight-to-point so people don't just ignore them.

## ❔ Questions:
* Why is there a `run_integration_tests.py` file in `backend` folder instead of `test` subfolder, is it used somewhere?

## Final notes:
* 🗝️ Don't be afraid to ask questions or ask for assistance - open comms are the key!