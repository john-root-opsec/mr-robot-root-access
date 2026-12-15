<div align="center">

  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/hero.svg?v=10" alt="MR. ROBOT — ROOT ACCESS | Penetration Testing and Linux Privilege Escalation" width="100%">

  <table width="100%">
    <tr>
      <td align="center" width="25%">
        <img src="https://cdn.simpleicons.org/tryhackme/E50926" alt="TryHackMe" height="25"><br>
        <sub><strong>PLATFORM</strong></sub><br>
        <strong>TRYHACKME</strong>
      </td>
      <td align="center" width="25%">
        <img src="https://api.iconify.design/lucide:crosshair.svg?color=%23E50926" alt="Target" height="25"><br>
        <sub><strong>ASSESSMENT</strong></sub><br>
        <strong>PENETRATION TESTING</strong>
      </td>
      <td align="center" width="25%">
        <img src="https://api.iconify.design/lucide:shield-check.svg?color=%2320C878" alt="Completed" height="25"><br>
        <sub><strong>STATUS</strong></sub><br>
        <strong>COMPLETED</strong>
      </td>
      <td align="center" width="25%">
        <img src="https://cdn.simpleicons.org/kalilinux/E50926" alt="Kali Linux" height="25"><br>
        <sub><strong>ENVIRONMENT</strong></sub><br>
        <strong>KALI LINUX</strong>
      </td>
    </tr>
  </table>

</div>

---

<div align="center">

  <img src="https://img.shields.io/badge/CLASSIFICATION-OPERATIONAL_PROFILE-E50926?style=for-the-badge&labelColor=171717" alt="Operational Profile">

</div>

<table width="100%">
  <tr>
    <td width="50%">
      <img src="https://api.iconify.design/lucide:terminal-square.svg?color=%23E50926" alt="Project" height="18"> &nbsp; <sub>PROJECT</sub><br>
      <strong>MR. ROBOT — ROOT ACCESS</strong>
    </td>
    <td width="50%">
      <img src="https://api.iconify.design/lucide:crosshair.svg?color=%23E50926" alt="Category" height="18"> &nbsp; <sub>CATEGORY</sub><br>
      <strong>PENETRATION TESTING</strong>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://cdn.simpleicons.org/tryhackme/E50926" alt="Platform" height="18"> &nbsp; <sub>PLATFORM</sub><br>
      <strong>TRYHACKME · MR. ROBOT CTF</strong>
    </td>
    <td>
      <img src="https://cdn.simpleicons.org/kalilinux/E50926" alt="Environment" height="18"> &nbsp; <sub>ENVIRONMENT</sub><br>
      <strong>KALI LINUX</strong>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://api.iconify.design/lucide:server.svg?color=%23E50926" alt="Target" height="18"> &nbsp; <sub>TARGET</sub><br>
      <strong>MR. ROBOT LAB MACHINE</strong>
    </td>
    <td>
      <img src="https://api.iconify.design/lucide:network.svg?color=%23E50926" alt="Techniques" height="18"> &nbsp; <sub>TECHNIQUES</sub><br>
      <strong>RECONNAISSANCE · ENUMERATION · EXPLOITATION</strong>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://api.iconify.design/lucide:shield-check.svg?color=%23E50926" alt="Privilege" height="18"> &nbsp; <sub>PRIVILEGE LEVEL</sub><br>
      <strong>ROOT ACCESS</strong>
    </td>
    <td>
      <img src="https://api.iconify.design/lucide:key-round.svg?color=%2320C878" alt="Result" height="18"> &nbsp; <sub>RESULT</sub><br>
      <strong>THREE CTF KEYS RECOVERED</strong>
    </td>
  </tr>
</table>

---

