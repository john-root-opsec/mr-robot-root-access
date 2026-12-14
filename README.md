<!-- MR. ROBOT / ROOT ACCESS — README VISUAL SYSTEM -->

<div align="center">

  <img src="https://img.shields.io/badge/MR.ROBOT-ROOT_ACCESS-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="MR. ROBOT — ROOT ACCESS">

  <div align="center">

  <img src="https://img.shields.io/badge/AUTHORIZED_CTF_%C2%B7_PENETRATION_TESTING_%C2%B7_LINUX_PRIVILEGE_ESCALATION-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="AUTHORIZED CTF · PENETRATION TESTING · LINUX PRIVILEGE ESCALATION">
  

</div>

  <p>
    <img src="https://img.shields.io/badge/TRYHACKME-MR_ROBOT_CTF-B5121B?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe">
    <img src="https://img.shields.io/badge/KALI_LINUX-ATTACK_PLATFORM-171717?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux">
    <img src="https://img.shields.io/badge/STATUS-COMPLETED-167C3A?style=for-the-badge" alt="Completed">
    <img src="https://img.shields.io/badge/SCOPE-AUTHORIZED_LAB-333333?style=for-the-badge" alt="Authorized lab">
  </p>

  <p>
    <a href="#01-overview">01 OVERVIEW</a> ·
    <a href="#02-objectives">02 OBJECTIVES</a> ·
    <a href="#03-lab-environment">03 LAB</a> ·
    <a href="#04-toolkit">04 TOOLKIT</a> ·
    <a href="#05-methodology">05 METHODOLOGY</a> ·
    <a href="#06-evidence">06 EVIDENCE</a> ·
    <a href="#07-results">07 RESULTS</a>
  </p>

</div>

---

<div align="center">

  <sub>FIELD DOCUMENT // 001 &nbsp;·&nbsp; SECURITY RESEARCH &nbsp;·&nbsp; TRYHACKME</sub>

  <a id="overview"></a>

<div align="center">

  <img src="https://img.shields.io/badge/01_%2F_OPERATOR_OVERVIEW-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="01 / OPERATOR OVERVIEW">
  

</div>

</div>

This repository documents my hands-on completion of the **Mr. Robot CTF** room on TryHackMe. It records the methodology, tools, observations, and supporting evidence from an authorized, intentionally vulnerable lab environment.

The exercise followed a practical progression through network reconnaissance, web enumeration, WordPress assessment, HTTP traffic inspection, initial shell access, Linux enumeration, password-hash auditing, and privilege escalation.

> **SCOPE / AUTHORIZATION**  
> All testing documented here was performed against the designated TryHackMe lab machine. No public production system was targeted. Target IP addresses and VPN details are omitted because they are temporary lab information.

<div align="center">

  <a id="operation-brief"></a>

<div align="center">

  <img src="https://img.shields.io/badge/02_%2F_OPERATION_BRIEF-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="02 / OPERATION BRIEF">
  

</div>

</div>

| FIELD | DETAILS |
|:---|:---|
| **Exercise** | Mr. Robot CTF |
| **Platform** | TryHackMe |
| **Attacker environment** | Kali Linux |
| **Target environment** | Ephemeral TryHackMe lab machine |
| **Assessment type** | Network and web enumeration, Linux post-exploitation |
| **Final objective** | Retrieve the three CTF keys and complete the room |
| **Outcome** | Completed — root-level access obtained in the lab |

<div align="center">

  <img src="https://img.shields.io/badge/▸-Mission_objectives-202020?style=flat-square&labelColor=8B111B&color=202020" alt="Mission objectives">

</div>

### Mission objectives

- [x] Identify the target and enumerate exposed services.
- [x] Discover web resources and application entry points.
- [x] Inspect HTTP requests and responses with Burp Suite.
- [x] Enumerate the WordPress installation with WPScan.
- [x] Establish and inspect an initial shell session.
- [x] Review Linux users, permissions, hashes, and binaries.
- [x] Identify and validate a privilege-escalation path.
- [x] Retrieve the three CTF keys and complete the room.

---

<div align="center">

  <a id="attack-surface"></a>

<div align="center">

  <img src="https://img.shields.io/badge/03_%2F_TOOLING_%26amp%3B_ATTACK_SURFACE-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="03 / TOOLING &amp; ATTACK SURFACE">
  

</div>
  <sub>TOOLS WERE USED AS PARTS OF A SEQUENTIAL LAB WORKFLOW</sub>

</div>

| TOOL | FUNCTION IN THIS EXERCISE |
|:---|:---|
| **OpenVPN** | Connection to the TryHackMe lab network |
| **Nmap** | Host and service enumeration |
| **Gobuster** | Web directory and resource discovery |
| **Burp Suite Community** | HTTP request/response inspection |
| **WPScan** | WordPress enumeration |
| **Hydra** | Authentication testing within the lab |
| **Netcat** | Shell connection handling |
| **John the Ripper** | Password-hash auditing |
| **Linux CLI** | System enumeration and privilege analysis |

