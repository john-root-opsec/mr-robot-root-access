# Evidence Index

This directory contains the complete set of selected screenshots from the Mr. Robot CTF exercise, arranged in the order of the documented workflow.

All 22 original image files are stored directly in this `evidence/` directory. The main repository README presents screenshots 01–20 in chronological order under **07 — Practical Evidence**, then places screenshots 21–22 under **08 — Root Access / Results** as the final proof. **06 — Walkthrough** contains the written stage-by-stage summary. This file remains the filename and evidence index.

**Before publishing:** inspect every screenshot and redact temporary VPN endpoint details, public or private IP addresses that should not be disclosed, usernames or passwords, hashes, session cookies, authentication tokens, private keys, and unrelated personal information. In particular, review credential-testing, WPScan/XML-RPC, hash-cracking, shell, privilege-transition, and key-recovery screenshots carefully. Do not publish plaintext credentials or reusable secrets.

| Filename | Description |
|---|---|
| `01-openvpn-connection.png` | OpenVPN connection to the TryHackMe lab |
| `02-vpn-interface-connectivity.png` | VPN interface and assigned tunnel address |
| `03-nmap-service-enumeration.png` | Nmap service and port enumeration |
| `04-mr-robot-ctf-cover.png` | Mr. Robot CTF target landing page |
| `05-gobuster-directory-enumeration.png` | Web directory and endpoint discovery with Gobuster |
| `06-burpsuite-http-login-request.png` | Burp Suite HTTP history and WordPress login request |
| `07-hydra-wordpress-credential-testing.png` | WordPress credential-testing stage |
| `08-wordpress-login-failed-attempt.png` | WordPress login failure response |
| `09-wpscan-wordpress-enumeration.png` | WPScan WordPress enumeration |
| `10-wpscan-xmlrpc-credential-discovery.png` | WPScan XML-RPC credential-audit result |
| `11-wordpress-admin-user-enumeration.png` | WordPress administrator account enumeration |
| `12-php-reverse-shell-tool-research.png` | Research into the PHP reverse-shell tool |
| `13-wordpress-theme-editor-modification.png` | WordPress theme-editor modification during the lab |
| `14-ufw-firewall-port-configuration.png` | UFW firewall rule configuration |
| `15-reverse-shell-connection-established.png` | Reverse-shell connection established |
| `16-remote-shell-user-enumeration.png` | User and host enumeration from the remote shell |
| `17-md5-password-hash-cracking.png` | MD5 hash-auditing and cracking result |
| `18-gtfobins-nmap-privilege-escalation-reference.png` | GTFOBins reference used during privilege-escalation research |
| `19-suid-binary-enumeration-nmap.png` | SUID binary discovery and Nmap-related enumeration |
| `20-user-privilege-transition-and-key2.png` | User privilege transition and second-key recovery |
| `21-nmap-suid-root-privilege-escalation.png` | Nmap SUID privilege-escalation stage |
| `22-mr-robot-ctf-all-three-keys-completed.png` | Final evidence showing all three CTF keys recovered |

Only include screenshots that accurately represent work performed in the authorized lab. Redact secrets before committing images to this public repository.
