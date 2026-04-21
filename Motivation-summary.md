<html><body>
<!--StartFragment--><p data-start="0" data-end="147">Here’s a clear <strong data-start="15" data-end="81">DevSecOps motivation summary (before vs after, with pros/cons)</strong> you can use in documentation, PRs, or internal engineering notes.</p>
<hr data-start="149" data-end="152">
<h1 data-section-id="o392u3" data-start="154" data-end="218">🧭 Motivation for CI/CD &amp; E2E Pipeline Refactoring (DevSecOps)</h1>
<h2 data-section-id="lkajbr" data-start="220" data-end="250">🔴 BEFORE (Previous Design)</h2>
<p data-start="252" data-end="471">Our previous CI/CD setup had a <strong data-start="283" data-end="327">monolithic and over-coupled E2E workflow</strong> where backend, frontend, database, and test orchestration were tightly integrated into a single execution path triggered on most pull requests.</p>
<h3 data-section-id="1aj1qsl" data-start="473" data-end="497">Key characteristics:</h3>
<ul data-start="498" data-end="871">
<li data-section-id="1mr87kg" data-start="498" data-end="562">
E2E tests ran on almost every PR affecting backend or frontend
</li>
<li data-section-id="1bdnob1" data-start="563" data-end="639">
Backend and frontend servers were started without strict lifecycle control
</li>
<li data-section-id="uigl0a" data-start="640" data-end="693">
Shared, static test database (<code data-start="672" data-end="680">app_db</code>) across runs
</li>
<li data-section-id="cwbljg" data-start="694" data-end="749">
Process cleanup relied on <code data-start="722" data-end="729">pkill</code> (non-deterministic)
</li>
<li data-section-id="7l38zd" data-start="750" data-end="796">
No concurrency control between pipeline runs
</li>
<li data-section-id="tic2yi" data-start="797" data-end="871">
Limited separation between CI (validation) and E2E (system verification)
</li>
</ul>
<hr data-start="873" data-end="876">
<h2 data-section-id="duj5d4" data-start="878" data-end="916">❌ Problems in the Previous Approach</h2>
<h3 data-section-id="3uwu1w" data-start="918" data-end="965">1. High Cost &amp; Inefficiency (FinOps impact)</h3>
<ul data-start="966" data-end="1107">
<li data-section-id="1pbauas" data-start="966" data-end="1017">
Full-stack E2E executed too frequently (every PR)
</li>
<li data-section-id="1m0i6hn" data-start="1018" data-end="1068">
Duplicate backend/frontend installations per run
</li>
<li data-section-id="vnl6n5" data-start="1069" data-end="1107">
Redundant database setup and seeding
</li>
</ul>
<p data-start="1109" data-end="1177">➡ Result: unnecessary GitHub Actions minutes and infrastructure cost</p>
<hr data-start="1179" data-end="1182">
<h3 data-section-id="7l1rgc" data-start="1184" data-end="1241">2. Flaky &amp; Non-Deterministic Tests (Reliability risk)</h3>
<ul data-start="1242" data-end="1462">
<li data-section-id="imw67g" data-start="1242" data-end="1285">
Backend readiness not explicitly verified
</li>
<li data-section-id="ycwav8" data-start="1286" data-end="1333">
Frontend could start before backend was ready
</li>
<li data-section-id="12w9l3y" data-start="1334" data-end="1400">
Process cleanup using <code data-start="1358" data-end="1365">pkill</code> risked killing unrelated processes
</li>
<li data-section-id="1pdwf6e" data-start="1401" data-end="1462">
Shared database caused potential state leakage between runs
</li>
</ul>
<p data-start="1464" data-end="1519">➡ Result: intermittent failures and reduced trust in CI</p>
<hr data-start="1521" data-end="1524">
<h3 data-section-id="1ttzbd3" data-start="1526" data-end="1570">3. Weak DevSecOps Separation of Concerns</h3>
<ul data-start="1571" data-end="1789">
<li data-section-id="olbbp4" data-start="1571" data-end="1664">
No clear distinction between:
<ul data-start="1605" data-end="1664">
<li data-section-id="1nklqnz" data-start="1605" data-end="1636">
fast feedback CI (lint/tests)
</li>
<li data-section-id="1fxgwmt" data-start="1639" data-end="1664">
system validation (E2E)
</li>
</ul>
</li>
<li data-section-id="1y51l97" data-start="1665" data-end="1727">
Security and reliability checks coupled to feature workflows
</li>
<li data-section-id="o4d8xw" data-start="1728" data-end="1789">
No concurrency control → duplicate runs consuming resources
</li>
</ul>
<p data-start="1791" data-end="1841">➡ Result: harder auditing, scaling, and governance</p>
<hr data-start="1843" data-end="1846">
<h3 data-section-id="gasgdf" data-start="1848" data-end="1880">4. Poor Pipeline Scalability</h3>
<ul data-start="1881" data-end="2078">
<li data-section-id="16g47c7" data-start="1881" data-end="1939">
Monolithic workflow design limited parallel optimization
</li>
<li data-section-id="17rlor7" data-start="1940" data-end="2015">
No ability to independently optimize backend vs frontend vs E2E pipelines
</li>
<li data-section-id="1tzbuv" data-start="2016" data-end="2078">
Matrix-based or shared workflows caused unnecessary coupling
</li>
</ul>
<p data-start="2080" data-end="2118">➡ Result: slow developer feedback loop</p>
<hr data-start="2120" data-end="2123">
<h2 data-section-id="1aj5h2u" data-start="2125" data-end="2156">🟢 AFTER (Refactored Design)</h2>
<p data-start="2158" data-end="2239">We refactored the system into a <strong data-start="2190" data-end="2238">separated, purpose-driven CI/CD architecture</strong>:</p>
<ul data-start="2241" data-end="2395">
<li data-section-id="1yu9jdg" data-start="2241" data-end="2285">
<code data-start="2243" data-end="2259">backend-ci.yml</code> → backend validation only
</li>
<li data-section-id="xlbfjo" data-start="2286" data-end="2332">
<code data-start="2288" data-end="2305">frontend-ci.yml</code> → frontend validation only
</li>
<li data-section-id="aukr0g" data-start="2333" data-end="2395">
<code data-start="2335" data-end="2350">e2e-tests.yml</code> → full system validation (release gate only)
</li>
</ul>
<p data-start="2397" data-end="2428">E2E pipeline was hardened with:</p>
<ul data-start="2429" data-end="2597">
<li data-section-id="10o09j5" data-start="2429" data-end="2466">
isolated ephemeral database per run
</li>
<li data-section-id="i7ex0q" data-start="2467" data-end="2511">
deterministic process lifecycle management
</li>
<li data-section-id="1oix2hf" data-start="2512" data-end="2544">
explicit backend health checks
</li>
<li data-section-id="1yhkiwp" data-start="2545" data-end="2567">
concurrency controls
</li>
<li data-section-id="1wuwc5e" data-start="2568" data-end="2597">
improved caching strategies
</li>
</ul>
<hr data-start="2599" data-end="2602">
<h2 data-section-id="1mozpl6" data-start="2604" data-end="2630">✅ Improvements Achieved</h2>
<h3 data-section-id="pmocbb" data-start="2632" data-end="2677">1. Cost Optimization (FinOps improvement)</h3>
<ul data-start="2678" data-end="2845">
<li data-section-id="fofgfe" data-start="2678" data-end="2739">
E2E now runs only on main branch pushes (or manual trigger)
</li>
<li data-section-id="1qw5gm2" data-start="2740" data-end="2790">
PR workflows no longer execute full system tests
</li>
<li data-section-id="13srvp0" data-start="2791" data-end="2845">
Reduced duplicate installations and service startups
</li>
</ul>
<p data-start="2847" data-end="2897">➡ <strong data-start="2849" data-end="2897">Result: significantly lower CI compute usage</strong></p>
<hr data-start="2899" data-end="2902">
<h3 data-section-id="2834x9" data-start="2904" data-end="2945">2. Improved Reliability &amp; Determinism</h3>
<ul data-start="2946" data-end="3149">
<li data-section-id="1415e6o" data-start="2946" data-end="3000">
Backend readiness explicitly validated via <code data-start="2991" data-end="3000">/health</code>
</li>
<li data-section-id="1dgjz7z" data-start="3001" data-end="3065">
Deterministic process management using PIDs instead of <code data-start="3058" data-end="3065">pkill</code>
</li>
<li data-section-id="ygnmeq" data-start="3066" data-end="3104">
Isolated ephemeral databases per run
</li>
<li data-section-id="j9gxtr" data-start="3105" data-end="3149">
Stable frontend/backend startup sequencing
</li>
</ul>
<p data-start="3151" data-end="3222">➡ <strong data-start="3153" data-end="3222">Result: reduced flaky tests and improved confidence in CI signals</strong></p>
<hr data-start="3224" data-end="3227">
<h3 data-section-id="1lvnl15" data-start="3229" data-end="3265">3. Stronger DevSecOps Separation</h3>
<ul data-start="3266" data-end="3553">
<li data-section-id="o6renc" data-start="3266" data-end="3477">
CI pipelines now enforce <strong data-start="3293" data-end="3328">clear responsibility boundaries</strong>:
<ul data-start="3332" data-end="3477">
<li data-section-id="uhev82" data-start="3332" data-end="3380">
CI = fast validation (lint, unit, integration)
</li>
<li data-section-id="1rygadc" data-start="3383" data-end="3416">
E2E = system-level verification
</li>
<li data-section-id="9ljaon" data-start="3419" data-end="3477">
Security (future-ready separation) = independent concern
</li>
</ul>
</li>
<li data-section-id="pndlnl" data-start="3478" data-end="3553">
Concurrency control prevents resource contention and redundant executions
</li>
</ul>
<p data-start="3555" data-end="3622">➡ <strong data-start="3557" data-end="3622">Result: better auditability, governance, and pipeline clarity</strong></p>
<hr data-start="3624" data-end="3627">
<h3 data-section-id="thp9nu" data-start="3629" data-end="3665">4. Improved Developer Experience</h3>
<ul data-start="3666" data-end="3843">
<li data-section-id="112z9fg" data-start="3666" data-end="3715">
Faster PR feedback loops (no full E2E overhead)
</li>
<li data-section-id="u6wuy4" data-start="3716" data-end="3775">
Clearer failure isolation (backend vs frontend vs system)
</li>
<li data-section-id="1i0iogc" data-start="3776" data-end="3806">
Reduced noise in CI failures
</li>
<li data-section-id="1uqfghw" data-start="3807" data-end="3843">
More predictable pipeline behavior
</li>
</ul>
<p data-start="3845" data-end="3906">➡ <strong data-start="3847" data-end="3906">Result: increased developer productivity and confidence</strong></p>
<hr data-start="3908" data-end="3911">
<h3 data-section-id="1w39r1s" data-start="3913" data-end="3959">5. Scalable Architecture for Future Growth</h3>
<ul data-start="3960" data-end="4171">
<li data-section-id="1wc7bqv" data-start="3960" data-end="4011">
Independent pipelines allow targeted optimization
</li>
<li data-section-id="16ol2ma" data-start="4012" data-end="4117">
Easier to extend with:
<ul data-start="4039" data-end="4117">
<li data-section-id="oh8jha" data-start="4039" data-end="4068">
security scanning pipelines
</li>
<li data-section-id="1w898zq" data-start="4071" data-end="4092">
performance testing
</li>
<li data-section-id="1275ki9" data-start="4095" data-end="4117">
deployment workflows
</li>
</ul>
</li>
<li data-section-id="12sdx66" data-start="4118" data-end="4171">
Supports future artifact reuse and build separation
</li>
</ul>
<p data-start="4173" data-end="4231">➡ <strong data-start="4175" data-end="4231">Result: CI/CD system is now modular and maintainable</strong></p>
<hr data-start="4233" data-end="4236">
<h2 data-section-id="mnv6cm" data-start="4238" data-end="4272">⚖️ Trade-offs Introduced (Cons)</h2>
<h3 data-section-id="pwrtzp" data-start="4274" data-end="4325">1. Slight delay in detecting integration issues</h3>
<ul data-start="4326" data-end="4414">
<li data-section-id="1pnh9vo" data-start="4326" data-end="4414">
Since E2E runs only on main, some integration issues may appear later in the lifecycle
</li>
</ul>
<p data-start="4416" data-end="4476">👉 Mitigation: strong backend/frontend CI reduces risk early</p>
<hr data-start="4478" data-end="4481">
<h3 data-section-id="g4lq0z" data-start="4483" data-end="4528">2. Slight increase in workflow complexity</h3>
<ul data-start="4529" data-end="4612">
<li data-section-id="sn1il5" data-start="4529" data-end="4565">
Multiple YAML files instead of one
</li>
<li data-section-id="15q2kbm" data-start="4566" data-end="4612">
Requires clearer documentation and ownership
</li>
</ul>
<p data-start="4614" data-end="4662">👉 Trade-off for scalability and maintainability</p>
<hr data-start="4664" data-end="4667">
<h2 data-section-id="sv9lp9" data-start="4669" data-end="4688">🧠 Final Outcome</h2>
<p data-start="4690" data-end="4738">This refactor transitions our CI/CD system from:</p>
<blockquote data-start="4740" data-end="4792">
<p data-start="4742" data-end="4792">❌ a tightly coupled, expensive, and flaky monolith</p>
</blockquote>
<p data-start="4794" data-end="4797">to:</p>
<blockquote data-start="4799" data-end="4873">
<p data-start="4801" data-end="4873">✅ a modular, cost-efficient, and DevSecOps-aligned pipeline architecture</p>
</blockquote>
<hr data-start="4875" data-end="4878">
<h2 data-section-id="1cs5vh0" data-start="4880" data-end="4893">🚀 Summary</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Dimension | Before | After
-- | -- | --
Cost | High (frequent full E2E runs) | Optimized (E2E gated on main)
Reliability | Flaky (shared state, pkill) | Deterministic (PID + health checks)
Security model | Implicit | Structured separation
Speed (PRs) | Slow | Fast CI feedback
Scalability | Monolithic | Modular pipelines

