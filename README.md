<div align="center">

<!-- ─── typing banner ─── -->
<a href="https://nel-droid.github.io/Resume/">
  <img src="https://readme-typing-svg.demolab.com/?font=Fraunces&size=42&pause=1200&color=E0E0E0&center=true&vCenter=true&width=900&height=72&lines=Eldor+Nabijonov;Offensive+security+researcher;I+find+bugs+that+ship+in+production." alt="Eldor Nabijonov — Offensive security researcher" />
</a>

<br/>

<!-- ─── status row ─── -->
<a href="https://nel-droid.github.io/Resume/#research"><img src="https://img.shields.io/badge/CVEs-Published-D8362A?style=for-the-badge&labelColor=0C0D10" alt="Published CVEs" /></a>
<a href="https://app.hackthebox.com/users/E1dorb3k"><img src="https://img.shields.io/badge/Hack%20The%20Box-Master-9FEF00?style=for-the-badge&labelColor=0C0D10&logo=hackthebox&logoColor=9FEF00" alt="HTB Master" /></a>
<a href="https://www.linkedin.com/in/eldor-nabijonov/"><img src="https://img.shields.io/badge/Now-Cyber%20Security%20Specialist%20%40%20Stonex-E3A62C?style=for-the-badge&labelColor=0C0D10" alt="Now at Stonex" /></a>

<br/><br/>

