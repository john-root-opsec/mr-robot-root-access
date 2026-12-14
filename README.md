<div align="center">
  <img src="assets/mr-robot-root-access.svg" alt="MR. ROBOT — ROOT ACCESS | Penetration Testing & Linux Privilege Escalation" width="100%">
</div>

<div align="center">
  <strong>HANDS-ON PENETRATION TESTING &amp; LINUX PRIVILEGE ESCALATION</strong>
</div>

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red)
![Category](https://img.shields.io/badge/Focus-Penetration%20Testing-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Environment](https://img.shields.io/badge/Environment-Kali%20Linux-black)

## Overview

This repository documents my practical work on the **Mr. Robot CTF** room on TryHackMe. It presents the methodology, tools, observations, and selected screenshots from an authorized, intentionally vulnerable lab environment.

The exercise covered network reconnaissance, web enumeration, WordPress assessment, HTTP traffic inspection, initial access, Linux enumeration, and privilege escalation.

> **Lab scope:** All testing described here was performed against the TryHackMe lab machine, not a public production system.

## Objectives

- Identify the target and enumerate exposed services.
- Discover web resources and application entry points.
- Inspect HTTP requests and responses with Burp Suite.
- Enumerate the WordPress installation with WPScan.
- Establish and inspect an initial shell session.
- Review Linux users, permissions, hashes, and binaries.
- Identify and validate a privilege-escalation path.
- Retrieve the three CTF keys and complete the room.

## Lab Environment

| Item | Details |
|---|---|
| Platform | TryHackMe |
| Room | Mr. Robot CTF |
| Attacker environment | Kali Linux |
| Target | Ephemeral TryHackMe lab machine |
| Scope | Authorized CTF environment |

Target IP addresses and VPN details are intentionally omitted because they are temporary lab information.

## Tools Used

| Tool | Role in the assessment |
|---|---|
| OpenVPN | Connect to the TryHackMe lab network |
| Nmap | Host and service enumeration |
| Gobuster | Web directory and resource discovery |
| Burp Suite Community | HTTP request/response inspection |
| WPScan | WordPress enumeration |
| Hydra | Authentication testing in the lab |
| Netcat | Shell connection handling |
| John the Ripper | Password-hash auditing |
| Linux CLI | System enumeration and privilege analysis |

## Methodology

### 1. Network reconnaissance

Connected to the TryHackMe network and confirmed reachability of the lab target. Nmap was used to identify accessible services and collect service-version information.

### 2. Web enumeration

Used Gobuster to discover web paths and resources exposed by the target web server. Findings helped identify the WordPress application and other relevant files.

### 3. HTTP traffic inspection

Configured the browser to route traffic through Burp Suite Community. The HTTP history captured a POST request to the WordPress login endpoint, including request parameters and the corresponding server response.

This evidence demonstrates HTTP interception and inspection; it is not presented as proof that Burp itself exploited the application.

### 4. WordPress assessment

Used WPScan to enumerate the WordPress installation and review information exposed by the application. Authentication testing was conducted within the authorized CTF scope.

### 5. Initial access

Established a shell session with the lab host and confirmed the context of the session through basic system-identification commands.

### 6. Linux enumeration

Reviewed local users, home directories, file permissions, password-hash material, and available executables to understand the system and identify potential privilege boundaries.

### 7. Password-hash auditing

Used John the Ripper to audit the recovered password hash during the lab exercise. Sensitive credentials and reusable secrets are not reproduced in this repository.

### 8. Privilege escalation

Identified an Nmap binary with SUID permissions and investigated its interactive functionality. This provided the privilege-escalation path used to obtain root-level access in the intentionally vulnerable machine.

### 9. CTF completion

Retrieved the three keys and submitted them to TryHackMe, completing the room.

## Evidence

Screenshots are organized in the `evidence/` directory and grouped by stage:

| Stage | Evidence |
|---|---|
| Network access | VPN connection and target reachability |
| Reconnaissance | Nmap service scan |
| Web discovery | Gobuster results and discovered resources |
| HTTP analysis | Burp Suite HTTP history |
| WordPress assessment | WPScan findings |
| Initial access | Reverse-shell session |
| Linux enumeration | User context, permissions, and hash-audit process |
| Privilege escalation | SUID Nmap discovery and root session |
| Completion | TryHackMe room completion and accepted keys |

See [evidence/README.md](evidence/README.md) for the evidence index and notes.

## Key Learnings

- Structured reconnaissance and service enumeration.
- Web content discovery and attack-surface mapping.
- HTTP proxying and request/response analysis.
- WordPress security enumeration.
- Shell access and Linux post-exploitation enumeration.
- Password-hash auditing.
- SUID permissions and Linux privilege escalation.
- Recording technical findings as reproducible evidence.

## Result

**Completed — three CTF keys recovered and root-level access obtained in the TryHackMe lab.**

## Disclaimer

This repository is for educational and portfolio purposes. All activities were performed within the explicitly authorized TryHackMe Mr. Robot CTF environment. Do not apply these techniques to systems without explicit permission.

---

**Author:** João Batista  
**GitHub:** [@john-root-opsec](https://github.com/john-root-opsec)  
**Lab:** [TryHackMe — Mr. Robot](https://tryhackme.com/room/mrrobot)
