<div align="center">

  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/hero.svg?v=186267e8608d66bcfc43029fe8d5d04ea8dfd19a" alt="MR. ROBOT — ROOT ACCESS | Penetration Testing and Linux Privilege Escalation" width="100%">

</div>

<div align="center">

  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/mission-file-index-restored.svg?v=c04004394ae4" alt="Documentation System — Mission File Index" width="100%">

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
    <td width="50%" align="center"><a href="#methodology"><img src="./assets/ui/navigation/05-methodology.svg?v=9e75c0186cc4" alt="05 Methodology" width="100%"></a></td>
    <td width="50%" align="center"><a href="#walkthrough"><img src="./assets/ui/navigation/06-walkthrough.svg?v=d0103426b89e3282" alt="06 Walkthrough" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="#evidence"><img src="./assets/ui/navigation/07-evidence.svg?v=eebf263bcb707a02f1c12757ac0eafdbfd5f83da" alt="07 Practical Evidence" width="100%"></a></td>
    <td width="50%" align="center"><a href="#results"><img src="./assets/ui/navigation/08-results.svg?v=2582c62167fdbf7055e1e942223f69a00a18874c" alt="08 Results" width="100%"></a></td>
  </tr>
</table>

<div align="center">

  <a href="https://john-root-opsec.github.io/mr-robot-root-access/interactive-navigation/">
    <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/interactive-navigation-cta-clean.svg?v=1a3ef97b4c2da39b03cec5bc7ecbac3fd486b7da" alt="Explore the interactive 3D mission index — navigate all eight project sections through an immersive interface" width="90%">
  </a>

</div>

---

<a id="overview"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/01-overview.svg?v=31f9d76cbf2b3a86cbe53468e4cd1211b3f63130" alt="01 / Overview" width="100%">
</div>

This repository documents my hands-on completion of the **Mr. Robot CTF** room on TryHackMe. It presents the methodology, tools, observations, and selected evidence from an authorized, intentionally vulnerable lab environment.

The exercise covered network reconnaissance, web enumeration, WordPress assessment, HTTP traffic inspection, initial shell access, Linux enumeration, password-hash auditing, and privilege escalation.

> **SCOPE / AUTHORIZATION**  
> All testing documented here was performed against the designated TryHackMe lab machine. No public production system was targeted. Temporary target and VPN details are intentionally omitted.

---

<a id="objectives"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/02-objectives.svg?v=c97a97ccc239b8f95f5abfdc7e80d17173b6752b" alt="02 / Objectives" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/objectives-checklist.svg?v=ed0607d688c1" alt="Mission objectives — all eight objectives completed" width="100%">
</div>

---

<a id="lab-environment"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/03-lab-environment.svg?v=f19cbdf47ee13dce0a5fce3eaf66a1e8015e6efd" alt="03 / Lab Environment" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/lab-environment-specs.svg?v=5db01851bcfc" alt="Lab environment technical profile — TryHackMe, Mr. Robot CTF, Kali Linux, assessment type and authorized scope" width="100%">
</div>

---

<a id="tools"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/04-tools-fixed.svg?v=acecec528a30e355d2b73b84833ab201e4600554" alt="04 / Tools" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/tools-technology-table.svg?v=0256b263bf2a" alt="Tools and technologies with their purposes" width="100%">
</div>

---

<a id="methodology"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/05-methodology.svg?v=6a8ff261ff7fbbe05204eec5ddfeea1f3fce8d28" alt="05 / Methodology" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/methodology-workflow-table.svg?v=e026541fe950" alt="Methodology workflow: nine stages from reconnaissance to CTF completion" width="100%">
</div>

---

<a id="walkthrough"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/06-walkthrough.svg?v=7fca56120d690f945885a9f07c989f5f1cd84439" alt="06 / Walkthrough" width="100%">
</div>

This section summarizes the technical progression of the lab. The complete visual evidence archive is presented in Section 07, while the final root-access and room-completion proof is presented in Section 08.

### 01 — VPN connection and target validation

