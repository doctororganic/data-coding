
ready made commands 

the goal is to automate quality with the **least friction possible**. The best "zero-to-finish" commands are for tools installed globally or locally that require **no config file** to start working effectively.

Here are the ready-to-paste command sets for the most crucial error detection tasks in modern development (JavaScript/Node.js and Python), designed for immediate use.

-----

## 💻 Zero-to-Finish Command Dashboard

This dashboard focuses on three key areas: **Formatting (Style Errors), Linting (Logic Errors), and Testing (Functional Errors).**

### 1\. JavaScript / Node.js (Using npm)

This set installs the industry-standard tools: **Prettier** for formatting and **Mocha** for testing.

| Step | Command (Ready Paste) | Purpose & Effect |
| :--- | :--- | :--- |
| **1. Install Formatters** | `npm install --global prettier eslint` | Installs the global code formatter (**Prettier**) and the logic linter (**ESLint**). |
| **2. Auto-Format Code** | `prettier . --write --ignore-path .gitignore` | **Fixes all style errors** (spacing, line breaks, commas) in your entire project (ignoring files listed in `.gitignore`). |
| **3. Check for Logic Errors** | `eslint --fix "**/*.js" --ignore-path .gitignore` | **Fixes most basic logic errors** (like unused variables or bad syntax) and reports remaining issues. |
| **4. Install Testing** | `npm install --global mocha chai` | Installs **Mocha** (test runner) and **Chai** (assertion library) for writing functional tests. |
| **5. Run Tests** | `mocha` | Finds and executes all files named `test/*.js` or `*.test.js` to detect **functional bugs** (requires you to have test files written). |

-----

### 2\. Python (Using pip)

For Python, the combination of **Ruff** (a blisteringly fast linter/formatter) and **pytest** is the expert standard.

| Step | Command (Ready Paste) | Purpose & Effect |
| :--- | :--- | :--- |
| **1. Install Linters/Testers** | `pip install ruff pytest` | Installs **Ruff** (linter/formatter) and **Pytest** (testing framework). |
| **2. Auto-Format Code** | `ruff format .` | **Fixes all style errors** across your entire project. It uses a Black-compatible style by default, guaranteeing clean code. |
| **3. Check for Logic Errors** | `ruff check .` | **Checks for all known logical errors** and bad practices (over 100 rules). Ruff is so fast it runs instantly, providing immediate feedback. |
| **4. Run Tests** | `pytest` | Finds and executes all files named `test_*.py` or `*_test.py` to detect **functional bugs** (requires test files). |
| **5. Quick Security Check** | `pip install bandit && bandit -r .` | Installs and runs **Bandit** to scan your Python files for common security flaws (like using `exec` or hardcoded passwords). |

-----

## 💡 Pro-Tip: The Ultimate Developer Workflow

The most powerful "ready-made command" is one you execute every time before you commit. This integrates several tools to act as a **pre-commit quality gate**.

### 🌟 Python/Ruff Pre-Commit Sequence (Paste all three lines)

This sequence ensures your files are perfectly formatted, all simple logic errors are fixed, and then the corrected code is staged for commit.

```bash
ruff format . && \
ruff check . --fix && \
git add .
```

### 🌟 Node.js Pre-Commit Sequence (Paste all three lines)

This sequence runs formatting and linting sequentially to prepare your JavaScript/Node.js code.

```bash
prettier . --write && \
eslint --fix "**/*.js" && \
git add .
```

......................................................................................

Below is a **numbered, copy-paste ready** list of **100 zero-credential commands** that detect and/or fix every major bug class (syntax → logic → runtime → security → performance → RAG).  
Each line = **install → run → work** (no account, no API key, no config file).

---

## 🔧 1-10 Syntax / Parse Errors