<!-- ─── socials ─── -->
[![Portfolio](https://img.shields.io/badge/Portfolio-FF0000?style=flat-square&logo=githubpages&logoColor=white&labelColor=0C0D10)](https://nel-droid.github.io/Resume/)
[![Website](https://img.shields.io/badge/cdi--practice.uz-000000?style=flat-square&logo=googlechrome&logoColor=white&labelColor=0C0D10)](https://cdi-practice.uz)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0C0D10)](https://www.linkedin.com/in/eldor-nabijonov/)
[![Telegram](https://img.shields.io/badge/@ne__th__y__ch-2CA5E0?style=flat-square&logo=telegram&logoColor=white&labelColor=0C0D10)](https://t.me/ne_th_y_ch)
[![Mail](https://img.shields.io/badge/eldornabijonov.2005%40gmail.com-D44638?style=flat-square&logo=gmail&logoColor=white&labelColor=0C0D10)](mailto:eldornabijonov.2005@gmail.com)

<sub>📍 Tashkent, Uzbekistan · UTC+5 · open to remote &amp; EU/UK/US relocation</sub>

</div>

---

```
I read unfamiliar codebases, find the bug, build the PoC,
and hand the vendor a fix before I hand anyone the story.
```

I ship web apps ([cdi-practice.uz](https://cdi-practice.uz)) and break other people's for a living.
Pentester · CVE researcher · Red Team &amp; AppSec.
Coordinated disclosure through **VulnCheck** and **Turan Security**.

---

### 🔍 Featured work

<table>
<tr>
<td width="33%" valign="top">

**📑 [Portfolio](https://nel-droid.github.io/Resume/)**

An archival view of every published CVE, authorized assessment and lab engagement — CVSS vectors, CWE tags, and the record each entry links to.

</td>
<td width="33%" valign="top">

**🛰️ [tracehost](https://github.com/Nel-droid/tracehost)**

Lightweight endpoint telemetry: Python agent (keystrokes, clipboard, active window) + Flask dashboard with per-device navigation, alert grouping and a credential-sharing heuristic engine.

</td>
<td width="33%" valign="top">

**🎓 [cdi-practice.uz](https://cdi-practice.uz) · [repo](https://github.com/Nel-droid/CDI-Practice)**

A computer-delivered IELTS practice platform — Cambridge Reading / Listening / Writing under real exam conditions. React · Supabase RLS · JWT.

</td>
</tr>
</table>

---

### 🔬 Published CVEs

<details>
<summary><b>Full table — 11 CVEs across Planka, Shiori, Rundeck, Plainpad, Grafana, changedetection.io, Hi.Events, BookLore</b></summary>

<br/>

| CVE | Product | Class | Severity | PoC |
|---|---|---|---|---|
| [CVE-2026-105835](https://www.cve.org/CVERecord?id=CVE-2026-105835) | Planka | Insufficient Rate Limiting (CWE-307) — TOTP brute-force bypasses MFA within 10-min token window | **9.1 Critical** | [record](https://www.cve.org/CVERecord?id=CVE-2026-105835) |
| [CVE-2026-71206](https://www.cve.org/CVERecord?id=CVE-2026-71206) | Shiori | Insufficient Session Expiration (CWE-613) — stale JWT privilege after account deletion/demotion | **8.3 High** | [PoC](https://github.com/Nel-droid/CVE-2026-71206-PoC) |
| [CVE-2026-106056](https://www.cve.org/CVERecord?id=CVE-2026-106056) | Rundeck | OS Command Injection (CWE-78) — `CLIUtils.quoteWindowsCMDArg()` fails to sanitize job options on Windows nodes | **7.7 High** | [record](https://www.cve.org/CVERecord?id=CVE-2026-106056) |
| [CVE-2026-105834](https://www.cve.org/CVERecord?id=CVE-2026-105834) | Rundeck | Path Traversal (CWE-22) — `resources.source.N.config.file` allows reading arbitrary server files | **7.1 High** | [record](https://www.cve.org/CVERecord?id=CVE-2026-105834) |
| [CVE-2026-73529](https://www.cve.org/CVERecord?id=CVE-2026-73529) | Plainpad | Missing Rate Limiting (CWE-307) — unlimited `/v1/sessions` login brute-force | 6.9 Medium | [record](https://www.cve.org/CVERecord?id=CVE-2026-73529) |
| [CVE-2026-72585](https://www.cve.org/CVERecord?id=CVE-2026-72585) | Grafana | Improper Access Control (CWE-284) — Editor role deletes protected contact points (bypass of CVE-2026-21724 fix) | 6.5 Medium | [PoC](https://github.com/Nel-droid/CVE-2026-72585-PoC) |
| [CVE-2026-71205](https://www.cve.org/CVERecord?id=CVE-2026-71205) | changedetection.io | Missing Rate Limiting (CWE-307) — unlimited `/login` brute-force | 6.5 Medium | [PoC](https://github.com/Nel-droid/CVE-2026-71205-PoC) |
| [CVE-2026-71204](https://www.cve.org/CVERecord?id=CVE-2026-71204) | changedetection.io | Improper Access Control (CWE-284) — blind-merge settings mass-assignment | 6.2 Medium | [PoC](https://github.com/Nel-droid/CVE-2026-71204-PoC) |
| [CVE-2026-73525](https://www.cve.org/CVERecord?id=CVE-2026-73525) | Hi.Events | Formula Injection (CWE-1236) — unauthenticated CSV/spreadsheet formula injection in organizer exports (< 1.11.1-beta) | 6.1 Medium | [record](https://www.cve.org/CVERecord?id=CVE-2026-73525) |
| [CVE-2026-71203](https://www.cve.org/CVERecord?id=CVE-2026-71203) | changedetection.io | Missing Authentication (CWE-306) — unauthenticated OpenAPI schema disclosure | 5.3 Medium | [PoC](https://github.com/Nel-droid/CVE-2026-71203-PoC) |
| [CVE-2026-73528](https://www.cve.org/CVERecord?id=CVE-2026-73528) | BookLore | Missing Authorization (CWE-862) — 6 `bookId`-keyed endpoints omit `@CheckBookAccess` (≤ 2.4.0) | 4.3 Medium | [record](https://www.cve.org/CVERecord?id=CVE-2026-73528) |

<sub>*Full CVE record on [cve.org](https://www.cve.org/CVERecord/SearchResults?query=Eldor+Nabijonov) · disclosure through VulnCheck (primary) and Turan Security.*</sub>

</details>

---

### 🗡️ Authorized engagements

<details>
<summary><b>Three independent black-box assessments — reports stay confidential, headlines only</b></summary>

<br/>

- **Private healthcare platform (UZ)** · Nov 2026 · 5 findings
  Static API bearer token hardcoded in publicly served JavaScript — any visitor gained authenticated read access to the CMS content layer.
- **Civic government platform (UZ)** · Sep 2026 · 16 findings
  Unauthenticated database-write endpoint → stored XSS, full back-end source-code disclosure, wildcard CORS, unauthenticated file access.
- **Private university application server (UZ)** · Sep 2026
  EOL Apache/OpenSSL stack, Cross-Site Tracing via enabled `TRACE`, deprecated TLS 1.0/1.1.

</details>

---

### 🏴‍☠️ Hack The Box — [`E1dorb3k`](https://app.hackthebox.com/users/E1dorb3k) · Master

<table>
<tr>
<td valign="top" width="40%">

**Pro Labs**
`Puppet` · `Mythical`

**Fortresses · 5 completed**
`Jet` · `Akerva` · `AWS` · `Faraday` · `Context`

**CTF**
DEADFACE 2026 · Operation Kingmaker (Cyber Hacktics)

</td>
<td valign="top">

<img src="https://github-readme-stats.vercel.app/api?username=Nel-droid&show_icons=true&theme=dark&title_color=D8362A&icon_color=D8362A&text_color=E8E4DB&bg_color=0C0D10&border_color=2A2D35&hide_border=false&include_all_commits=true" alt="GitHub stats" height="165"/>

</td>
</tr>
</table>

---

### 🧰 Stack

**Offense** · Burp Suite · ffuf · sqlmap · Nmap · Metasploit · BloodHound · NetExec · Kali
**Scope** · Web · Network · API · Access Control · Auth &amp; Session · Active Directory · Cloud · OSINT
**Code** · Python · Bash · JavaScript · React · Supabase · Vercel

---

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com/?user=Nel-droid&theme=dark&hide_border=false&background=0C0D10&border=2A2D35&ring=D8362A&fire=D8362A&currStreakLabel=D8362A&sideLabels=E8E4DB&currStreakNum=E8E4DB&dates=8F8C85&sideNums=E8E4DB)](https://git.io/streak-stats)

<sub>CRTA · WEB-RTA · C3SA · CSF · ISC2 CC · Fortinet NSE 1–4 · HPTC</sub>

<br/>

<sub><i>Open to Penetration Tester, SOC Analyst, AppSec and Security Engineering roles · remote or EU/UK/US relocation.</i></sub>

</div>
