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

---

<a id="evidence"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/07-evidence.svg?v=practical-evidence-v2" alt="07 / Practical Evidence — reconnaissance, web analysis, initial shell, and root access" width="100%">
</div>

Screenshots and supporting material are organized in the repository's **[`evidence/` directory](./evidence/)**.

The evidence archive documents the practical stages of the lab, including reconnaissance, web enumeration, HTTP inspection, initial shell access, Linux enumeration, privilege escalation, and completion.

For the expanded technical walkthrough, see **[`docs/methodology.md`](./docs/methodology.md)**.

---

<a id="results"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/08-results.svg?v=root-results-v2" alt="08 / Root Access Results — initial access obtained, root privileges achieved, and three keys recovered" width="100%">
</div>

<div align="center">

  <a href="https://tryhackme.com/room/mrrobot">
    <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/ctf-completion.svg?v=completion-v2" alt="Final MR. ROBOT CTF completion — initial access obtained, root-level privilege escalation completed, all three keys recovered, and TryHackMe room completed." width="100%">
  </a>

</div>

---

### Disclaimer

This repository is intended for educational and portfolio purposes. All activities were performed within the explicitly authorized TryHackMe Mr. Robot CTF environment. Do not apply these techniques to systems without explicit permission.

<div align="center">

  <sub>JOÃO BATISTA · <a href="https://github.com/john-root-opsec">@john-root-opsec</a></sub><br>
  <sub>MR. ROBOT CTF // SECURITY LAB DOCUMENTATION</sub>

</div>