</div></div>
<hr data-start="5495" data-end="5498">
<p data-start="5500" data-end="5630" data-is-last-node="" data-is-only-node="">If you want, I can also turn this into a <strong data-start="5541" data-end="5582"><span class="entity-underline hover:entity-accent group inline cursor-pointer align-baseline whitespace-nowrap" role="button" tabindex="0"><span class="inline-flex items-center overflow-hidden align-middle" aria-hidden="true"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="group-hover:entity-accent icon text-token-text-tertiary inline-block transition-transform duration-150 ease-out group-hover:translate-x-0.5"><use href="/cdn/assets/sprites-core-97566a9e.svg#e04414" fill="currentColor"></use></svg></span><span class="group-hover:entity-accent whitespace-normal">formal ADR (Architecture Decision Record)</span></span></strong> or a <strong data-start="5588" data-end="5629"><span class="entity-underline hover:entity-accent group inline cursor-pointer align-baseline whitespace-nowrap" role="button" tabindex="0"><span class="inline-flex items-center overflow-hidden align-middle" aria-hidden="true"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="group-hover:entity-accent icon text-token-text-tertiary inline-block transition-transform duration-150 ease-out group-hover:translate-x-0.5"><use href="/cdn/assets/sprites-core-97566a9e.svg#e04414" fill="currentColor"></use></svg></span><span class="group-hover:entity-accent whitespace-normal">PR-ready explanation template</span></span></strong>.</p><!--EndFragment-->
</body>
</html>