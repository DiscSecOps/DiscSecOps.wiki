Summary: Why We Use the Cost‑Efficient Security Workflow
We adopted the cost‑optimized security workflow to maintain strong security coverage while significantly reducing GitHub Actions usage, storage consumption, and overall operational cost. The previous setup ran multiple heavy scanners on every push and pull request, produced large artifacts, and triggered daily scans across all branches. This resulted in high compute usage and quickly filled the 10 GB GitHub cache and artifact storage limit.

The optimized workflow keeps the essential security guarantees but removes unnecessary overhead. It now runs only when it matters — on pull requests targeting main and during a single scheduled nightly scan. We also reduced artifact retention to three days and removed the most resource‑intensive tools, such as OWASP Dependency Check, which provided limited additional value compared to lighter scanners.

Despite being more efficient, the workflow still performs all critical checks:

Trivy for high‑severity vulnerabilities in both backend and frontend

Bandit for Python static analysis

pip‑audit for backend dependency CVEs

npm audit for frontend dependency issues

Gitleaks for secret detection

This approach preserves strong security coverage while minimizing cost, execution time, and storage usage. It strikes the right balance between safety and efficiency, ensuring that security scanning remains reliable, fast, and sustainable for the project.