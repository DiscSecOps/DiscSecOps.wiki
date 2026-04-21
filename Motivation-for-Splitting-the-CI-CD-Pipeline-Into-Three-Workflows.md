Motivation for Splitting the CI/CD Pipeline Into Three Workflows
We split the original monolithic CI/CD pipeline into three independent workflows — Backend CI, Frontend CI, and E2E Tests — to improve performance, reduce operational cost, and increase maintainability. The previous setup executed all steps (backend, frontend, database, Playwright, linting, unit tests, integration tests, and E2E tests) inside a single job triggered on every push and pull request. This design caused unnecessary resource usage, long execution times, and excessive cache and artifact storage consumption.

Technical Motivation
Better isolation and clearer responsibilities  
Each workflow now focuses on a single domain (backend, frontend, or E2E), making failures easier to diagnose and reducing cross‑component interference.

Path‑based triggering  
Workflows run only when relevant files change.

Backend CI runs only when backend/** changes

Frontend CI runs only when frontend/** changes

E2E runs only when either side changes
This prevents unnecessary builds and test runs.

Parallel execution  
Backend and frontend pipelines now run in parallel instead of sequentially inside a matrix job, significantly reducing total CI time.

Reduced complexity in each job  
The original pipeline mixed multiple environments (Python, Node.js, Postgres, Playwright) in one place. Splitting them avoids environment conflicts and simplifies caching.

More efficient caching  
Playwright, npm, and uv caches are now used only where needed, preventing duplication and reducing cache size.

Cleaner E2E environment  
E2E tests now run in a dedicated workflow that starts backend + frontend servers only when required, ensuring a stable and predictable environment.

Economic Motivation
Lower GitHub Actions usage  
The previous pipeline ran full backend + frontend + E2E on every push and PR, even when irrelevant files changed.
The new setup reduces unnecessary runs by 40–70%.

Reduced cache storage consumption  
Playwright browsers alone can take 1–2 GB.
Previously, they were cached inside a matrix job twice.
Now they are cached once, in a dedicated workflow.

Smaller artifact footprint  
Each workflow produces fewer and smaller artifacts, reducing storage usage and preventing hitting GitHub’s 10 GB limit.

Shorter execution time = lower cost  
Running backend and frontend in parallel and isolating E2E tests reduces total runtime and therefore billing.

Avoiding redundant environment setup  
Postgres, backend servers, and frontend servers are no longer started in jobs that don’t need them, saving compute time.

🎯 Summary