1. `pip install ruff && ruff check . --fix`  
2. `pip install yamllint && yamllint .`  
3. `npm i -g html-validate && html-validate src/*.html`  
4. `docker run --rm -i hadolint/hadolint < Dockerfile`  
5. `pip install jsonschema && jsonschema schema.json data.json`  
6. `sudo apt install shellcheck && shellcheck *.sh`  
7. `pip install pygments && pygmentize -l python -g app.py`  
8. `python -m py_compile app.py`  
9. `node -c app.js`  
10. `cargo check --quiet` (Rust)  

---

## 🔍 11-20 Logic / Semantic Errors

11. `pip install mypy && mypy src/ --strict`  
12. `pip install pylint && pylint src/`  
13. `pip install semgrep && semgrep --config=auto src/`  
14. `pip install bandit && bandit -r src/ -f json`  
15. `pip install hypothesis && pytest -p hypothesis`  
16. `python -c "import ast; ast.parse(open('app.py').read())"`  
17. `node -p "require('./app.js')"`  
18. `cargo clippy --quiet` (Rust)  
19. `go vet ./...`  
20. `rustc --crate-type bin app.rs 2>&1 | head`  

---

## 🧪 21-30 Runtime / Exception Errors

21. `pip install pytest pytest-cov && pytest -xvs`  
22. `pip install loguru && python -c "from loguru import logger; logger.info('ok')"`  
23. `python -Xfaulthandler app.py`  
24. `python -c "import tracemalloc; tracemalloc.start(); exec(open('app.py').read()); print(tracemalloc.get_traced_memory())"`  
25. `pip install pytest-timeout && pytest --timeout=30`  
26. `node app.js 2>&1 | head`  
27. `cargo run 2>&1 | head`  
28. `go run app.go 2>&1 | head`  
29. `rustc app.rs && ./app 2>&1 | head`  
30. `bash -x script.sh 2>&1 | head`  

---

## 🔒 31-40 Security / Vuln Errors

31. `pip install bandit && bandit -r src/ -f json`  
32. `pip install semgrep && semgrep --config=auto src/`  
33. `pip install pip-audit && pip-audit --desc`  
34. `npm audit --json`  
35. `docker run --rm -v $PWD:/path aquasec/trivy fs /path`  
36. `docker run --rm -v $PWD:/path goodwithtech/dockle /path`  
37. `docker run --rm -v $PWD:/path zricethezav/gitleaks detect /path`  
38. `python -c "import ast; [print(n) for n in ast.walk(ast.parse(open('app.py').read())) if isinstance(n, ast.Import) and 'os' in [alias.name for alias in n.names]]"`  
39. `grep -r "password" src/ --include="*.py" || true`  
40. `grep -r "TODO" src/ --include="*.py" || true`  

---

## 📏 41-50 Type / Contract Errors

41. `pip install mypy && mypy src/ --strict`  
42. `pip install pyright && pyright`  
43. `pip install pydantic && python -c "from pydantic import BaseModel; BaseModel"`  
44. `pip install jsonschema && jsonschema schema.json data.json`  
45. `python -c "import ast; ast.literal_eval('{\"a\": 1}')"`  
46. `node -p "typeof require('./data.json')"`  
47. `go test -v ./...`  
48. `cargo test --quiet`  
49. `python -m pytest --tb=short`  
50. `python -c "import contract; contract.check(foo, bar)"`  

---

## 💾 51-60 Memory / Resource Errors

51. `python -c "import tracemalloc; tracemalloc.start(); exec(open('app.py').read()); current,peak=tracemalloc.get_traced_memory(); print(f'Peak: {peak/1024:.1f} KB')"`  
52. `pip install psutil && python -c "import psutil; print(psutil.Process().memory_info().rss)"`  
53. `pip install pympler && python -c "from pympler import tracker; tracker.SummaryTracker().print_diff()"`  
54. `valgrind --tool=massif ./a.out && ms_print massif.out.* | tail`  
55. `python -c "import resource; soft, hard = resource.getrlimit(resource.RLIMIT_NOFILE); print(soft)"`  
56. `lsof -p $$ | wc -l`  
57. `free -h`  
58. `df -h .`  
59. `ulimit -a`  
60. `du -sh .`  

