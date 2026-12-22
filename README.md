# edvyro-ethical-hacking-task-1
# EdVyro Ethical Hacking Lab — Legal Scope and Isolated Lab

**Intern:** Prakash R  
**Candidate ID:** EDV-DEC26TODEC26-1182  
**Domain:** Ethical Hacking (EdVyro Virtual Internship)  
**Period:** 16 Dec 2026 – 23 Dec 2026  

## 1. Lab Option Chosen
- **Option A:** EdVyro built-in practice target (`vidyanta-notice-board` v0.4.0, Pack 2026.12) running locally on Node.js (`v24.21.0`).
- Bound strictly to loopback (`http://127.0.0.1:4871`). No Docker port forwarding or VM bridged/NAT networks are used.

## 2. How to Start & Verify the Lab
- Inside `practice-target/`: run `npm install`, `npm test` (10 smoke tests), and `npm start` (starts on `http://localhost:4871`).
- In a second terminal while the server is running: run `node scripts/check-isolation.js 4871`, `netstat -ano | findstr :4871`, and `Get-NetFirewallProfile | Select Name,Enabled`.
- Baseline snapshot (already created): `node scripts/baseline.js save practice-target` and `node scripts/baseline.js verify practice-target`.

## 3. Verification Summary (22 December 2026)
- **Smoke Tests (`npm test`):** 10 / 10 passed (`0` failed, `1558.15 ms`).
- **Baseline Snapshot (`baseline.json`):** 17 SHA-256 file fingerprints saved for `practice-target/`.
- **I-01 (`netstat`):** `TCP 127.0.0.1:4871  0.0.0.0:0  LISTENING  26700` (loopback only, not `0.0.0.0`).
- **I-02 (`check-isolation.js 4871`):** All 4 checks passed (`127.0.0.1:4871` answers; Wi-Fi IPv4 and IPv6 addresses do not).
- **I-03 (Phone test):** Failed to load (`Loading error`), confirming the target is unreachable from other devices on the same network.
- **I-04, I-05, I-08:** N/A (Option A local Node.js lab; no Docker, VM, or proxy used).
- **I-06 (Host firewall):** Windows Defender Firewall enabled (`True`) for Domain, Private, and Public profiles.
- **I-07 (Browser profile):** Dedicated `"Lab"` browser profile (no sync, no saved passwords, no extensions) — mark **Pass** in `lab-record.xlsx` once created.
- **I-09–I-11:** Fictional data only, baseline saved, and signed Rules of Engagement PDF included.

## 4. Files Included
| File | Description |
|---|---|
| `Rules of Engagement - Prakash R.pdf` | Signed and dated Rules of Engagement (2 pages) |
| `lab-topology.png` | Network topology diagram showing the isolated loopback boundary |
| `lab-record.xlsx` | EdVyro workbook (`Start here`, `Lab inventory`, `Isolation checks`, `Session log`, `Summary`) |
| `baseline.json` | SHA-256 baseline snapshot of `practice-target/` (17 files) |
| `evidence/isolation-check.txt` | Output of `node scripts/check-isolation.js 4871` (LAN IPv4 & IPv6 redacted) |
| `evidence/listening-ports.txt` | Output of `netstat -ano | findstr :4871` |
| `evidence/firewall-status.txt` | Output of `Get-NetFirewallProfile | Select Name,Enabled` |
| `evidence/phone-test.png.jpg` (or `.jpeg`) | Phone browser screenshot failing to load port `4871` |
| `README.md` | Lab overview, start instructions, verification summary, and file index |

## 5. Privacy & Scope Check
- No real names other than the Tester/Owner (`Prakash R`).
- No real passwords, tokens, or personal data.
- No unredacted LAN or public IP addresses; only `127.0.0.1:4871` is listed.
- 
