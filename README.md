<p align="center">
  <img src="assets/showcase/cover.png" alt="SMART-HUNTER: ML-guided web vulnerability scanning in the terminal" width="100%">
</p>

<h1 align="center">SMART-HUNTER</h1>

<p align="center">
  An automated, machine-learning-guided web vulnerability scanner for <b>authorised</b> penetration testing: reconnaissance, vulnerability prediction, and active checks for SQL injection, XSS, command injection, CSRF, IDOR, XXE, SSRF and path traversal, in one terminal workflow.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python_3.10+-3776AB?logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white">
  <img alt="httpx" src="https://img.shields.io/badge/httpx-HTTP%2F2-0b7285">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Kali tools" src="https://img.shields.io/badge/sqlmap%20%C2%B7%20nmap%20%C2%B7%20ffuf%20%C2%B7%20commix-557C94?logo=kalilinux&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-yellow.svg">
</p>

> [!WARNING]
> SMART-HUNTER sends attack payloads. Use it only against systems you own or have written permission to test.

---

## Overview

SMART-HUNTER doesn't send every payload at every page. It first learns the target: it crawls pages, forms and parameters, detects the framework and any WAF, and extracts 36 features from what it sees. A trained model then predicts which vulnerability classes are most likely, and the scanners run with that guidance. After testing, a second prediction combines the live features with the confirmed results.

Each scanner can also run on its own from the menu, and findings come out as a security assessment report with a risk score.

## Key features

### Two-phase machine-learning prediction
- **Phase 1, after recon:** risk per vulnerability class from URL structure, parameters, forms, headers and WAF signals.
- **Phase 2, after testing:** a refined prediction that includes the confirmed findings.
- The model (gradient-boosted trees, one-vs-rest) trains from the bundled datasets on first run and is cached as `Data/vulnerability_model.pkl`.

### Scanners
- **SQL injection:** error-based, UNION (column count), boolean, time-based and out-of-band checks, with sqlmap as a follow-up.
- **XSS:** reflected, stored and DOM checks, plus an XSStrike-based engine and context-aware payloads.
- **Command injection:** output signatures, math probes, time-based and out-of-band checks, with Commix integration.
- **CSRF:** missing tokens, Referer handling (missing, substring, subdomain and path bypasses), CORS, cookie and SameSite checks, with generated proof-of-concept HTML.
- **IDOR:** ten modules, including path segments, API objects, multi-step flows and unpredictable IDs.
- **XXE**, **SSRF** (out-of-band) and **path traversal** with WAF-bypass encodings.

### Reconnaissance
- Concurrent crawling, form and parameter discovery, framework detection, WAF detection (`wafw00f`) and redirect tracking.
- Optional `ffuf` fuzzing and `nmap` service discovery, plus a Metasploit module for network targets (`UI/machine.py`).

### Reporting and data
- An assessment report per scan: confirmed findings, candidates and a risk score.
- Results written to CSV datasets and optionally PostgreSQL, which feed future model training.

## Visual showcase

> The captures are real SMART-HUNTER sessions recorded with `script` and replayed in a terminal renderer. The targets were two applications running on `127.0.0.1` only: the CSRF practice labs in [`csrf_test_labs/`](csrf_test_labs) and a small deliberately vulnerable shop with SQL injection, reflected XSS, an IDOR and a simulated command-injection endpoint that echoes canned output instead of executing anything. Every run was inside an isolated network namespace with loopback only, so nothing reached the internet: the cloud asset sync was skipped, and out-of-band checks had no Interactsh server to register with. SMART-HUNTER is a terminal tool, so the mobile captures show the same sessions at phone width.

### Walkthrough videos

| Desktop | Mobile |
| :---: | :---: |
| [▶ Full scan walkthrough (68s)](assets/showcase/demo-desktop.mp4) | [▶ Full scan at phone width (68s)](assets/showcase/demo-mobile.mp4) |
| A full scan of the lab, sped up: recon, ML prediction, scanners, report, final prediction and summary | The same session |

### Full scan

| Stage | Desktop | Mobile |
| --- | :---: | :---: |
| **Recon**: framework, headers, parameter discovery | <img src="assets/showcase/desktop-full-scan-start.png" width="480"> | <img src="assets/showcase/mobile-full-scan-start.png" width="180"> |
| **Phase 1 prediction** after recon | <img src="assets/showcase/desktop-full-scan-recon-prediction.png" width="480"> | <img src="assets/showcase/mobile-full-scan-recon-prediction.png" width="180"> |
| **Scanning**: XSS findings live | <img src="assets/showcase/desktop-full-scan-xss.png" width="480"> | <img src="assets/showcase/mobile-full-scan-xss.png" width="180"> |
| **Phase 2 prediction** and summary | <img src="assets/showcase/desktop-full-scan-report.png" width="480"> | <img src="assets/showcase/mobile-full-scan-report.png" width="180"> |
| **Findings**: 53 confirmed across XSS, SQLi, CSRF, command injection and XXE | <img src="assets/showcase/desktop-full-scan-summary.png" width="480"> | <img src="assets/showcase/mobile-full-scan-summary.png" width="180"> |

### Menu and standalone scanners