<div align="center">

  <img src="https://img.shields.io/badge/INDEX-DOCUMENTATION-E50926?style=for-the-badge&labelColor=171717" alt="Documentation Index">

  <p>
    <a href="#overview"><img src="https://api.iconify.design/lucide:scan-eye.svg?color=%23E50926" alt="" height="17"><img src="https://img.shields.io/badge/01-OVERVIEW-242424?style=for-the-badge&labelColor=E50926" alt="01 Overview"></a>
    &nbsp;
    <a href="#objectives"><img src="https://api.iconify.design/lucide:target.svg?color=%23E50926" alt="" height="17"><img src="https://img.shields.io/badge/02-OBJECTIVES-242424?style=for-the-badge&labelColor=E50926" alt="02 Objectives"></a>
  </p>
  <p>
    <a href="#lab-environment"><img src="https://api.iconify.design/lucide:flask-conical.svg?color=%23E50926" alt="" height="17"><img src="https://img.shields.io/badge/03-LAB_ENVIRONMENT-242424?style=for-the-badge&labelColor=E50926" alt="03 Lab Environment"></a>
    &nbsp;
    <a href="#tools"><img src="https://api.iconify.design/lucide:wrench.svg?color=%23E50926" alt="" height="17"><img src="https://img.shields.io/badge/04-TOOLS_&_TECHNOLOGIES-242424?style=for-the-badge&labelColor=E50926" alt="04 Tools and Technologies"></a>
  </p>
  <p>
    <a href="#methodology"><img src="https://api.iconify.design/lucide:workflow.svg?color=%23E50926" alt="" height="17"><img src="https://img.shields.io/badge/05-METHODOLOGY-242424?style=for-the-badge&labelColor=E50926" alt="05 Methodology"></a>
    &nbsp;
    <a href="#walkthrough"><img src="https://api.iconify.design/lucide:footprints.svg?color=%23E50926" alt="" height="17"><img src="https://img.shields.io/badge/06-WALKTHROUGH-242424?style=for-the-badge&labelColor=E50926" alt="06 Walkthrough"></a>
  </p>
  <p>
    <a href="#evidence"><img src="https://api.iconify.design/lucide:folder-search.svg?color=%23E50926" alt="" height="17"><img src="https://img.shields.io/badge/07-PRACTICAL_EVIDENCE-242424?style=for-the-badge&labelColor=E50926" alt="07 Practical Evidence"></a>
    &nbsp;
    <a href="#results"><img src="https://api.iconify.design/lucide:badge-check.svg?color=%2320C878" alt="" height="17"><img src="https://img.shields.io/badge/08-RESULTS-242424?style=for-the-badge&labelColor=E50926" alt="08 Results"></a>
  </p>

</div>

---

<a id="overview"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/01-overview.svg?v=4" alt="01 / Overview" width="100%">
</div>

This repository documents my hands-on completion of the **Mr. Robot CTF** room on TryHackMe. It presents the methodology, tools, observations, and selected evidence from an authorized, intentionally vulnerable lab environment.

The exercise covered network reconnaissance, web enumeration, WordPress assessment, HTTP traffic inspection, initial shell access, Linux enumeration, password-hash auditing, and privilege escalation.

> **SCOPE / AUTHORIZATION**  
> All testing documented here was performed against the designated TryHackMe lab machine. No public production system was targeted. Temporary target and VPN details are intentionally omitted.

---

<a id="objectives"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/02-objectives.svg?v=4" alt="02 / Objectives" width="100%">
</div>

- [x] Identify the target and enumerate exposed services.
- [x] Discover web resources and application entry points.
- [x] Inspect HTTP requests and responses with Burp Suite.
- [x] Enumerate the WordPress installation with WPScan.
- [x] Establish and inspect an initial shell session.
- [x] Review Linux users, permissions, hashes, and binaries.
- [x] Identify and validate a privilege-escalation path.
- [x] Retrieve the three CTF keys and complete the room.

---

<a id="lab-environment"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/03-lab-environment.svg?v=4" alt="03 / Lab Environment" width="100%">
</div>

| ITEM | DETAILS |
|:---|:---|
| **Platform** | TryHackMe |
| **Room** | Mr. Robot CTF |
| **Attacker environment** | Kali Linux |
| **Target environment** | TryHackMe lab machine |
| **Assessment type** | Network and web enumeration, Linux post-exploitation |
| **Scope** | Authorized, intentionally vulnerable CTF environment |

---

<a id="tools"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/04-tools.svg?v=4" alt="04 / Tools" width="100%">
</div>

| TOOL | PURPOSE |
|:---|:---|
| **OpenVPN** | Connection to the TryHackMe lab network |
| **Nmap** | Host and service enumeration |
| **Gobuster** | Web directory and resource discovery |
| **Burp Suite Community** | HTTP request and response inspection |
| **WPScan** | WordPress enumeration |
| **Hydra** | Authentication testing within the lab |
| **Netcat** | Shell connection handling |
| **John the Ripper** | Password-hash auditing |
| **Linux CLI** | System enumeration and privilege analysis |

---

<a id="methodology"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/05-methodology.svg?v=4" alt="05 / Methodology" width="100%">
</div>

<div align="center">

  <table>
    <tr>
      <td align="center"><strong>01</strong><br>RECONNAISSANCE</td>
      <td align="center">→</td>
      <td align="center"><strong>02</strong><br>WEB ENUMERATION</td>
      <td align="center">→</td>
      <td align="center"><strong>03</strong><br>HTTP ANALYSIS</td>
    </tr>
    <tr>
      <td align="center"><strong>04</strong><br>WORDPRESS</td>
      <td align="center">→</td>
      <td align="center"><strong>05</strong><br>INITIAL ACCESS</td>
      <td align="center">→</td>
      <td align="center"><strong>06</strong><br>LINUX ENUMERATION</td>
    </tr>
    <tr>
      <td align="center"><strong>07</strong><br>HASH AUDITING</td>
      <td align="center">→</td>
      <td align="center"><strong>08</strong><br>PRIVILEGE ESCALATION</td>
      <td align="center">→</td>
      <td align="center"><strong>09</strong><br>CTF COMPLETION</td>
    </tr>
  </table>

