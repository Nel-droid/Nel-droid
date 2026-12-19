<div align="center">

# <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=40&pause=1000&color=FF0000&center=true&vCenter=true&width=700&lines=Web+Developer;Offensive+Security+Specialist;Penetration+Tester" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eldor-nabijonov-6714852b7/)
[![Telegram](https://img.shields.io/badge/Telegram-@ne__th__y__ch-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ne_th_y_ch)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ne_th_y_ch)
[![Website](https://img.shields.io/badge/cdi--practice.uz-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://cdi-practice.uz)
![Profile Views](https://komarev.com/ghpvc/?username=Nel-droid&style=for-the-badge&color=red&label=PROFILE+VIEWS)

<!--TIME:START-->🕒 Local time (Tashkent): Saturday, 19 Dec 2026 — 13:34 +05<!--TIME:END-->

</div>

---

### About

I build web applications — see [cdi-practice.uz](https://cdi-practice.uz) — and test other people's for a living. Published security researcher — I find vulnerabilities, weaponize a PoC to prove they're real, and disclose responsibly. No bug counts until it's reproduced.

---

### Published CVEs

| CVE | Product | Class | Severity | PoC |
|---|---|---|---|---|
| [CVE-2026-105835](https://www.cve.org/CVERecord?id=CVE-2026-105835) | Planka | Insufficient Rate Limiting (CWE-307) — TOTP brute-force bypasses MFA within 10-min token window | 9.1 Critical | [record](https://www.cve.org/CVERecord?id=CVE-2026-105835) |
| [CVE-2026-71206](https://www.cve.org/CVERecord?id=CVE-2026-71206) | Shiori | Insufficient Session Expiration (CWE-613) — stale JWT privilege after account deletion/demotion | 8.3 High | [write-up](https://github.com/Nel-droid/CVE-2026-71206-PoC) |
| [CVE-2026-106056](https://www.cve.org/CVERecord?id=CVE-2026-106056) | Rundeck | OS Command Injection (CWE-78) — `CLIUtils.quoteWindowsCMDArg()` fails to sanitize job options on Windows nodes | 7.7 High | [record](https://www.cve.org/CVERecord?id=CVE-2026-106056) |
| [CVE-2026-105834](https://www.cve.org/CVERecord?id=CVE-2026-105834) | Rundeck | Path Traversal (CWE-22) — `resources.source.N.config.file` allows reading arbitrary server files | 7.1 High | [record](https://www.cve.org/CVERecord?id=CVE-2026-105834) |
| [CVE-2026-73529](https://www.cve.org/CVERecord?id=CVE-2026-73529) | Plainpad | Missing Rate Limiting (CWE-307) — unlimited `/v1/sessions` login brute-force | 6.9 Medium | [record](https://www.cve.org/CVERecord?id=CVE-2026-73529) |
| [CVE-2026-72585](https://www.cve.org/CVERecord?id=CVE-2026-72585) | Grafana | Improper Access Control (CWE-284) — Editor role deletes protected contact points (bypass of CVE-2026-21724 fix) | 6.5 Medium | [write-up](https://github.com/Nel-droid/CVE-2026-72585-PoC) |
| [CVE-2026-71205](https://www.cve.org/CVERecord?id=CVE-2026-71205) | changedetection.io | Missing Rate Limiting (CWE-307) — unlimited `/login` brute-force | 6.5 Medium | [write-up](https://github.com/Nel-droid/CVE-2026-71205-PoC) |
| [CVE-2026-71204](https://www.cve.org/CVERecord?id=CVE-2026-71204) | changedetection.io | Improper Access Control (CWE-284) — blind-merge settings mass-assignment | 6.2 Medium | [write-up](https://github.com/Nel-droid/CVE-2026-71204-PoC) |
| [CVE-2026-73525](https://www.cve.org/CVERecord?id=CVE-2026-73525) | Hi.Events | Formula Injection (CWE-1236) — unauthenticated CSV/spreadsheet formula injection in organizer exports (< 1.11.1-beta) | 6.1 Medium | [record](https://www.cve.org/CVERecord?id=CVE-2026-73525) |
| [CVE-2026-71203](https://www.cve.org/CVERecord?id=CVE-2026-71203) | changedetection.io | Missing Authentication (CWE-306) — unauthenticated OpenAPI schema disclosure | 5.3 Medium | [write-up](https://github.com/Nel-droid/CVE-2026-71203-PoC) |
| [CVE-2026-73528](https://www.cve.org/CVERecord?id=CVE-2026-73528) | BookLore | Missing Authorization (CWE-862) — 6 `bookId`-keyed endpoints omit `@CheckBookAccess` (≤ 2.4.0) | 4.3 Medium | [record](https://www.cve.org/CVERecord?id=CVE-2026-73528) |

*CNA: Turan Security · full record: [cve.org search](https://www.cve.org/CVERecord/SearchResults?query=Eldor+Nabijonov)*

---

### Independent Security Assessments

Authorized black-box engagements. Reports delivered with CVSS 3.1 scoring, CWE/OWASP mapping, attack-chain analysis, and prioritized remediation.

| Engagement | Date | Findings | Headline issue |
|---|---|---|---|
| Civic Government Platform (UZ) | Sep 2026 | 16 | Unauthenticated DB-write endpoint → stored XSS, full back-end source disclosure, wildcard CORS |
| Private University App Server (UZ) | Sep 2026 | multiple | EOL Apache/OpenSSL stack, Cross-Site Tracing via enabled TRACE, deprecated TLS 1.0/1.1 |
| Private Healthcare Platform (UZ) | Nov 2026 | 5 | Static API bearer token hardcoded in public JS → full CMS read access to any visitor |

---

### Certifications

[![CRTA](https://img.shields.io/badge/CRTA-CyberWarFare%20Labs-red?style=flat-square)](https://cyberwarfare.live/)
[![WEB-RTA](https://img.shields.io/badge/WEB--RTA-CyberWarFare%20Labs-red?style=flat-square)](https://cyberwarfare.live/)
[![C3SA](https://img.shields.io/badge/C3SA-CyberWarFare%20Labs-red?style=flat-square)](https://cyberwarfare.live/)
[![CSF](https://img.shields.io/badge/CSF-CyberWarFare%20Labs-red?style=flat-square)](https://cyberwarfare.live/)
[![ISC2 CC](https://img.shields.io/badge/ISC2-Certified%20in%20Cybersecurity-0066CC?style=flat-square)](https://www.isc2.org/certifications/cc)
[![Fortinet NSE 4](https://img.shields.io/badge/Fortinet-NSE%204-ee2e24?style=flat-square)](https://training.fortinet.com/)
[![Fortinet NSE 1-3](https://img.shields.io/badge/Fortinet-NSE%201%E2%80%933-ee2e24?style=flat-square)](https://training.fortinet.com/)
[![RED-0](https://img.shields.io/badge/RED--0-Haad%20Training-black?style=flat-square)](https://haad.uz/)
[![HPTC](https://img.shields.io/badge/HPTC-RED--1-black?style=flat-square)](https://haad.uz/)

---

### Hack The Box — [E1dorb3k](https://app.hackthebox.com/profile/overview) (Master)

- **Mini Pro Labs:** Puppet, Mythical
- **Fortresses:** Jet, Akerva, AWS
- **CTF:** DEADFACE 2026 — Operation Kingmaker (Cyber Hacktics), Oct 2026

---

### Stack

**Offensive Security** · Burp Suite · ffuf · sqlmap · Nmap · Metasploit · BloodHound · NetExec · Kali Linux
**Testing scope** · Web App · Network · API · Access Control · Auth & Session · Active Directory · Cloud · OSINT
**Code** · Python · Bash · JavaScript · React · Supabase · Vercel

---

### Current Work

- Independent security research & coordinated disclosure (via [VulnCheck](https://vulncheck.com) and [TuranSec](https://turansec.com))
- Authorized penetration testing engagements
- Building [cdi-practice.uz](https://cdi-practice.uz) — computer-delivered IELTS practice platform (React + Supabase RLS + JWT)

---

### Education

**Webster University Tashkent** — B.S. Computer Science, Cybersecurity focus · *Fall 2023 – May 2028 (expected)*
**Haad Cybersecurity Training Center** — 10-month intensive penetration testing program · *2025 – Aug 2026*

---

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com/?user=Nel-droid&theme=dark&hide_border=true&background=0D1117&ring=FF0000&fire=FF0000&currStreakLabel=FF0000)](https://git.io/streak-stats)

</div>
