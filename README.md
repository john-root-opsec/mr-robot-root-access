<div align="center">

  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/hero.svg?v=a82e506c1b11" alt="MR. ROBOT — ROOT ACCESS | Penetration Testing and Linux Privilege Escalation" width="100%">

</div>

<div align="center">

  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/mission-file-index.svg?v=560ecba093a6" alt="Documentation System — Mission File Index" width="100%">

</div>

<div align="center">
  <img src="./assets/ui/operational-overview.svg" alt="MR. ROBOT operational metadata and technical profile" width="100%">
</div>

---

<table>
  <tr>
    <td width="50%" align="center"><a href="#overview"><img src="./assets/ui/navigation/01-overview.svg?v=ad91109561520ed32831cbdd728bc77df9b15830" alt="01 Overview" width="100%"></a></td>
    <td width="50%" align="center"><a href="#objectives"><img src="./assets/ui/navigation/02-objectives.svg?v=9600098b316d66c24d3a8dabc6a04dacf9a2713d" alt="02 Objectives" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="#lab-environment"><img src="./assets/ui/navigation/03-lab-environment.svg?v=da563fecdc0ec5fae538c90216a9e6d5b1ad8978" alt="03 Lab Environment" width="100%"></a></td>
    <td width="50%" align="center"><a href="#tools"><img src="./assets/ui/navigation/04-tools.svg?v=795e80e04811836a2724f2811bdf080aaa84ecef" alt="04 Tools and Technologies" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="#methodology"><img src="./assets/ui/navigation/05-methodology.svg?v=fce71b754280148ea5bbb69fcdd8d5a1da5e3bf3" alt="05 Methodology" width="100%"></a></td>
    <td width="50%" align="center"><a href="#walkthrough"><img src="./assets/ui/navigation/06-walkthrough.svg?v=0a96ff10cdb048a158261449e4ef32567cf94214" alt="06 Walkthrough" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="#evidence"><img src="./assets/ui/navigation/07-evidence.svg?v=22585b0406ca5202f73527ae76c0dcb21d51b702" alt="07 Practical Evidence" width="100%"></a></td>
    <td width="50%" align="center"><a href="#results"><img src="./assets/ui/navigation/08-results.svg?v=2582c62167fdbf7055e1e942223f69a00a18874c" alt="08 Results" width="100%"></a></td>
  </tr>
</table>

---

<a id="overview"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/01-overview.svg?v=ad91109561520ed32831cbdd728bc77df9b15830" alt="01 / Overview" width="100%">
</div>

This repository documents my hands-on completion of the **Mr. Robot CTF** room on TryHackMe. It presents the methodology, tools, observations, and selected evidence from an authorized, intentionally vulnerable lab environment.

The exercise covered network reconnaissance, web enumeration, WordPress assessment, HTTP traffic inspection, initial shell access, Linux enumeration, password-hash auditing, and privilege escalation.

> **SCOPE / AUTHORIZATION**  
> All testing documented here was performed against the designated TryHackMe lab machine. No public production system was targeted. Temporary target and VPN details are intentionally omitted.

---

<a id="objectives"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/02-objectives.svg?v=9600098b316d66c24d3a8dabc6a04dacf9a2713d" alt="02 / Objectives" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/objectives-checklist.svg?v=a742b3bb617c34459163ccb15916a7c7a6b4d9b9" alt="Mission objectives — all eight objectives completed" width="100%">
</div>

---

<a id="lab-environment"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/03-lab-environment.svg?v=da563fecdc0ec5fae538c90216a9e6d5b1ad8978" alt="03 / Lab Environment" width="100%">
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
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/04-tools-fixed.svg?v=abe7bd8db4e4c91a85c593455f89957043cb227b" alt="04 / Tools" width="100%">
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
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/05-methodology.svg?v=fce71b754280148ea5bbb69fcdd8d5a1da5e3bf3" alt="05 / Methodology" width="100%">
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
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/06-walkthrough.svg?v=0a96ff10cdb048a158261449e4ef32567cf94214" alt="06 / Walkthrough" width="100%">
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
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/07-evidence.svg?v=22585b0406ca5202f73527ae76c0dcb21d51b702" alt="07 / Evidence Archive" width="100%">
</div>

Screenshots and supporting material are organized in the repository's **[`evidence/` directory](./evidence/)**.

The evidence archive documents the practical stages of the lab, including reconnaissance, web enumeration, HTTP inspection, initial shell access, Linux enumeration, privilege escalation, and completion.

For the expanded technical walkthrough, see **[`docs/methodology.md`](./docs/methodology.md)**.

---

<a id="results"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/08-results.svg?v=2582c62167fdbf7055e1e942223f69a00a18874c" alt="08 / Results" width="100%">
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
