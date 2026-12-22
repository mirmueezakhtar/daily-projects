# daily-projects

Live list: https://mirmueezakhtar.github.io/daily-projects/

Open source tools for security, machine learning, the web and developers. Each project is meant to be a finished tool that solves one real problem, not a demo.

## Security

| Project | What it does | Tech | Status | Live demo |
|---|---|---|---|---|
| [mcp-config-auditor](https://github.com/mirmueezakhtar/mcp-config-auditor) | Audits MCP server configs of AI tools for leaked keys and risky servers | Python | Ready | - |
| [prompt-injection-detector](https://github.com/mirmueezakhtar/prompt-injection-detector) | Flags prompt injection and jailbreak text before it reaches an LLM | Python | Ready | - |
| [ssh-bruteforce-detector](https://github.com/mirmueezakhtar/ssh-bruteforce-detector) | Finds IPs brute-forcing SSH in auth logs, with live watch mode | Python | Ready | - |
| [gh-actions-auditor](https://github.com/mirmueezakhtar/gh-actions-auditor) | Static audit of GitHub Actions workflows for injection and unpinned actions | Python | Ready | - |
| [pii-redactor](https://github.com/mirmueezakhtar/pii-redactor) | Finds and redacts personal data (incl. CNIC, +92 phones) before LLM calls | Python | Ready | - |
| [dep-risk-scanner](https://github.com/mirmueezakhtar/dep-risk-scanner) | Offline supply-chain checks for Python and npm dependency files | Python | Ready | - |
| [phishing-url-detector](https://github.com/mirmueezakhtar/phishing-url-detector) | ML model that scores URLs for phishing and explains why | Python, scikit-learn | Ready | - |
| [email-header-analyzer](https://github.com/mirmueezakhtar/email-header-analyzer) | Reads raw email headers and explains SPF/DKIM/DMARC and spoofing signs | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/email-header-analyzer/) |
| [password-breach-checker](https://github.com/mirmueezakhtar/password-breach-checker) | Password strength estimate and k-anonymity breach check | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/password-breach-checker/) |
| [secret-guard](https://github.com/mirmueezakhtar/secret-guard) | Pre-commit hook that blocks secrets from being committed | Python | Ready | - |
| [pqc-readiness-scanner](https://github.com/mirmueezakhtar/pqc-readiness-scanner) | Finds quantum-vulnerable crypto and builds a CycloneDX CBOM | Python | Ready | - |
| [log-anomaly-detector](https://github.com/mirmueezakhtar/log-anomaly-detector) | Learns normal web/auth log behavior and flags anomalies | Python | Ready | - |
| [sigma-rule-tester](https://github.com/mirmueezakhtar/sigma-rule-tester) | Runs Sigma rules against JSON logs locally, with CI test folders | Python | Ready | - |
| [port-scan-lite](https://github.com/mirmueezakhtar/port-scan-lite) | Async TCP port and service scanner for networks you own | Python | Ready | - |
| [leak-guard](https://github.com/mirmueezakhtar/leak-guard) | Fast single-binary secret scanner for folders and git history | Go | Ready | - |
| [phishing-url-checker](https://github.com/mirmueezakhtar/phishing-url-checker) | Browser extension that warns about lookalike and phishing domains | JavaScript | Ready | - |
| [fim-lite](https://github.com/mirmueezakhtar/fim-lite) | File integrity monitor with signed baselines and Wazuh/ELK output | Python | Ready | - |
| [sshd-config-auditor](https://github.com/mirmueezakhtar/sshd-config-auditor) | CIS-style checks for sshd_config with fix lines | Python | Ready | - |

## AI and ML

| Project | What it does | Tech | Status | Live demo |
|---|---|---|---|---|
| [roman-urdu-sentiment](https://github.com/mirmueezakhtar/roman-urdu-sentiment) | Positive/negative sentiment for Roman Urdu text | Python | Ready | - |
| [pk-scam-sms-detector](https://github.com/mirmueezakhtar/pk-scam-sms-detector) | Detects Pakistani scam SMS in English, Urdu and Roman Urdu | Python, scikit-learn | Ready | - |
| [rag-eval-kit](https://github.com/mirmueezakhtar/rag-eval-kit) | Offline retrieval evaluation: chunking, BM25, recall@k, MRR, nDCG | Python | Ready | - |
| [agent-memory-mcp](https://github.com/mirmueezakhtar/agent-memory-mcp) | MCP server that gives coding agents local persistent memory | Python, SQLite | Ready | - |
| [meeting-minutes-maker](https://github.com/mirmueezakhtar/meeting-minutes-maker) | Turns meeting transcripts into minutes and action items | Python | Ready | - |
| [roman-urdu-transliterator](https://github.com/mirmueezakhtar/roman-urdu-transliterator) | Converts Roman Urdu to Urdu script and back | Python | Ready | - |
| [textrank-summarizer](https://github.com/mirmueezakhtar/textrank-summarizer) | Extractive TextRank summarizer for English and Urdu | Python | Ready | - |
| [headline-classifier](https://github.com/mirmueezakhtar/headline-classifier) | News headline topic classifier, incl. Urdu/Roman Urdu | Python, scikit-learn | Ready | - |
| [resume-jd-matcher](https://github.com/mirmueezakhtar/resume-jd-matcher) | Ranks a folder of resumes against a job description | Python | Ready | - |

## Web apps for everyday use

| Project | What it does | Tech | Status | Live demo |
|---|---|---|---|---|
| [pdf-toolkit-web](https://github.com/mirmueezakhtar/pdf-toolkit-web) | Merge, split, reorder, rotate and compress PDFs in the browser | JavaScript, pdf-lib | Ready | [open](https://mirmueezakhtar.github.io/pdf-toolkit-web/) |
| [resume-ats-checker](https://github.com/mirmueezakhtar/resume-ats-checker) | Checks a resume against a job description, fully offline | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/resume-ats-checker/) |
| [expense-splitter](https://github.com/mirmueezakhtar/expense-splitter) | Splits group expenses over time with minimum settle-up payments | JavaScript, PWA | Ready | [open](https://mirmueezakhtar.github.io/expense-splitter/) |
| [image-compressor-web](https://github.com/mirmueezakhtar/image-compressor-web) | Batch compress, resize and convert images, strips EXIF | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/image-compressor-web/) |
| [invoice-maker](https://github.com/mirmueezakhtar/invoice-maker) | Invoices for freelancers and small shops, PKR and GST | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/invoice-maker/) |
| [qr-toolkit-web](https://github.com/mirmueezakhtar/qr-toolkit-web) | Generate and scan QR codes offline | JavaScript, PWA | Ready | [open](https://mirmueezakhtar.github.io/qr-toolkit-web/) |
| [study-planner](https://github.com/mirmueezakhtar/study-planner) | Spaced-repetition revision timetable around exam dates | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/study-planner/) |
| [habit-tracker-pwa](https://github.com/mirmueezakhtar/habit-tracker-pwa) | Offline habit tracker with streaks and heatmap | JavaScript, PWA | Ready | [open](https://mirmueezakhtar.github.io/habit-tracker-pwa/) |
| [POS-SYSTEM](https://github.com/mirmueezakhtar/POS-SYSTEM) | Offline point-of-sale for small shops with receipts and inventory | JavaScript, PWA | Ready | [open](https://mirmueezakhtar.github.io/POS-SYSTEM/) |
| [study-pomodoro](https://github.com/mirmueezakhtar/study-pomodoro) | Pomodoro timer with per-subject stats | JavaScript, PWA | Ready | [open](https://mirmueezakhtar.github.io/study-pomodoro/) |
| [bill-splitter](https://github.com/mirmueezakhtar/bill-splitter) | Splits one restaurant bill item by item | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/bill-splitter/) |
| [cgpa-planner](https://github.com/mirmueezakhtar/cgpa-planner) | GPA/CGPA calculator with HEC scale and target planning | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/cgpa-planner/) |
| [pk-sms-scam-detector](https://github.com/mirmueezakhtar/pk-sms-scam-detector) | Paste an SMS, get a scam score and advice in English and Urdu | JavaScript, Python | Ready | [open](https://mirmueezakhtar.github.io/pk-sms-scam-detector/) |

## Developer tools

| Project | What it does | Tech | Status | Live demo |
|---|---|---|---|---|
| [skill-linter](https://github.com/mirmueezakhtar/skill-linter) | Lints Agent Skills and AGENTS.md / CLAUDE.md files | TypeScript | Ready | - |
| [context-pack](https://github.com/mirmueezakhtar/context-pack) | Shows what eats an AI context window and builds a context pack | Python | Ready | - |
| [diff-risk](https://github.com/mirmueezakhtar/diff-risk) | Scores a git diff or PR for review risk | Python | Ready | - |
| [json-yaml-toolkit](https://github.com/mirmueezakhtar/json-yaml-toolkit) | Format, convert, query and diff JSON/YAML/TOML/CSV | JavaScript | Ready | [open](https://mirmueezakhtar.github.io/json-yaml-toolkit/) |
| [agent-run-viewer](https://github.com/mirmueezakhtar/agent-run-viewer) | Opens AI agent session logs as a searchable timeline | TypeScript | Ready | [open](https://mirmueezakhtar.github.io/agent-run-viewer/) |
| [llm-cost-tracker](https://github.com/mirmueezakhtar/llm-cost-tracker) | Local proxy that logs LLM tokens, latency and cost | Python, SQLite | Ready | - |
| [local-llm-bench](https://github.com/mirmueezakhtar/local-llm-bench) | Benchmarks local LLM servers: TTFT, tokens/sec, latency | Python | Ready | - |
| [api-mock-server](https://github.com/mirmueezakhtar/api-mock-server) | Serves a mock API from an OpenAPI 3 spec | Python | Ready | - |
| [uptime-monitor-lite](https://github.com/mirmueezakhtar/uptime-monitor-lite) | Self-hosted uptime monitor with a static status page | Python | Ready | - |
| [doc2md](https://github.com/mirmueezakhtar/doc2md) | Converts PDF, DOCX, HTML and PPTX into clean Markdown | Python | Ready | - |
| [dupe-finder](https://github.com/mirmueezakhtar/dupe-finder) | Finds duplicate files safely, with hardlink and image modes | Python | Ready | - |
| [notes-to-flashcards](https://github.com/mirmueezakhtar/notes-to-flashcards) | Turns markdown notes into Anki and Quizlet cards | Python | Ready | - |
| [timetable-solver](https://github.com/mirmueezakhtar/timetable-solver) | Builds clash-free university timetables with constraints | Python | Ready | [open](https://mirmueezakhtar.github.io/timetable-solver/) |

## Status

53 of 53 ready. "Ready" means the project has a 1.0.0 release in its CHANGELOG, tests and CI.

## License

Each project has its own license (mostly MIT). This index is MIT too.