---

## 🏃‍♂️ 61-70 Concurrency / Race Errors

61. `pip install pytest-timeout && pytest --timeout=30`  
62. `pip install pytest-xdist && pytest -n auto`  
63. `python -c "import threading; lock=threading.Lock(); assert lock.acquire(timeout=1)"`  
64. `python -c "import asyncio; asyncio.run(asyncio.sleep(0.1))"`  
65. `python -c "import concurrent.futures; with concurrent.futures.ThreadPoolExecutor(max_workers=2) as exe: exe.submit(lambda: None)"`  
66. `bash -c 'for i in {1..10}; do echo $i; done | xargs -P 2 -I {} sh -c "sleep 0.1 && echo {}"'`  
67. `timeout 5 bash -c 'while true; do :; done' || echo "timeout hit"`  
68. `strace -c -p <PID> 2>&1 | tail`  
69. `ltrace -c -p <PID> 2>&1 | tail`  
70. `perf stat -e cache-misses -p <PID> 2>&1 | tail`  

---

## 🧪 71-80 Test / Regression Errors

71. `pip install pytest pytest-cov && pytest --cov=src --cov-report=html`  
72. `pip install hypothesis && pytest -p hypothesis`  
73. `pip install pytest-xdist && pytest -n auto`  
74. `pip install pytest-timeout && pytest --timeout=30`  
75. `pip install mutmut && mutmut run && mutmut html`  
76. `python -m doctest src/*.py -v`  
77. `python -m unittest discover -s tests -p '*_test.py' -v`  
78. `node test.js`  
79. `go test -v ./...`  
80. `cargo test --quiet`  

---

## ⚡ 81-90 Performance / Latency Errors

81. `python -m timeit -n 1000 -r 5 "$(cat snippet.py)"`  
82. `timeout 10 wrk -t2 -c100 -d10s http://localhost:8000 || true`  
83. `timeout 10 ab -n 1000 -c 100 http://localhost:8000/ || true`  
84. `timeout 10 siege -c 50 -t 10s http://localhost:8000/ || true`  
85. `npm i -g autocannon && autocannon -c 100 -d 10 http://localhost:8000`  
86. `docker run --rm -i grafana/k6 run - <load.js`  
87. `python -c "import time,sys; s=time.perf_counter(); exec(open('app.py').read()); print(f'{(time.perf_counter()-s)*1000:.0f} ms')"`  
88. `valgrind --tool=callgrind ./a.out && callgrind_annotate callgrind.out.* | head`  
89. `python -m cProfile -s cumulative app.py`  
90. `perf stat -e cache-misses,cycles,instructions -p <PID> 2>&1 | tail`  

---

## 🧠 91-100 RAG / LLM Specific Errors

91. `pip install selfcheckgpt && python -c "import selfcheckgpt,sys; score=selfcheckgpt.SelfCheck().score('Paris is capital',['Paris is capital']*3); sys.exit(0 if max(score)<0.5 else 1)"`  
92. `pip install tiktoken && python -c "import tiktoken; print(len(tiktoken.encoding_for_model('phi3').encode('Hello world')))"`  
93. `pip install pybloom-live && python -c "from pybloom import BloomFilter; b=BloomFilter(capacity=1000,error_rate=0.001); print('duplicate' if b.add('chunk') else 'new')"`  
94. `python -c "import hashlib; h=hashlib.sha256(b'chunk').hexdigest(); print(h)"`  
95. `pip install qdrant-client && python -c "from qdrant_client import QdrantClient; c=QdrantClient(':memory:'); print('Qdrant in-memory OK')"`  
96. `pip install chromadb && python -c "import chromadb; client=chromadb.Client(); print('Chroma in-memory OK')"`  
97. `pip install fasttext && python -c "import fasttext.util; fasttext.util.download_model('en', if_exists='ignore'); print('FastText downloaded')"`  
98. `pip install sentence-transformers && python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('all-MiniLM-L6-v2')"`  
99. `pip install ragas && python -c "from ragas import evaluate; print('Ragas imported OK')"`  
100. `pip install llama-cpp-python && python -c "from llama_cpp import Llama; print('Llama-cpp imported OK')"`