<div align="center">

  <img src="https://img.shields.io/badge/▸-Workflow_map-202020?style=flat-square&labelColor=8B111B&color=202020" alt="Workflow map">

</div>

### Workflow map

<div align="center">

  <table>
    <tr>
      <td align="center"><strong>01</strong><br>RECON</td>
      <td align="center">➜</td>
      <td align="center"><strong>02</strong><br>WEB ENUM</td>
      <td align="center">➜</td>
      <td align="center"><strong>03</strong><br>HTTP ANALYSIS</td>
    </tr>
    <tr>
      <td align="center"><strong>04</strong><br>WORDPRESS</td>
      <td align="center">➜</td>
      <td align="center"><strong>05</strong><br>INITIAL SHELL</td>
      <td align="center">➜</td>
      <td align="center"><strong>06</strong><br>LINUX ENUM</td>
    </tr>
    <tr>
      <td align="center"><strong>07</strong><br>HASH AUDIT</td>
      <td align="center">➜</td>
      <td align="center"><strong>08</strong><br>PRIVILEGE ESCALATION</td>
      <td align="center">➜</td>
      <td align="center"><strong>09</strong><br>CTF COMPLETE</td>
    </tr>
  </table>

</div>

---

<div align="center">

  <a id="methodology"></a>

<div align="center">

  <img src="https://img.shields.io/badge/04_%2F_TECHNICAL_METHODOLOGY-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="04 / TECHNICAL METHODOLOGY">
  

</div>
  <sub>RECONNAISSANCE → ENUMERATION → ACCESS → PRIVILEGE ANALYSIS</sub>

</div>

<div align="center">

  <img src="https://img.shields.io/badge/▸-01_%E2%80%94_Network_reconnaissance-202020?style=flat-square&labelColor=8B111B&color=202020" alt="01 — Network reconnaissance">

</div>

### 01 — Network reconnaissance

**Objective:** Confirm connectivity and identify exposed services.

**Tooling:** OpenVPN, ping, Nmap.

Connected to the TryHackMe network and confirmed reachability of the lab target. Nmap identified accessible SSH and HTTP(S) services in the observed scan. The results guided the subsequent enumeration.

<div align="center">

  <img src="https://img.shields.io/badge/▸-02_%E2%80%94_Web_enumeration-202020?style=flat-square&labelColor=8B111B&color=202020" alt="02 — Web enumeration">

</div>

### 02 — Web enumeration

**Objective:** Identify accessible paths and application entry points.

**Tooling:** Gobuster.

Directory discovery identified WordPress-related paths and other web resources. Findings were treated as leads for manual validation, not as vulnerabilities by themselves.

<div align="center">

  <img src="https://img.shields.io/badge/▸-03_%E2%80%94_HTTP_traffic_inspection-202020?style=flat-square&labelColor=8B111B&color=202020" alt="03 — HTTP traffic inspection">

</div>

### 03 — HTTP traffic inspection

**Objective:** Understand the login request and corresponding server response.

**Tooling:** Burp Suite Community.

The browser's HTTP traffic was inspected through Burp Suite. The captured history included a POST request to `/wp-login.php`, its submitted parameters, and the HTTP response.

**Technical note:** This demonstrates HTTP interception and inspection. It is not presented as proof that Burp Suite itself exploited the application.

<div align="center">

  <img src="https://img.shields.io/badge/▸-04_%E2%80%94_WordPress_assessment-202020?style=flat-square&labelColor=8B111B&color=202020" alt="04 — WordPress assessment">

</div>

### 04 — WordPress assessment

**Objective:** Collect security-relevant information about the WordPress application.

**Tooling:** WPScan.

WPScan was used to enumerate the installation and review information exposed by the application. Authentication testing was conducted within the authorized CTF scope.

<div align="center">

  <img src="https://img.shields.io/badge/▸-05_%E2%80%94_Initial_shell_access-202020?style=flat-square&labelColor=8B111B&color=202020" alt="05 — Initial shell access">

</div>

### 05 — Initial shell access

**Objective:** Establish the initial system context.

**Tooling:** Netcat and Linux command-line utilities.

A shell session was established with the lab host. Basic system-identification commands were used to inspect the session context. The initial shell operated with restricted privileges.

<div align="center">

  <img src="https://img.shields.io/badge/▸-06_%E2%80%94_Linux_enumeration-202020?style=flat-square&labelColor=8B111B&color=202020" alt="06 — Linux enumeration">

</div>

### 06 — Linux enumeration

**Objective:** Understand local users, permissions, files, and privilege boundaries.

Reviewed local users, home directories, file permissions, password-hash material, and available executables to identify potential privilege boundaries.

<div align="center">

  <img src="https://img.shields.io/badge/▸-07_%E2%80%94_Password-hash_auditing-202020?style=flat-square&labelColor=8B111B&color=202020" alt="07 — Password-hash auditing">

</div>