</div>

---

<a id="walkthrough"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/06-walkthrough.svg?v=4" alt="06 / Walkthrough" width="100%">
</div>

### 01 — Network reconnaissance

**Objective:** Confirm connectivity and identify exposed services.

**Tooling:** OpenVPN, ping, Nmap.

Connected to the TryHackMe network and confirmed reachability of the lab target. Nmap identified accessible SSH and HTTP(S) services in the observed scan. The results guided the subsequent enumeration.

### 02 — Web enumeration

**Objective:** Identify accessible paths and application entry points.

**Tooling:** Gobuster.

Directory discovery identified WordPress-related paths and other web resources. Findings were treated as leads for manual validation, not as vulnerabilities by themselves.

### 03 — HTTP traffic inspection

**Objective:** Understand the login request and corresponding server response.

**Tooling:** Burp Suite Community.

The browser's HTTP traffic was inspected through Burp Suite. The captured history included a POST request to `/wp-login.php`, its submitted parameters, and the HTTP response.

### 04 — WordPress assessment

**Objective:** Collect security-relevant information about the WordPress application.

**Tooling:** WPScan.

WPScan was used to enumerate the installation and review information exposed by the application. Authentication testing was conducted within the authorized CTF scope.

### 05 — Initial shell access

**Objective:** Establish the initial system context.

**Tooling:** Netcat and Linux command-line utilities.

A shell session was established with the lab host. Basic system-identification commands were used to inspect the session context. The initial shell operated with restricted privileges.

### 06 — Linux enumeration

**Objective:** Understand local users, permissions, files, and privilege boundaries.

Reviewed local users, home directories, file permissions, password-hash material, and available executables to identify potential privilege boundaries.

### 07 — Password-hash auditing

**Objective:** Audit recovered hash material as part of the CTF workflow.

**Tooling:** John the Ripper.

John the Ripper was used to test the recovered hash against candidate material. Sensitive credentials and reusable secrets are intentionally excluded from this repository.

### 08 — Privilege escalation

**Objective:** Identify and validate a path from the restricted account to root.

**Finding:** An Nmap binary with SUID permissions.

Enumeration revealed an Nmap executable with SUID permissions. Its interactive functionality was investigated and provided the privilege-escalation path used to obtain root-level access in the intentionally vulnerable machine.

### 09 — CTF completion

The three keys were retrieved and submitted to TryHackMe. The room accepted the keys and the exercise was completed.

---

<a id="evidence"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/07-evidence.svg?v=4" alt="07 / Evidence Archive" width="100%">
</div>

Screenshots and supporting material are organized in the repository's **[`evidence/` directory](./evidence/)**.

The evidence archive documents the practical stages of the lab, including reconnaissance, web enumeration, HTTP inspection, initial shell access, Linux enumeration, privilege escalation, and completion.

For the expanded technical walkthrough, see **[`docs/methodology.md`](./docs/methodology.md)**.

---

<a id="results"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/08-results.svg?v=4" alt="08 / Results" width="100%">
</div>

<div align="center">

  <p>
    <img src="https://img.shields.io/badge/INITIAL_ACCESS-OBTAINED-167C3A?style=for-the-badge" alt="Initial access obtained">
    <img src="https://img.shields.io/badge/PRIVILEGE_ESCALATION-ROOT-167C3A?style=for-the-badge" alt="Root access">
    <img src="https://img.shields.io/badge/CTF_KEYS-3_RECOVERED-167C3A?style=for-the-badge" alt="Three keys recovered">
    <img src="https://img.shields.io/badge/ROOM-COMPLETED-167C3A?style=for-the-badge" alt="Room completed">
  </p>

  **CTF COMPLETED // ROOT-LEVEL ACCESS OBTAINED IN THE LAB**

  <a href="https://tryhackme.com/room/mrrobot">
    <img src="https://img.shields.io/badge/OPEN_LAB-TRYHACKME_MR_ROBOT-B5121B?style=for-the-badge&logo=tryhackme&logoColor=white" alt="Open TryHackMe Mr Robot room">
  </a>

</div>

---

### Disclaimer

This repository is intended for educational and portfolio purposes. All activities were performed within the explicitly authorized TryHackMe Mr. Robot CTF environment. Do not apply these techniques to systems without explicit permission.

<div align="center">

  <sub>JOÃO BATISTA · <a href="https://github.com/john-root-opsec">@john-root-opsec</a></sub><br>
  <sub>MR. ROBOT CTF // SECURITY LAB DOCUMENTATION</sub>

</div>
