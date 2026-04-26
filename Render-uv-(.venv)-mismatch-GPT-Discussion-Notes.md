<html>
    <body>
        <!--StartFragment-->
        <p data-start="0" data-end="101">
            Good — this is the point where you <em data-start="35" data-end="57">stop fighting errors</em> and set up a
            clean, deterministic pipeline.
        </p>
        <p data-start="103" data-end="153">You’ve basically been running into one core issue:</p>
        <blockquote data-start="155" data-end="235">
            <p data-start="157" data-end="235">
                Render owns the runtime <code data-start="181" data-end="188">.venv</code>, while uv wants to manage its
                own environment.
            </p>
        </blockquote>
        <p data-start="237" data-end="252">So the goal is:</p>
        <blockquote data-start="254" data-end="320">
            <p data-start="256" data-end="320">
                <strong data-start="256" data-end="320"
                    >Make uv install INTO Render’s environment, not alongside it.</strong
                >
            </p>
        </blockquote>
        <hr data-start="322" data-end="325" />
        <h1 data-section-id="1bdaht9" data-start="327" data-end="385">
            🧠 Target architecture (what “stable uv + Render” means)
        </h1>
        <p data-start="387" data-end="395">We want:</p>
        <ul data-start="397" data-end="564">
            <li data-section-id="1m65eyb" data-start="397" data-end="433">Render provides the Python runtime</li>
            <li data-section-id="g19i3w" data-start="434" data-end="473">uv only manages dependency resolution</li>
            <li data-section-id="19jg9mz" data-start="474" data-end="508">NO separate virtual environments</li>
            <li data-section-id="cofuzl" data-start="509" data-end="528">NO PATH conflicts</li>
            <li data-section-id="bpr15v" data-start="529" data-end="542">
                NO <code data-start="534" data-end="542">uv run</code>
            </li>
            <li data-section-id="d1rvc8" data-start="543" data-end="564">
                NO <code data-start="548" data-end="564">.venv mismatch</code>
            </li>
        </ul>
        <hr data-start="566" data-end="569" />
        <h1 data-section-id="ixrrq2" data-start="571" data-end="619">🥇 Recommended stable setup (production-grade)</h1>
        <h2 data-section-id="1v7et61" data-start="621" data-end="662">🔧 1. pyproject.toml (clean &amp; minimal)</h2>
        <pre
            class="overflow-visible! px-0!"
            data-start="664"
            data-end="838"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>[project]</span><br><span>name = "backend"</span><br><span>version = "0.1.0"</span><br><span>requires-python = "&gt;=3.12"</span><br><br><span>dependencies = [</span><br><span>    "fastapi",</span><br><span>    "uvicorn[standard]",</span><br><span>    "sqlalchemy",</span><br><span>]</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <p data-start="840" data-end="853">👉 Important:</p>
        <ul data-start="854" data-end="915">
            <li data-section-id="eoyhbr" data-start="854" data-end="888">❌ no dev group needed for Render</li>
            <li data-section-id="1de7t5u" data-start="889" data-end="915">❌ no tool-specific hacks</li>
        </ul>
        <hr data-start="917" data-end="920" />
        <h2 data-section-id="1yfr9k2" data-start="922" data-end="966">🔒 2. Lock file (IMPORTANT for stability)</h2>
        <p data-start="968" data-end="980">Run locally:</p>
        <pre
            class="overflow-visible! px-0!"
            data-start="982"
            data-end="1012"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>uv lock</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <p data-start="1014" data-end="1021">Commit:</p>
        <pre
            class="overflow-visible! px-0!"
            data-start="1023"
            data-end="1056"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>uv.lock</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <p data-start="1058" data-end="1116">👉 This ensures Render installs EXACT versions every time.</p>
        <hr data-start="1118" data-end="1121" />
        <h1 data-section-id="6eareb" data-start="1123" data-end="1174">
            ⚙️ 3. Render configuration (this is the key part)
        </h1>
        <h2 data-section-id="9d7xk9" data-start="1176" data-end="1202">🟢 Environment variable</h2>
        <pre
            class="overflow-visible! px-0!"
            data-start="1204"
            data-end="1245"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>PYTHON_VERSION=3.12</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <hr data-start="1247" data-end="1250" />
        <h2 data-section-id="1cu6dy" data-start="1252" data-end="1286">🟢 Build command (CRITICAL FIX)</h2>
        <pre
            class="overflow-visible! px-0!"
            data-start="1288"
            data-end="1364"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>pip install uv &amp;&amp; uv sync </span><span class="ͼu">--frozen</span><span> </span><span class="ͼu">--no-dev</span><span> </span><span class="ͼu">--active</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <h3 data-section-id="fgry8k" data-start="1366" data-end="1387">Why this matters:</h3>
        <ul data-start="1389" data-end="1526">
            <li data-section-id="kqcmmw" data-start="1389" data-end="1446">
                <code data-start="1391" data-end="1401">--active</code> → forces uv to install INTO Render’s
                <code data-start="1439" data-end="1446">.venv</code>
            </li>
            <li data-section-id="1jcqb9g" data-start="1447" data-end="1489">
                <code data-start="1449" data-end="1459">--no-dev</code> → prevents test/dev pollution
            </li>
            <li data-section-id="axqi7c" data-start="1490" data-end="1526">
                <code data-start="1492" data-end="1502">--frozen</code> → reproducible installs
            </li>
        </ul>
        <p data-start="1528" data-end="1580">👉 This is the missing piece in your previous setup.</p>
        <hr data-start="1582" data-end="1585" />
        <h2 data-section-id="1797eej" data-start="1587" data-end="1620">🟢 Start command (ALWAYS this)</h2>
        <pre
            class="overflow-visible! px-0!"
            data-start="1622"
            data-end="1704"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>python </span><span class="ͼu">-m</span><span> uvicorn app.main:app </span><span class="ͼu">--host</span><span> </span><span class="ͼq">0</span><span>.0.0.0 </span><span class="ͼu">--port</span><span> </span><span class="ͼt">$PORT</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <p data-start="1706" data-end="1780">
            ✔ no CLI dependency<br data-start="1725" data-end="1728" />
            ✔ no PATH dependency<br data-start="1748" data-end="1751" />
            ✔ no uv runtime involvement
        </p>
        <hr data-start="1782" data-end="1785" />
        <h1 data-section-id="1s2tvhs" data-start="1787" data-end="1821">🔥 Why this setup actually works</h1>
        <h2 data-section-id="ctq97g" data-start="1823" data-end="1852">Before (your broken model)</h2>
        <pre
            class="overflow-visible! px-0!"
            data-start="1854"
            data-end="1925"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>uv creates env → Render uses different env → uvicorn disappears</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <hr data-start="1927" data-end="1930" />
        <h2 data-section-id="1l11psy" data-start="1932" data-end="1955">After (stable model)</h2>
        <pre
            class="overflow-visible! px-0!"
            data-start="1957"
            data-end="2038"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>uv installs INTO Render .venv → Render runs same env → everything matches</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <hr data-start="2040" data-end="2043" />
        <h1 data-section-id="wtmw5" data-start="2045" data-end="2091">🧠 Key design rule (this is the real lesson)</h1>
        <blockquote data-start="2093" data-end="2197">
            <p data-start="2095" data-end="2197">
                ❌ Never let uv create its own runtime environment on Render<br data-start="2154" data-end="2157" />
                ✔ Only use uv as a dependency resolver
            </p>
        </blockquote>
        <hr data-start="2199" data-end="2202" />
        <h1 data-section-id="28lfol" data-start="2204" data-end="2246">🚨 Common mistakes (avoid these forever)</h1>
        <h3 data-section-id="1qjzi19" data-start="2248" data-end="2265">❌ DO NOT use:</h3>
        <pre
            class="overflow-visible! px-0!"
            data-start="2266"
            data-end="2295"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>uv run python ...</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <p data-start="2297" data-end="2301">Why:</p>
        <ul data-start="2302" data-end="2357">
            <li data-section-id="1gq2rsb" data-start="2302" data-end="2331">bypasses Render environment</li>
            <li data-section-id="6odni3" data-start="2332" data-end="2357">
                causes <code data-start="2341" data-end="2357">.venv mismatch</code>
            </li>
        </ul>
        <hr data-start="2359" data-end="2362" />
        <h3 data-section-id="thjn0n" data-start="2364" data-end="2392">
            <span role="text">❌ DO NOT omit <code data-start="2382" data-end="2392">--active</code></span>
        </h3>
        <p data-start="2393" data-end="2404">Without it:</p>
        <ul data-start="2405" data-end="2471">
            <li data-section-id="2q8iw0" data-start="2405" data-end="2435">uv installs into its own env</li>
            <li data-section-id="7yqyp" data-start="2436" data-end="2471">Render runtime won't see packages</li>
        </ul>
        <hr data-start="2473" data-end="2476" />
        <h3 data-section-id="1jj617k" data-start="2478" data-end="2523">❌ DO NOT mix pip + uv installs in runtime</h3>
        <p data-start="2524" data-end="2529">Pick:</p>
        <ul data-start="2530" data-end="2567">
            <li data-section-id="keujsh" data-start="2530" data-end="2546">uv for install</li>
            <li data-section-id="q7u96j" data-start="2547" data-end="2567">python for runtime</li>
        </ul>
        <hr data-start="2569" data-end="2572" />
        <h1 data-section-id="1acxju0" data-start="2574" data-end="2620">
            🧪 What your logs should look like after fix
        </h1>
        <p data-start="2622" data-end="2638">You want to see:</p>
        <pre
            class="overflow-visible! px-0!"
            data-start="2640"
            data-end="2684"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>+ fastapi</span><br><span>+ uvicorn</span><br><span>+ sqlalchemy</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <p data-start="2686" data-end="2698">AND runtime:</p>
        <pre
            class="overflow-visible! px-0!"
            data-start="2700"
            data-end="2747"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>==&gt; Running 'python -m uvicorn ...'</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <p data-start="2749" data-end="2752">NO:</p>
        <ul data-start="2753" data-end="2821">
            <li data-section-id="1so5nps" data-start="2753" data-end="2774">“uvicorn not found”</li>
            <li data-section-id="1dpebuz" data-start="2775" data-end="2802">“No module named uvicorn”</li>
            <li data-section-id="1xzobc8" data-start="2803" data-end="2821">“.venv mismatch”</li>
        </ul>
        <hr data-start="2823" data-end="2826" />
        <h1 data-section-id="11jtjk2" data-start="2828" data-end="2857">🧭 Mental model (important)</h1>
        <p data-start="2859" data-end="2881">Think of it like this:</p>
        <div class="TyagGW_tableContainer">
            <div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
                Layer | Responsibility -- | -- uv | resolves + locks dependencies Render | owns execution environment
                python -m uvicorn | runs app safely inside that environment
            </div>
        </div>
        <hr data-start="3079" data-end="3082" />
        <h1 data-section-id="6bngku" data-start="3084" data-end="3116">🥇 Final “gold standard” setup</h1>
        <h3 data-section-id="fieyyy" data-start="3118" data-end="3128">Build:</h3>
        <pre
            class="overflow-visible! px-0!"
            data-start="3129"
            data-end="3193"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>pip install uv &amp;&amp; uv sync </span><span class="ͼu">--frozen</span><span> </span><span class="ͼu">--no-dev</span><span> </span><span class="ͼu">--active</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <h3 data-section-id="on77r0" data-start="3195" data-end="3205">Start:</h3>
        <pre
            class="overflow-visible! px-0!"
            data-start="3206"
            data-end="3276"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>python </span><span class="ͼu">-m</span><span> uvicorn app.main:app </span><span class="ͼu">--host</span><span> </span><span class="ͼq">0</span><span>.0.0.0 </span><span class="ͼu">--port</span><span> </span><span class="ͼt">$PORT</span></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
        <h3 data-section-id="yndwox" data-start="3278" data-end="3286">Env:</h3>
        <pre
            class="overflow-visible! px-0!"
            data-start="3287"
            data-end="3318"
        ><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼk ͼy"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>PYTHON_VERSION=3.12</span></div></div></div></div></div></div></div></div></div></div></div></div></div></pre>
        <!--EndFragment-->
    </body>
</html>