The lab connection was established first. The tunnel interface and reachability checks confirmed access to the target environment.





### 02 — Service and web reconnaissance

Nmap identified exposed services; the target landing page was then examined before deeper web enumeration.





### 03 — Web-path discovery and HTTP inspection

Gobuster mapped available paths. Burp Suite was used to inspect the WordPress login request and response.





### 04 — WordPress assessment

The next stage documents the credential-testing attempt and response, followed by WPScan enumeration, XML-RPC assessment, and administrator account discovery.











### 05 — Shell preparation and initial foothold

The reverse-shell tooling was researched, the lab WordPress theme editor was used during the exercise, and the firewall configuration and resulting shell connection were recorded.









### 06 — Remote system enumeration and hash audit

The remote shell was used to inspect the host and user context. Recovered hash material was then audited with John the Ripper as part of the CTF.





### 07 — Privilege-escalation research and SUID discovery

GTFOBins research informed the Nmap SUID investigation. The walkthrough records SUID discovery and the transition to the robot user; the final root-level proof is presented in Section 08.









### 08 — CTF completion

The final key recovery and room-completion evidence are presented in Section 08 — Results.



---

<a id="evidence"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/07-evidence.svg?v=practical-evidence-v2" alt="07 / Practical Evidence — reconnaissance, web analysis, initial shell, and root access" width="100%">
</div>

This archive presents the original screenshots in execution order, from VPN validation through privilege-escalation preparation. The final root-access and TryHackMe completion captures are reserved for Section 08.

### 01 — VPN connection and target validation

<div align="center">
  <img src="./evidence/01-openvpn-connection.png" alt="Evidence 01 — OpenVPN connection" width="100%">
</div>

<div align="center">
  <img src="./evidence/02-vpn-interface-connectivity.png" alt="Evidence 02 — VPN interface and connectivity" width="100%">
</div>

### 02 — Service and web reconnaissance

<div align="center">
  <img src="./evidence/03-nmap-service-enumeration.png" alt="Evidence 03 — Nmap service enumeration" width="100%">
</div>

<div align="center">
  <img src="./evidence/04-mr-robot-ctf-cover.png" alt="Evidence 04 — Mr. Robot CTF landing page" width="100%">
</div>

### 03 — Web-path discovery and HTTP inspection

<div align="center">
  <img src="./evidence/05-gobuster-directory-enumeration.png" alt="Evidence 05 — Gobuster directory enumeration" width="100%">
</div>

<div align="center">
  <img src="./evidence/06-burpsuite-http-login-request.png" alt="Evidence 06 — Burp Suite login request" width="100%">
</div>

### 04 — WordPress assessment

<div align="center">
  <img src="./evidence/07-hydra-wordpress-credential-testing.png" alt="Evidence 07 — Hydra credential-testing stage" width="100%">
</div>

<div align="center">
  <img src="./evidence/08-wordpress-login-failed-attempt.png" alt="Evidence 08 — WordPress login failure response" width="100%">
</div>

<div align="center">
  <img src="./evidence/09-wpscan-wordpress-enumeration.png" alt="Evidence 09 — WPScan WordPress enumeration" width="100%">
</div>

<div align="center">
  <img src="./evidence/10-wpscan-xmlrpc-credential-discovery.png" alt="Evidence 10 — WPScan XML-RPC assessment" width="100%">
</div>

<div align="center">
  <img src="./evidence/11-wordpress-admin-user-enumeration.png" alt="Evidence 11 — WordPress administrator enumeration" width="100%">
</div>

### 05 — Shell preparation and initial foothold

<div align="center">
  <img src="./evidence/12-php-reverse-shell-tool-research.png" alt="Evidence 12 — PHP reverse-shell tool research" width="100%">
</div>

<div align="center">
  <img src="./evidence/13-wordpress-theme-editor-modification.png" alt="Evidence 13 — WordPress theme-editor modification" width="100%">
</div>

