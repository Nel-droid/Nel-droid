<div align="center">

# <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=40&pause=1000&color=FF0000&center=true&vCenter=true&width=700&lines=Web+Developer;Offensive+Security+Specialist;Penetration+Tester" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eldor-nabijonov-6714852b7/)
[![Telegram](https://img.shields.io/badge/Telegram-@ne__th__y__ch-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/ne_th_y_ch)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/ne_th_y_ch)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF0000?style=for-the-badge&logo=githubpages&logoColor=white)](https://nel-droid.github.io/Resume/)
[![Website](https://img.shields.io/badge/cdi--practice.uz-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://cdi-practice.uz)
![Profile Views](https://komarev.com/ghpvc/?username=Nel-droid&style=for-the-badge&color=red&label=PROFILE+VIEWS)

📍 Tashkent, Uzbekistan · UTC+5

</div>

---

### About

I ship web apps ([cdi-practice.uz](https://cdi-practice.uz)) and break them for a living. I find vulnerabilities, weaponize a PoC to prove they're real, and disclose responsibly. No bug counts until it's reproduced.

This page is where I keep track of what I've shipped and what I've found.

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

*Disclosed through [VulnCheck](https://vulncheck.com) (primary) and [Turan Security](https://turansec.com) · full record: [cve.org search](https://www.cve.org/CVERecord/SearchResults?query=Eldor+Nabijonov)*

---

### Authorized engagements

A few of the black-box assessments I've run against real systems. Reports stay confidential; headlines only.

- **Civic government platform (UZ)** — 16 findings. Unauthenticated DB-write endpoint, stored XSS, full back-end source disclosure, wildcard CORS.
- **Private healthcare platform (UZ)** — 5 findings. Static API bearer token hardcoded in public JS, granting read access to the CMS from any visitor.
- **University app server (UZ)** — EOL Apache/OpenSSL stack, Cross-Site Tracing via enabled `TRACE`, deprecated TLS 1.0/1.1.

---

### Lab work

[E1dorb3k](https://app.hackthebox.com/profile/overview) on Hack The Box — **Master** rank.

- Pro Labs: Puppet, Mythical
- Fortresses: Jet, Akerva, AWS, Faraday, Context
- CTF: DEADFACE 2026 (Operation Kingmaker, Cyber Hacktics)

---

### Stack

**Offense** · Burp Suite · ffuf · sqlmap · Nmap · Metasploit · BloodHound · NetExec · Kali
**Scope** · Web · Network · API · Access Control · Auth & Session · Active Directory · Cloud · OSINT
**Code** · Python · Bash · JavaScript · React · Supabase · Vercel

---

### Credentials

<sub>
CRTA · WEB-RTA · C3SA · CSF · ISC2 CC · Fortinet NSE 1–4 · RED-0 · HPTC
</sub>

---

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com/?user=Nel-droid&theme=dark&hide_border=true&background=0D1117&ring=FF0000&fire=FF0000&currStreakLabel=FF0000)](https://git.io/streak-stats)

</div>
