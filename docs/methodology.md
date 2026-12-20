# Technical Methodology

This document provides a stage-by-stage explanation of the Mr. Robot TryHackMe CTF work. All evidence references below use the exact filenames stored in [the evidence directory](../evidence/).

## 1. VPN connection and target validation

**Goal:** Establish the authorized lab connection and verify reachability.

**Tooling:** OpenVPN, `ip`, and `ping`.

**Evidence:** [01 — OpenVPN connection](../evidence/01-openvpn-connection.png), [02 — VPN interface and connectivity](../evidence/02-vpn-interface-connectivity.png).

The VPN connection was established before interacting with the target. The tunnel interface and connectivity test confirmed the lab network path.

## 2. Service and web reconnaissance

**Goal:** Identify exposed services and understand the target web application.

**Tooling:** Nmap and web browser.

**Evidence:** [03 — Nmap service enumeration](../evidence/03-nmap-service-enumeration.png), [04 — Mr. Robot CTF landing page](../evidence/04-mr-robot-ctf-cover.png).

The service scan identified the network services available in the lab. The landing page provided the initial web-application context.

## 3. Web-path discovery and HTTP analysis

**Goal:** Map accessible web paths and inspect the authentication request.

**Tooling:** Gobuster and Burp Suite Community.

**Evidence:** [05 — Gobuster directory enumeration](../evidence/05-gobuster-directory-enumeration.png), [06 — Burp Suite login request](../evidence/06-burpsuite-http-login-request.png).

Directory discovery identified WordPress-related paths and other resources. Burp Suite was then used to examine the HTTP POST request to the WordPress login endpoint and its response.

## 4. WordPress assessment

**Goal:** Document the authentication and application-enumeration stages.

**Tooling:** Hydra and WPScan.

**Evidence:** [07 — credential-testing stage](../evidence/07-hydra-wordpress-credential-testing.png), [08 — failed login response](../evidence/08-wordpress-login-failed-attempt.png), [09 — WPScan enumeration](../evidence/09-wpscan-wordpress-enumeration.png), [10 — XML-RPC credential discovery](../evidence/10-wpscan-xmlrpc-credential-discovery.png), [11 — administrator account enumeration](../evidence/11-wordpress-admin-user-enumeration.png).

The captures show the credential-testing attempt and response, followed by WordPress enumeration, XML-RPC assessment, and account discovery. Findings are interpreted only in the context of this intentionally vulnerable CTF target.

## 5. Shell preparation and initial access

**Goal:** Record the preparation and establishment of the initial shell session.

**Tooling:** PHP reverse-shell research, WordPress theme editor, UFW, and Netcat.

**Evidence:** [12 — reverse-shell tool research](../evidence/12-php-reverse-shell-tool-research.png), [13 — theme-editor modification](../evidence/13-wordpress-theme-editor-modification.png), [14 — UFW configuration](../evidence/14-ufw-firewall-port-configuration.png), [15 — reverse-shell connection](../evidence/15-reverse-shell-connection-established.png).

The screenshots document the lab-specific shell preparation, firewall configuration, and resulting connection. The initial foothold provided a restricted command-line context for further enumeration.

## 6. Remote system enumeration and hash auditing

**Goal:** Identify the remote user and host context, then audit recovered hash material within the lab.

**Tooling:** Linux command-line utilities and John the Ripper.

**Evidence:** [16 — remote-shell enumeration](../evidence/16-remote-shell-user-enumeration.png), [17 — MD5 hash audit](../evidence/17-md5-password-hash-cracking.png).

The remote session was used to inspect users, host information, and accessible files. The hash-auditing step was performed as part of the CTF workflow.

## 7. Privilege-escalation research and root access

**Goal:** Identify and validate the privilege-escalation path demonstrated by the challenge.

**Tooling:** GTFOBins reference, Linux SUID inspection, and Nmap.

**Evidence:** [18 — GTFOBins Nmap reference](../evidence/18-gtfobins-nmap-privilege-escalation-reference.png), [19 — SUID binary enumeration](../evidence/19-suid-binary-enumeration-nmap.png), [20 — user transition and second key](../evidence/20-user-privilege-transition-and-key2.png), [21 — Nmap SUID root escalation](../evidence/21-nmap-suid-root-privilege-escalation.png).

The enumeration identified the Nmap SUID configuration used in the intentionally vulnerable challenge. The subsequent captures document the user transition and root-level access verification.

## 8. CTF completion

**Goal:** Verify the final outcome of the room.

**Evidence:** [22 — all three keys recovered and room completed](../evidence/22-mr-robot-ctf-all-three-keys-completed.png).

The final screenshot records the accepted completion state for all three keys in the TryHackMe Mr. Robot room.

---

**Scope:** All actions documented here were performed in the explicitly authorized TryHackMe Mr. Robot CTF environment. These procedures are presented for educational and portfolio documentation only.
