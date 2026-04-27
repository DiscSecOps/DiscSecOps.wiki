Deployment frontend
Summary / Motivation
We chose this deployment approach because it provides the best balance between cost, simplicity, and reliability for our current project setup. The frontend can be hosted for free on GitHub Pages, while the backend and database can run on Railway’s free tier, which is sufficient for our expected traffic and development needs. This combination allows us to maintain a full CI/CD pipeline using GitHub Actions without introducing additional infrastructure costs. It also keeps the workflow straightforward, fully integrated with GitHub, and easy to automate. Overall, this solution gives us a functional, secure, and cost‑efficient deployment environment without compromising flexibility or future scalability.