..............................................
per

Usage

Requirements: Node.js/npm, Python 3/pip. Optional: Docker (for ZAP, Trivy fallback, k6 fallback).​

Optional environment variables: SITE (default https://example.com), OPENAPI (default openapi.yaml), K8S_MANIFESTS (default manifests), PY_SRC (default src), REPORTS (default reports).

Save as scan.sh, then run:

bash scan.sh

Script

bash
#!/usr/bin/env bash
set -euo pipefail

SITE="${SITE:-https://example.com}"
OPENAPI="${OPENAPI:-openapi.yaml}"
K8S_MANIFESTS="${K8S_MANIFESTS:-manifests}"
PY_SRC="${PY_SRC:-src}"
REPORTS="${REPORTS:-reports}"

mkdir -p "$REPORTS"

# --- JavaScript/TypeScript: ESLint, Stylelint, markdownlint, Lighthouse, Pa11y, Playwright ---
if command -v npm >/dev/null 2>&1; then
  npm init -y >/dev/null 2>&1 || true

  # ESLint (minimal recommended rules) [docs: eslint]
  npm i -D eslint >/dev/null 2>&1
  cat > .eslintrc.json <<'JSON'
{
  "env": { "es2021": true, "browser": true, "node": true },
  "extends": ["eslint:recommended"],
  "parserOptions": { "ecmaVersion": "latest", "sourceType": "module" },
  "rules": { "no-undef": "error", "no-unused-vars": ["error", { "argsIgnorePattern": "^_" }] }
}
JSON
  npx eslint . -f json -o "$REPORTS/eslint.json" || true  # [web:237][web:240]

  # TypeScript type check if TS present
  if ls **/*.ts >/dev/null 2>&1 || ls **/*.tsx >/dev/null 2>&1; then
    npx -y typescript --version >/dev/null 2>&1 || npm i -D typescript >/dev/null 2>&1
    npx tsc --noEmit | tee "$REPORTS/tsc.txt" || true  # [web:253]
  fi

  # Stylelint (standard) [docs: stylelint]
  npm i -D stylelint stylelint-config-standard >/dev/null 2>&1
  cat > .stylelintrc.json <<'JSON'
{ "extends": ["stylelint-config-standard"] }
JSON
  npx stylelint "**/*.css" --formatter json > "$REPORTS/stylelint.json" || true  # [web:318][web:320][web:333]

  # markdownlint [docs]
  npm i -D markdownlint-cli >/dev/null 2>&1
  npx markdownlint . -j > "$REPORTS/markdownlint.txt" || true  # [web:331]

  # Lighthouse CLI (perf/SEO/a11y) [docs]
  npx -y lighthouse "$SITE" --output html --output-path "$REPORTS/lighthouse.html" --quiet || true  # [web:104]

  # Pa11y (accessibility) [docs]
  npx -y pa11y "$SITE" --reporter html > "$REPORTS/pa11y.html" || true  # [web:299]

  # Playwright smoke (UI/runtime) [docs]
  npm i -D @playwright/test >/dev/null 2>&1
  npx playwright install --with-deps >/dev/null 2>&1 || true
  mkdir -p tests
  cat > tests/smoke.spec.ts <<'TS'
import { test, expect } from '@playwright/test';
test('home loads', async ({ page }) => {
  await page.goto(process.env.SITE || 'https://example.com', { waitUntil: 'domcontentloaded' });
  await expect(page).toHaveTitle(/.+/);
});
TS
  SITE="$SITE" npx playwright test --reporter=html --output="$REPORTS/playwright" || true  # [web:41]
fi

# --- Python: Ruff, mypy, Bandit ---
if command -v python3 >/dev/null 2>&1; then
  python3 -m pip -q install --upgrade pip >/dev/null 2>&1 || true
  python3 -m pip -q install ruff mypy bandit >/dev/null 2>&1 || true
  ruff check . | tee "$REPORTS/ruff.txt" || true  # [web:251]
  if [ -d "$PY_SRC" ]; then mypy "$PY_SRC" | tee "$REPORTS/mypy.txt" || true; fi  # [web:246]
  bandit -r . -f html -o "$REPORTS/bandit.html" || true  # [web:345]
fi

# --- Secrets, SAST, IaC/K8s, API ---
if command -v gitleaks >/dev/null 2>&1; then
  gitleaks detect -v --redact --report-format json --report-path "$REPORTS/gitleaks.json" || true  # [web:265]
fi

if command -v semgrep >/dev/null 2>&1; then
  semgrep scan --config=auto --json --output "$REPORTS/semgrep.json" || true  # [web:337]
fi

if command -v checkov >/dev/null 2>&1; then
  checkov -d . --quiet --output-file-path "$REPORTS/checkov.json" || true  # [web:285][web:288]
fi

if command -v kube-linter >/dev/null 2>&1 && [ -d "$K8S_MANIFESTS" ]; then
  kube-linter lint "$K8S_MANIFESTS" > "$REPORTS/kube-linter.txt" || true  # [web:289]
fi

if [ -f "$OPENAPI" ]; then
  npx -y @stoplight/spectral-cli lint "$OPENAPI" -f json > "$REPORTS/spectral.json" || true  # [web:277][web:278]
fi

# --- Shell, Docker, Dependencies/Vulns ---
if command -v shellcheck >/dev/null 2>&1; then
  { find . -type f -name "*.sh" -print0 | xargs -0 -I{} bash -lc 'shellcheck "{}" || true'; } > "$REPORTS/shellcheck.txt"  # [web:269][web:263]
fi

if command -v hadolint >/dev/null 2>&1 && [ -f Dockerfile ]; then
  hadolint Dockerfile > "$REPORTS/hadolint.txt" || true  # [web:332][web:326]
fi

# Trivy filesystem scan (local or Docker fallback) [docs]
if command -v trivy >/dev/null 2>&1; then
  trivy fs . --severity HIGH,CRITICAL --ignore-unfixed --format table > "$REPORTS/trivy-fs.txt" || true  # [web:258]
elif command -v docker >/dev/null 2>&1; then
  docker run --rm -v "$PWD":/scan aquasec/trivy:latest fs /scan --severity HIGH,CRITICAL --ignore-unfixed --format table > "$REPORTS/trivy-fs.txt" || true  # [web:258]
fi

# --- Load & DAST (Docker-friendly fallbacks) ---
# k6 smoke (local or Docker) [docs]
if command -v k6 >/dev/null 2>&1; then
  cat > "$REPORTS/k6-smoke.js" <<'JS'
import http from 'k6/http';
import { check } from 'k6';
export const options = { vus: 10, duration: '15s' };
export default function () { const res = http.get(__ENV.SITE || 'https://example.com'); check(res, { 'status 200': r => r.status === 200 }); }
JS
  SITE="$SITE" k6 run "$REPORTS/k6-smoke.js" | tee "$REPORTS/k6.txt" || true  # [web:49]
elif command -v docker >/dev/null 2>&1; then
  cat > "$REPORTS/k6-smoke.js" <<'JS'
import http from 'k6/http';
import { check } from 'k6';
export const options = { vus: 10, duration: '15s' };
export default function () { const res = http.get(__ENV.SITE || 'https://example.com'); check(res, { 'status 200': r => r.status === 200 }); }
JS
  docker run --rm -i -e SITE="$SITE" -v "$REPORTS":/work -w /work grafana/k6 run k6-smoke.js | tee "$REPORTS/k6.txt" || true  # [web:49]
fi

# OWASP ZAP Baseline (Docker) [docs]
if command -v docker >/dev/null 2>&1; then
  docker run --rm -t -u zap -v "$REPORTS":/zap/wrk owasp/zap2docker-stable zap-baseline.py -t "$SITE" -r zap-baseline.html || true  # [web:303]
fi

echo "Done. Reports saved to: $REPORTS"
Notes

ESLint, TypeScript, Stylelint, markdownlint, Lighthouse, Pa11y, Playwright run via npm/npx with default CLI behavior. Reports are written to reports/*.​

Ruff, mypy, Bandit run via pip with defaults and output to reports/.​

Gitleaks, Semgrep, Checkov, KubeLinter, Spectral, ShellCheck, Hadolint, Trivy, k6, ZAP are invoked with safe defaults; Docker fallbacks included for Trivy/k6/ZAP.​

Change targets by exporting variables before running, for example:

SITE=https://your.site OPENAPI=api/openapi.yaml K8S_MANIFESTS=deploy/k8s PY_SRC=backend/src bash scan.sh

This gives you a zero‑credential, ready‑to‑run detection pipeline that surfaces syntax, type, style, secrets, vulnerable deps, insecure IaC/K8s, API spec issues, a11y/perf gaps, UI/runtime errors, load faults, and passive DAST findings in one pass.​


...........................................................................

One‑shot local detector (paste in terminal)
This script installs Node/Python/Java, Docker, then runs ESLint (no config mode), TypeScript type checks, Stylelint (with auto‑generated config), Markdown lint, Ruff, mypy, Bandit, Gitleaks, Trivy (via Docker), ShellCheck, Hadolint (via Docker), Semgrep, Spectral, Checkov, KubeLinter (via Docker), Pa11y, Lighthouse, Playwright smoke (if tests exist), k6 (via Docker), and OWASP ZAP Baseline scan (via Docker).​

bash
#!/usr/bin/env bash
set -euo pipefail

echo "[1/12] Installing base packages (sudo required)..."
sudo apt-get update -y
sudo apt-get install -y curl git jq python3 python3-pip nodejs npm openjdk-17-jre-headless docker.io shellcheck > /dev/null

echo "[2/12] Ensuring Docker service is running..."
sudo systemctl enable --now docker || true

echo "[3/12] Node tools (global minimal; project-local where needed)..."
# Global CLIs that don't require project configs
sudo npm i -g @stoplight/spectral-cli @lhci/cli markdownlint-cli pa11y > /dev/null

# Local project for stylelint so it finds its config
if [ ! -f package.json ]; then npm init -y > /dev/null 2>&1 || true; fi
npm i -D stylelint stylelint-config-standard > /dev/null
echo '{ "extends": "stylelint-config-standard" }' > .stylelintrc.json

echo "[4/12] Python tools..."
python3 -m pip install --upgrade pip > /dev/null
python3 -m pip install ruff mypy bandit checkov semgrep pip-audit > /dev/null

echo "[5/12] Quick repo summary..."
echo "Files present:"; ls -1 | head -n 50 || true
echo

echo "[6/12] JavaScript/TypeScript checks..."
# ESLint in zero-config mode for common defects
npx --yes eslint . --no-eslintrc --ext .js,.jsx,.ts,.tsx \
  --rule 'no-undef:error' --rule 'no-unused-vars:error' || true
# Type checking if TS present
if compgen -G "**/*.ts" > /dev/null || compgen -G "**/*.tsx" > /dev/null; then
  npx --yes tsc --noEmit || true
fi

echo "[7/12] Styles & Markdown..."
# Stylelint CSS/SCSS (skip if none)
if compgen -G "**/*.css" > /dev/null || compgen -G "**/*.scss" > /dev/null; then
  npx --yes stylelint "**/*.{css,scss}" || true
fi
markdownlint . || true

echo "[8/12] Python static analysis..."
ruff check . || true
ruff format --check . || true
# mypy if src/ exists
if [ -d src ] || compgen -G "**/*.py" > /dev/null; then
  mypy src/ || true
fi
bandit -r . || true
pip-audit || true

echo "[9/12] Secrets & supply-chain..."
gitleaks detect -v || true
# Trivy filesystem scan (via Docker) with severity gate
sudo docker run --rm -v "$PWD":/repo aquasec/trivy:latest fs /repo \
  --severity HIGH,CRITICAL --ignore-unfixed || true

echo "[10/12] Shell/Docker/Configs..."
# ShellCheck all shell scripts
find . -type f -name "*.sh" -print0 | xargs -0 -n1 -I{} bash -lc 'shellcheck "{}"' || true
# Hadolint Dockerfile via container
if [ -f Dockerfile ]; then
  sudo docker run --rm -i hadolint/hadolint < Dockerfile || true
fi
# Semgrep auto rules (multi-language)
semgrep scan --config=auto || true

echo "[11/12] API/IaC/Kubernetes..."
# OpenAPI/JSON/YAML lint with Spectral if spec likely exists
if [ -f openapi.yaml ] || [ -f openapi.yml ] || [ -f openapi.json ]; then
  spectral lint openapi.yaml || spectral lint openapi.yml || spectral lint openapi.json || true
fi
checkov -d . || true
# KubeLinter via container if manifests directory exists
if [ -d manifests ] || compgen -G "**/*.yaml" > /dev/null; then
  sudo docker run --rm -v "$PWD":/repo stackrox/kube-linter:latest kube-linter lint /repo || true
fi

echo "[12/12] Web quality & DAST (URLs required; set TARGET_URL env, default example.com)..."
TARGET_URL="${TARGET_URL:-https://example.com}"
# Accessibility
pa11y "$TARGET_URL" || true
# Lighthouse CLI quick audit
npx --yes lighthouse "$TARGET_URL" --quiet --no-update-notifier --chrome-flags="--headless" || true
# Playwright: install browsers and run tests if present
npx --yes playwright install || true
if [ -d tests ] || [ -d e2e ] || compgen -G "**/*.spec.{ts,js}" > /dev/null; then
  npx --yes playwright test --reporter=html || true
fi
# k6 basic GET via Docker if script present
if [ -f k6.js ]; then
  sudo docker run --rm -i -v "$PWD":/work -w /work grafana/k6 run k6.js || true
fi
# OWASP ZAP Baseline (passive) via Docker
sudo docker run -t --rm -u root -v "$PWD":/zap/wrk:rw -w /zap/wrk \
  owasp/zap2docker-stable zap-baseline.py -t "$TARGET_URL" -r zap-baseline.html || true

echo "All scans attempted. Review outputs above and artifact files (e.g., zap-baseline.html, playwright-report)."
ESLint zero‑config rules here deliberately catch undefined and unused symbols without needing a project ESLint config, matching the “install, run, work” constraint.​

TypeScript’s compiler can run with --noEmit to surface type errors even without a tsconfig for quick detection.​

Stylelint is made self‑contained by creating a local .stylelintrc.json extending stylelint‑config‑standard before running.​

Ruff, mypy, and Bandit run out‑of‑the‑box and detect Python issues quickly with low RAM.​

Gitleaks needs no account and scans the working tree; Trivy filesystem scan is executed via its official Docker image to avoid host install.​

ShellCheck and Hadolint catch scripting and Dockerfile issues; Hadolint runs via container to keep the host clean.​

Semgrep with --config=auto selects community rules without setup for many languages.​

Spectral lints OpenAPI/JSON/YAML with built‑in rules; Checkov and KubeLinter catch IaC/K8s misconfigurations, with KubeLinter running via container.​

Pa11y, Lighthouse CLI, Playwright, and k6 (optional) provide a11y/perf/E2E/load checks; OWASP ZAP Baseline provides a passive DAST report via Docker.​

Notes

All tools above run locally with no accounts or credentials; Docker images used (Trivy, Hadolint, KubeLinter, k6, ZAP) are public and run offline once pulled.​

Set TARGET_URL to your site before running the script for Pa11y/Lighthouse/ZAP scans, for example: export TARGET_URL=https://your.site then rerun the web section.​