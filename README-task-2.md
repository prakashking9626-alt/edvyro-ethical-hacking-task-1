# Task 2 — Local Reconnaissance and Attack Surface Map

**Intern:** Prakash R  
**Candidate ID:** EDV-DEC26TODEC26-1182  
**Target (Part A):** `http://127.0.0.1:4871` (`vidyanta-notice-board` v0.4.0, Express `^5.1.0`, Pack 2026.12)  
**Date:** 23 December 2026  

## Scope & Safety
- All Part A commands targeted **only** `127.0.0.1:4871` after confirming isolation (`evidence/recon-001-isolation.txt`, 23 Dec 2026 04:01:56 UTC).
- Real LAN/IPv6 addresses are replaced with `[REDACTED-IPV6]` / `[REDACTED-LAN-IP]`.
- Session cookie value is redacted to first/last 4 characters (`session=cm9o...E%3D`). Lab password is redacted as `[LAB-PASSWORD]`.
- Part B analyzes the provided offline XML scan of fictional **VidyaLab** only; out-of-range host `192.0.2.20` (`exam-srv.vidyalab.example`) is excluded and reported as a scope violation.

## Files Included
| File | Description |
|---|---|
| `recon-workbook.xlsx` | Complete workbook: Command log (10), Services (2), Routes and inputs (16), Headers & cookies (11), Hypotheses (15), Lab network (33 rows, 2 excluded), Summary |
| `recon-summary.pdf` | 3-page report with scope check, counts, embedded attack-surface map, top hypotheses, black-box vs source comparison, and VidyaLab scan analysis |
| `attack-surface.png` / `.svg` | Color-coded attack-surface diagram showing entry points, data stores, and hypothesis IDs (`H-01`–`H-15`) |
| `services.csv` | Parsed VidyaLab scan output generated via `scripts/parse_scan.py` |
| `evidence/recon-001-isolation.txt` | Redacted isolation check output (23 Dec 2026) |
| `evidence/recon-002-headers-home.txt` | `curl.exe -sI http://127.0.0.1:4871/` headers |
| `evidence/recon-003-nmap-4871.txt` | `nmap -sV -p 4871 127.0.0.1` output |
| `evidence/recon-004-headers-errors-file.txt` | `404` and `/files` header outputs |
| `evidence/recon-005-login-cookie.txt` | `POST /login` response headers (cookie & password redacted) |
