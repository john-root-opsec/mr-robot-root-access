# Technical Methodology

This document provides a concise stage-by-stage explanation of the Mr. Robot TryHackMe CTF work.

## 1. Network reconnaissance

**Goal:** Confirm connectivity and identify exposed services.

**Tooling:** OpenVPN, ping, Nmap.

**Evidence:** `02-target-reachability.png`, `03-nmap-enumeration.png`.

The target was reachable through the TryHackMe VPN. Nmap identified SSH and HTTP(S) services in the observed scan. The scan output was used to guide the next enumeration steps.

## 2. Web enumeration

**Goal:** Identify accessible web paths and application entry points.

**Tooling:** Gobuster.

**Evidence:** `04-gobuster-enumeration.png`.

Directory discovery identified WordPress-related paths and other web resources. Findings were treated as leads for manual validation, not as vulnerabilities by themselves.

## 3. HTTP analysis

**Goal:** Understand the login request and server response.

**Tooling:** Burp Suite Community.

**Evidence:** `05-burp-http-history.png`.

The browser's HTTP traffic was inspected through Burp Suite. The captured history included a POST request to `/wp-login.php`, its submitted parameters, and the HTTP response. This demonstrates request interception and analysis.

## 4. WordPress enumeration

**Goal:** Collect security-relevant information about the WordPress application.

**Tooling:** WPScan.

**Evidence:** `06-wpscan-enumeration.png`.

The scan reported application and theme information and findings relevant to the lab's authentication path. Results should be interpreted in the context of the specific CTF target and its version.

## 5. Initial shell and Linux enumeration

**Goal:** Establish the initial system context and inspect local configuration.

**Tooling:** Netcat and Linux command-line utilities.

**Evidence:** `07-initial-shell.png`, `08-linux-enumeration.png`.

After obtaining a shell in the lab, basic commands were used to identify the current account, hostname, home directories, and accessible files. The initial shell operated with restricted privileges.

## 6. Password-hash auditing

**Goal:** Audit recovered hash material as part of the CTF workflow.

**Tooling:** John the Ripper.

**Evidence:** `09-hash-auditing.png`.

John the Ripper was used to test the recovered hash against candidate material. Do not publish plaintext credentials or hashes that could be reused outside the disposable lab.

## 7. Privilege escalation

**Goal:** Identify and validate a path from the restricted account to root.

**Tooling:** Linux permission inspection and Nmap.

**Evidence:** `10-suid-discovery.png`, `11-root-access.png`.

Enumeration revealed an Nmap executable with SUID permissions. Its interactive mode was the relevant misconfiguration used in this intentionally vulnerable CTF to obtain root-level access.

## 8. Completion

**Goal:** Verify the exercise outcome.

**Evidence:** `12-tryhackme-completion.png`.

The three keys were submitted to TryHackMe and accepted, completing the room.