| Screen | Desktop | Mobile |
| --- | :---: | :---: |
| **Main menu** | <img src="assets/showcase/desktop-main-menu.png" width="480"> | <img src="assets/showcase/mobile-main-menu.png" width="180"> |
| **Help** | <img src="assets/showcase/desktop-help.png" width="480"> | <img src="assets/showcase/mobile-help.png" width="180"> |
| **Choose a scanner** | <img src="assets/showcase/desktop-choose-scanner.png" width="480"> | <img src="assets/showcase/mobile-choose-scanner.png" width="180"> |
| **SQL injection**: UNION column count found on `category` | <img src="assets/showcase/desktop-sqli-scan.png" width="480"> | <img src="assets/showcase/mobile-sqli-scan.png" width="180"> |
| **XSS**: reflected XSS on `q` | <img src="assets/showcase/desktop-xss-scan.png" width="480"> | <img src="assets/showcase/mobile-xss-scan.png" width="180"> |
| **Command injection**: six signatures on `host` | <img src="assets/showcase/desktop-command-injection-scan.png" width="480"> | <img src="assets/showcase/mobile-command-injection-scan.png" width="180"> |
| **CSRF**: five findings and PoC pages on the practice lab | <img src="assets/showcase/desktop-csrf-scan.png" width="480"> | <img src="assets/showcase/mobile-csrf-scan.png" width="180"> |
| **IDOR**: one suspected candidate | <img src="assets/showcase/desktop-idor-scan.png" width="480"> | <img src="assets/showcase/mobile-idor-scan.png" width="180"> |

In these runs the scanners missed two real issues in the lab: the numeric SQL injection on `/product?id=`, and the IDOR on `/order?id=`, which came out only as a "suspected" candidate.

## Tech stack

| Area | Choice |
| --- | --- |
| Language | Python 3 (developed on 3.10+; captured with 3.14) |
| HTTP | `httpx` with HTTP/2, `requests`, BeautifulSoup, lxml |
| Machine learning | scikit-learn (HistGradientBoosting, one-vs-rest), pandas, NumPy, joblib |
| Optional AI | Qwen2.5-Coder header analysis through `transformers` + `torch` (skipped when not installed) |
| Storage | CSV datasets in `Data/Datasets/`, optional PostgreSQL (`psycopg2`) |
| External tools | sqlmap, Commix, nmap, ffuf, wafw00f, Metasploit (`pymetasploit3`), Interactsh / Burp Collaborator for out-of-band checks |

## Getting started

Requires Python 3.10+ on Linux (Kali has every external tool preinstalled), or Windows with the tools in WSL.

```bash
git clone https://github.com/tellihatem/SMART-HUNTER.git
cd SMART-HUNTER
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

`requirements.txt` includes TensorFlow, Torch and the Qwen dependencies used for research notebooks and the optional AI analysis. The scanners themselves need only the core packages, so for a lighter install:

```bash
pip install "httpx[http2]" requests beautifulsoup4 lxml numpy pandas scikit-learn joblib \
  colorama fuzzywuzzy python-levenshtein tld validators psutil python-nmap pyyaml \
  python-dateutil tqdm python-dotenv psycopg2-binary pydantic pymetasploit3
```

System tools used by the integrations: `sqlmap`, `commix`, `nmap`, `ffuf`, `wafw00f`, `metasploit-framework`, and optionally `dalfox` and `interactsh-client`.

### Practise safely

Start the bundled CSRF labs and scan them from the menu (**2 → 6**):

```bash
pip install flask
flask --app csrf_test_labs/csrf_labs run -p 5055
```

Then enter `http://127.0.0.1:5055/lab2/change_email` as the target.

### Configuration

- **PostgreSQL** (optional): `DB_HOST`, `DB_DATABASE`, `DB_USER`, `DB_PASSWORD`, `DB_PORT`. Without a database, results still go to the CSV datasets.
- **Out-of-band testing**: `INTERACTSH_SERVER` to use your own Interactsh server. If registration fails, out-of-band checks are skipped.

### Privacy

On start-up, the tool syncs payload files from a Hugging Face proxy (`Logic/hf_integration.py`), and scan datasets are queued for upload to the same proxy. Review that module before scanning anything sensitive, and keep client data out of the shared datasets.

## Project status

- Several helper scripts in `Logic/Recon/script/` are empty placeholders (for example `run_database.sh`, `run_sqlmap.sh`, `run_commix.sh`), so the integrations that call them do nothing yet. The database "start" menu option and the Commix step are examples.
- The **HTML report** generator (`Logic/Report/html_report.py`) exists but isn't called by the scan flow yet.
- The full scan always enables out-of-band testing; there's no prompt to turn it off.

## Project structure

```text
SMART-HUNTER/
├── main.py                      # Entry point (opens the menu)
├── UI/                          # Menu and scan launchers: FullScan, Multi_Scan, per-vulnerability scans, machine.py
├── Logic/
│   ├── Recon/                   # Crawling, discovery, framework and WAF detection, ML prediction
│   ├── vulnerability_scan/      # sqli/, xss/, rce/, csrf/, idor/, xxe/, ssrf/, pathScanner/
│   ├── NLP/                     # HTTP trace builder, Qwen header analyser
│   ├── Report/                  # HTML report generator
│   └── hf_integration.py        # Asset sync and dataset upload
├── Data/
│   ├── Machine_Learning/        # Model training (Ai_model.py)
│   ├── Datasets/                # Training and evaluation datasets
│   ├── Payloads/                # Payload dictionaries
│   └── Queries/                 # Database queries
├── csrf_test_labs/              # Practice targets
└── assets/showcase/             # Screenshots, videos and cover for this README
```

## Disclaimer

SMART-HUNTER is for ethical hacking, security research and authorised penetration testing only. Don't use it against targets, networks or applications without the owner's prior, explicit permission. The authors and contributors are not responsible for misuse, damage or legal consequences.

---

<div align="center"><i>Built by awad99 and datawithakram</i></div>
