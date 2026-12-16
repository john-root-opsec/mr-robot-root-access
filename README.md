<div align="center">

  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/hero.svg?v=8e3fca44c26ba600" alt="MR. ROBOT — ROOT ACCESS | Penetration Testing and Linux Privilege Escalation" width="100%">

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
    <td width="50%" align="center"><a href="#evidence"><img src="./assets/ui/navigation/07-evidence.svg?v=7d85e36a836cc2f8" alt="07 Practical Evidence" width="100%"></a></td>
    <td width="50%" align="center"><a href="#results"><img src="./assets/ui/navigation/08-results.svg?v=2582c62167fdbf7055e1e942223f69a00a18874c" alt="08 Results" width="100%"></a></td>
  </tr>
</table>

---

<a id="overview"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/01-overview.svg?v=2d7d1d36f8a6031119c5d0688770bdc0c622f777" alt="01 / Overview" width="100%">
</div>

This repository documents my hands-on completion of the **Mr. Robot CTF** room on TryHackMe. It presents the methodology, tools, observations, and selected evidence from an authorized, intentionally vulnerable lab environment.

The exercise covered network reconnaissance, web enumeration, WordPress assessment, HTTP traffic inspection, initial shell access, Linux enumeration, password-hash auditing, and privilege escalation.

> **SCOPE / AUTHORIZATION**  
> All testing documented here was performed against the designated TryHackMe lab machine. No public production system was targeted. Temporary target and VPN details are intentionally omitted.

---

<a id="objectives"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/02-objectives.svg?v=8a93930530c419105b589d5584402f0510b872a7" alt="02 / Objectives" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/objectives-checklist.svg?v=ed0607d688c1" alt="Mission objectives — all eight objectives completed" width="100%">
</div>

---

<a id="lab-environment"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/03-lab-environment.svg?v=31a756b29b1dc3fedd94f6888e7a933ee181d8ee" alt="03 / Lab Environment" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/lab-environment-specs.svg?v=5db01851bcfc" alt="Lab environment technical profile — TryHackMe, Mr. Robot CTF, Kali Linux, assessment type and authorized scope" width="100%">
</div>

---

<a id="tools"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/04-tools-fixed.svg?v=f2ac34406706d593dec100e1fe8c7df5da348850" alt="04 / Tools" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/tools-technology-table.svg?v=0256b263bf2a" alt="Tools and technologies with their purposes" width="100%">
</div>

---

<a id="methodology"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/05-methodology.svg?v=1b198e45f3ec4894df55d8530a2d1c5683de6f2c" alt="05 / Methodology" width="100%">
</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/ui/methodology-workflow-table.svg?v=e026541fe950" alt="Methodology workflow: nine stages from reconnaissance to CTF completion" width="100%">
</div>

---

<a id="walkthrough"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/06-walkthrough.svg?v=f51cb6d9d4d1a66208aee7df9350a7bbd2dc60a3" alt="06 / Walkthrough" width="100%">
</div>

---

<a id="evidence"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/07-evidence.svg?v=8daa46157f0a4fe31c16321e59df0708e96fbd94" alt="07 / Evidence Archive" width="100%">
</div>

Screenshots and supporting material are organized in the repository's **[`evidence/` directory](./evidence/)**.

The evidence archive documents the practical stages of the lab, including reconnaissance, web enumeration, HTTP inspection, initial shell access, Linux enumeration, privilege escalation, and completion.

For the expanded technical walkthrough, see **[`docs/methodology.md`](./docs/methodology.md)**.

---

<a id="results"></a>
<div align="center">
  <img src="https://raw.githubusercontent.com/john-root-opsec/mr-robot-root-access/main/assets/readme-banners/08-results.svg?v=aff6d2f5e97938f2f6a8ae56657a425eeed08014" alt="08 / Results" width="100%">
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
