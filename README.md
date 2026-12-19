# DB-security-analyzer
Audit database security configurations (MSSQL, PostgreSQL, MySQL/MariaDB) via CLI and web UI with compliance reports.
# Database Security Configuration Analyzer

Cross-platform tool to assess **Microsoft SQL Server**, **PostgreSQL**, and **MySQL/MariaDB** security configurations against declarative baselines.

## Features
- Six security domains: versions, password policy, privileges, public access, encryption, audit logging
- Scan modes: localhost audit, network probe, full audit, offline demo fixtures
- CLI + Web dashboard (posture score, drift, severity, history)
- Reports: JSON, SARIF, Markdown, HTML, PDF
- Developed by **Faisal Rehman**

## Quick start
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -e ".[web,dev]"
python -m uvicorn db_sec_analyzer.web:create_app --factory --host 127.0.0.1 --port 8081
