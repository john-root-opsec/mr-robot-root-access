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
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/01-overview.svg?v=073fab3f95480626be0f7f5d5978a2597305bc0e" alt="01 / Overview" width="100%">
</div>

This repository documents my hands-on completion of the **Mr. Robot CTF** room on TryHackMe. It presents the methodology, tools, observations, and selected evidence from an authorized, intentionally vulnerable lab environment.

The exercise covered network reconnaissance, web enumeration, WordPress assessment, HTTP traffic inspection, initial shell access, Linux enumeration, password-hash auditing, and privilege escalation.

> **SCOPE / AUTHORIZATION**  
> All testing documented here was performed against the designated TryHackMe lab machine. No public production system was targeted. Temporary target and VPN details are intentionally omitted.

---

<a id="objectives"></a>
<div align="center">
  <img src="./assets/readme-banners/02-objectives.svg?v=458d5d25af018140132ba93791088b68dcb2d0f6" alt="02 / Objectives" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/objectives-checklist.svg?v=ed0607d688c1" alt="Mission objectives — all eight objectives completed" width="100%">
</div>

---

<a id="lab-environment"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/03-lab-environment.svg?v=6fbc7e68f58a9d90e50cf8fbe8cda04a2c3d8527" alt="03 / Lab Environment" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/lab-environment-specs.svg?v=5db01851bcfc" alt="Lab environment technical profile — TryHackMe, Mr. Robot CTF, Kali Linux, assessment type and authorized scope" width="100%">
</div>

---

<a id="tools"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/04-tools-fixed.svg?v=b7d070e66ab049613201ebd32753f84a6993a8f0" alt="04 / Tools" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/tools-technology-table.svg?v=0256b263bf2a" alt="Tools and technologies with their purposes" width="100%">
</div>

---

<a id="methodology"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/a11a50f83533fe511d0938a74b5f65ddc4e4b65d/assets/readme-banners/05-methodology.svg" alt="05 / Methodology" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/methodology-workflow-table.svg?v=e026541fe950" alt="Methodology workflow: nine stages from reconnaissance to CTF completion" width="100%">
</div>

---

<a id="walkthrough"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/71d26200e11ff896ae0885a238dd90762a7866ec/assets/readme-banners/06-walkthrough.svg" alt="06 / Walkthrough" width="100%">
</div>

---

<a id="evidence"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/ad6736ac89eabe6ed8806bf108e388fe0afc382c/assets/readme-banners/07-evidence.svg" alt="07 / Evidence Archive" width="100%">
</div>

Screenshots and supporting material are organized in the repository's **[`evidence/` directory](./evidence/)**.

The evidence archive documents the practical stages of the lab, including reconnaissance, web enumeration, HTTP inspection, initial shell access, Linux enumeration, privilege escalation, and completion.

For the expanded technical walkthrough, see **[`docs/methodology.md`](./docs/methodology.md)**.

---

<a id="results"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/61ccb3409b5ce2c1004f6f304834cd4d6fc95de0/assets/readme-banners/08-results.svg" alt="08 / Results" width="100%">
</div>

<div align="center">

  <a href="https://tryhackme.com/room/mrrobot">
    <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/ctf-completion.svg?v=ff408dace168" alt="Initial access obtained. Privilege escalation: root. Three CTF keys recovered. Room completed. CTF completed: root-level access obtained in the lab. Open lab: TryHackMe Mr Robot." width="100%">
  </a>

</div>

---

### Disclaimer

This repository is intended for educational and portfolio purposes. All activities were performed within the explicitly authorized TryHackMe Mr. Robot CTF environment. Do not apply these techniques to systems without explicit permission.

<div align="center">

  <sub>JOÃO BATISTA · <a href="https://github.com/john-root-opsec">@john-root-opsec</a></sub><br>
  <sub>MR. ROBOT CTF // SECURITY LAB DOCUMENTATION</sub>

</div>
