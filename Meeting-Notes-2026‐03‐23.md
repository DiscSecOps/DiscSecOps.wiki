# ☕ Meeting notes 2026-03‐24 10:00 - 13:00 AM:
Main focus before we further secure.
 
## 🧪 Test configuration
* Create separate `conftest.py` files for each backend test type (integration, e2e, unit test, etc)
* Investigate whether our integration tests are properly covering API testing
 
## ❌ Project inconsistencies
* Make sure seeded test users & circles match the user stories
* Show Circle Role Badge in Dashboard
* Implement Alice, Bob, Charlie from features
* Fix `user-posts.features` -> `.feature`
* FE Test data should match user stories (secure passwords, etc)
 
## 🛡️ Security:
* Test `LoginPage.jsx` for XSS security
 
## 📚 Documentation:
* Move project documentation to Github Wiki
* Meeting notes will now also be placed in Github Wiki for further ease of access.
 
## 🔍 Investigation:
* `LoginPage.jsx`, does it use `AuthService` login method via `AuthContext`?
* Rename FE "Explore" tab to "Search" tab