### 07 — Password-hash auditing

**Objective:** Audit recovered hash material as part of the CTF workflow.

**Tooling:** John the Ripper.

John the Ripper was used to test the recovered hash against candidate material. Sensitive credentials and reusable secrets are intentionally excluded from this repository.

<div align="center">

  <img src="https://img.shields.io/badge/▸-08_%E2%80%94_Privilege_escalation-202020?style=flat-square&labelColor=8B111B&color=202020" alt="08 — Privilege escalation">

</div>

### 08 — Privilege escalation

**Objective:** Identify and validate a path from the restricted account to root.

**Finding:** An Nmap binary with SUID permissions.

Enumeration revealed an Nmap executable with SUID permissions. Its interactive functionality was investigated and provided the privilege-escalation path used to obtain root-level access in the intentionally vulnerable machine.

<div align="center">

  <img src="https://img.shields.io/badge/▸-09_%E2%80%94_CTF_completion-202020?style=flat-square&labelColor=8B111B&color=202020" alt="09 — CTF completion">

</div>

### 09 — CTF completion

The three keys were retrieved and submitted to TryHackMe. The room accepted the keys and the exercise was completed.

---

<div align="center">

  <a id="evidence"></a>

<div align="center">

  <img src="https://img.shields.io/badge/05_%2F_EVIDENCE_ARCHIVE-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="05 / EVIDENCE ARCHIVE">
  

</div>
  <sub>SCREENSHOT INDEX · STAGE-BY-STAGE DOCUMENTATION</sub>

</div>

Screenshots are organized in the `evidence/` directory. The index below maps each evidence file to its corresponding stage.

| FILE | DOCUMENTED STAGE |
|:---|:---|
| `01-vpn-connection.png` | OpenVPN connection to the TryHackMe lab |
| `02-target-reachability.png` | Target reachability check |
| `03-nmap-enumeration.png` | Nmap service enumeration |
| `04-gobuster-enumeration.png` | Web directory discovery |
| `05-burp-http-history.png` | Burp Suite HTTP history |
| `06-wpscan-enumeration.png` | WPScan WordPress findings |
| `07-initial-shell.png` | Initial shell session |
| `08-linux-enumeration.png` | Linux user and permission enumeration |
| `09-hash-auditing.png` | John the Ripper hash-audit process |
| `10-suid-discovery.png` | SUID binary discovery |
| `11-root-access.png` | Root-level access in the lab |
| `12-tryhackme-completion.png` | TryHackMe completion evidence |

See **[evidence/README.md](./evidence/README.md)** for the evidence index and publication notes.

See **[docs/methodology.md](./docs/methodology.md)** for the expanded technical walkthrough.

---

<div align="center">

  <div align="center">

  <img src="https://img.shields.io/badge/06_%2F_KEY_TECHNICAL_TAKEAWAYS-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="06 / KEY TECHNICAL TAKEAWAYS">
  

</div>

</div>

| DOMAIN | PRACTICAL EXPERIENCE |
|:---|:---|
| Network reconnaissance | Connectivity validation and service enumeration |
| Web security | Directory discovery and attack-surface mapping |
| HTTP analysis | Proxying and request/response inspection |
| WordPress | Application security enumeration |
| Linux | Shell access and post-exploitation enumeration |
| Credential auditing | Password-hash auditing |
| Privilege management | SUID permissions and privilege escalation |
| Technical reporting | Evidence organization and reproducible documentation |

---

<div align="center">

  <div align="center">

  <img src="https://img.shields.io/badge/07_%2F_FINAL_STATUS-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="07 / FINAL STATUS">
  

</div>

  <div align="center">

  <img src="https://img.shields.io/badge/CTF_COMPLETED_%2F%2F_ROOT_ACCESS_OBTAINED-B5121B?style=for-the-badge&labelColor=080808&color=B5121B" alt="CTF COMPLETED // ROOT ACCESS OBTAINED">
  

</div>

  <p><strong>THREE KEYS RECOVERED · LAB OBJECTIVES COMPLETED</strong></p>

  <a href="https://tryhackme.com/room/mrrobot">
    <img src="https://img.shields.io/badge/OPEN_LAB-TRYHACKME_MR_ROBOT-B5121B?style=for-the-badge&logo=tryhackme&logoColor=white" alt="Open TryHackMe lab">
  </a>

</div>

---

<div align="center">

  <img src="https://img.shields.io/badge/▸-Disclaimer-202020?style=flat-square&labelColor=8B111B&color=202020" alt="Disclaimer">

</div>

### Disclaimer

This repository is intended for educational and portfolio purposes. All activities were performed within the explicitly authorized TryHackMe Mr. Robot CTF environment. Do not apply these techniques to systems without explicit permission.

<div align="center">

  <sub>JOÃO BATISTA · <a href="https://github.com/john-root-opsec">@john-root-opsec</a></sub><br>
  <sub>MR. ROBOT CTF // SECURITY LAB DOCUMENTATION</sub>

</div>