<div align="center">
  <img src="./evidence/14-ufw-firewall-port-configuration.png" alt="Evidence 14 — UFW firewall configuration" width="100%">
</div>

<div align="center">
  <img src="./evidence/15-reverse-shell-connection-established.png" alt="Evidence 15 — Reverse-shell connection established" width="100%">
</div>

### 06 — Remote system enumeration and hash audit

<div align="center">
  <img src="./evidence/16-remote-shell-user-enumeration.png" alt="Evidence 16 — Remote-shell user enumeration" width="100%">
</div>

<div align="center">
  <img src="./evidence/17-md5-password-hash-cracking.png" alt="Evidence 17 — MD5 password-hash audit" width="100%">
</div>

### 07 — Privilege-escalation research and user transition

<div align="center">
  <img src="./evidence/18-gtfobins-nmap-privilege-escalation-reference.png" alt="Evidence 18 — GTFOBins Nmap privilege-escalation reference" width="100%">
</div>

<div align="center">
  <img src="./evidence/19-suid-binary-enumeration-nmap.png" alt="Evidence 19 — SUID binary enumeration" width="100%">
</div>

<div align="center">
  <img src="./evidence/20-user-privilege-transition-and-key2.png" alt="Evidence 20 — User privilege transition and second key" width="100%">
</div>

The original files are also available in the repository's **[`evidence/` directory](./evidence/)**. For the expanded technical explanation, see **[`docs/methodology.md`](./docs/methodology.md)**.

---

<a id="results"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/08-results.svg?v=root-results-v2" alt="08 / Root Access Results — initial access obtained, root privileges achieved, and three keys recovered" width="100%">
</div>

The final section contains the decisive proof of root-level access and the completed TryHackMe challenge.

### Root-level access — final privilege escalation

<div align="center">
  <img src="./evidence/21-nmap-suid-root-privilege-escalation.png" alt="Evidence 21 — Nmap SUID root privilege escalation" width="100%">
</div>

### CTF completion — all three keys recovered

<div align="center">
  <img src="./evidence/22-mr-robot-ctf-all-three-keys-completed.png" alt="Evidence 22 — Three keys recovered and room completed" width="100%">
</div>

<div align="center">

  <a href="https://tryhackme.com/room/mrrobot">
    <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/ctf-completion.svg?v=completion-v2" alt="Final MR. ROBOT CTF completion — initial access obtained, root-level privilege escalation completed, all three keys recovered, and TryHackMe room completed." width="100%">
  </a>

</div>

---

<div align="center">

  <sub>FSOCIETY // MISSION ARCHIVE · FINAL TRANSMISSION</sub>

  <h2>PROJECT CLOSEOUT</h2>

  <sub>MR. ROBOT CTF &nbsp;·&nbsp; SECURITY LAB DOCUMENTATION</sub>

</div>

<table>
  <tr>
    <th colspan="3" align="center">DISCLAIMER // RESPONSIBLE USE</th>
  </tr>
  <tr>
    <td colspan="3">
      This repository is intended for educational and portfolio purposes. All activities were performed within the explicitly authorized TryHackMe Mr. Robot CTF environment. Do not apply these techniques to systems without explicit permission.
    </td>
  </tr>
  <tr>
    <td width="33%" align="center">
      <sub>PROJECT</sub><br>
      <strong>MR. ROBOT CTF</strong>
    </td>
    <td width="34%" align="center">
      <sub>ENVIRONMENT</sub><br>
      <strong>TRYHACKME LAB</strong>
    </td>
    <td width="33%" align="center">
      <sub>DOCUMENTATION</sub><br>
      <strong>EDUCATIONAL RESEARCH</strong>
    </td>
  </tr>
</table>

<div align="center">

  <sub>DOCUMENTED BY</sub><br>
  <strong>JOÃO BATISTA</strong> &nbsp;·&nbsp; <a href="https://github.com/john-root-opsec">@john-root-opsec</a>

  <sub>MR. ROBOT // ROOT ACCESS<br>END OF MISSION FILE</sub>

</div>
