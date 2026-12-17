<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner.svg" alt="Harshdeep Singh — blue team engineer" width="100%" />
</picture>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1100&color=22D3EE&center=true&vCenter=true&width=620&lines=SOC+automation+%C2%B7+DFIR+%C2%B7+detection+engineering;alerts+%E2%86%92+evidence+%E2%86%92+decision;defender+by+default" alt="typing tagline" />
</a>

<img src="https://komarev.com/ghpvc/?username=0xHarshdeep&label=PROFILE+VIEWS&style=for-the-badge&color=0e7490" alt="profile views" />
<img src="https://img.shields.io/github/followers/0xHarshdeep?label=FOLLOWERS&style=for-the-badge&color=0e7490&labelColor=0b1220" alt="followers" />
<img src="https://img.shields.io/badge/FOCUS-BLUE%20TEAM-7c3aed?style=for-the-badge&labelColor=0b1220" alt="focus" />

<sub>

[**whoami**](#whoami) &nbsp;·&nbsp; [**stack**](#stack) &nbsp;·&nbsp; [**selected work**](#selected-work) &nbsp;·&nbsp; [**pipeline**](#pipeline) &nbsp;·&nbsp; [**signal**](#signal)

</sub>

</div>

<br />

## whoami

I build the boring half of security that actually stops incidents: detection pipelines,
triage automation, forensic tooling, and the CI gates that keep bad code off production.
I care less about a clever exploit and more about whether the alert fired, the evidence
survived, and the responder had a decision in front of them inside the window.

<table>
<tr>
<td width="50%" valign="top">

**Building**<br />
LLM-assisted alert triage with a mandatory human approval gate —
[`soc-copilot`](https://github.com/0xHarshdeep/soc-copilot).

**Bet**<br />
A detection nobody can action is just log volume.

</td>
<td width="50%" valign="top">

```yaml
role:      blue team · detection & response
domains:   [SOC, DFIR, SIEM/SOAR, DevSecOps]
default:   defender
method:    instrument → automate → verify
```

</td>
</tr>
</table>

---

## stack

<div align="center">

<sub>**LANGUAGES & RUNTIME**</sub>

![Python](https://img.shields.io/badge/Python-0b1220?style=flat-square&logo=python&logoColor=22d3ee)
![Bash](https://img.shields.io/badge/Bash-0b1220?style=flat-square&logo=gnubash&logoColor=22d3ee)
![JavaScript](https://img.shields.io/badge/JavaScript-0b1220?style=flat-square&logo=javascript&logoColor=a78bfa)
![TypeScript](https://img.shields.io/badge/TypeScript-0b1220?style=flat-square&logo=typescript&logoColor=a78bfa)
![HTML](https://img.shields.io/badge/HTML-0b1220?style=flat-square&logo=html5&logoColor=a78bfa)
![YARA](https://img.shields.io/badge/YARA-0b1220?style=flat-square&logo=yara&logoColor=22d3ee)

<sub>**SECURITY & BLUE TEAM**</sub>

![Wazuh](https://img.shields.io/badge/Wazuh-0b1220?style=flat-square&logo=wazuh&logoColor=22d3ee)
![Suricata](https://img.shields.io/badge/Suricata-0b1220?style=flat-square&logo=suricata&logoColor=22d3ee)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-0b1220?style=flat-square&logo=mitre&logoColor=22d3ee)
![Sigma](https://img.shields.io/badge/Sigma%20rules-0b1220?style=flat-square&logo=shieldsdotio&logoColor=22d3ee)
![Volatility](https://img.shields.io/badge/memory%20forensics-0b1220?style=flat-square&logo=linux&logoColor=22d3ee)

<sub>**INFRA & DELIVERY**</sub>

![Docker](https://img.shields.io/badge/Docker-0b1220?style=flat-square&logo=docker&logoColor=22d3ee)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-0b1220?style=flat-square&logo=githubactions&logoColor=a78bfa)
![Gitleaks](https://img.shields.io/badge/Gitleaks-0b1220?style=flat-square&logo=git&logoColor=a78bfa)
![Semgrep](https://img.shields.io/badge/Semgrep-0b1220?style=flat-square&logo=semgrep&logoColor=a78bfa)
![Trivy](https://img.shields.io/badge/Trivy-0b1220?style=flat-square&logo=aquasecurity&logoColor=a78bfa)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-0b1220?style=flat-square&logo=owasp&logoColor=a78bfa)
![Linux](https://img.shields.io/badge/Linux-0b1220?style=flat-square&logo=linux&logoColor=a78bfa)

</div>

---

## selected work

| project | what it is | built with |
| :-- | :-- | :-- |
| **[soc-copilot](https://github.com/0xHarshdeep/soc-copilot)** | LLM-assisted SOC alert triage — a gradient-boosting router picks the playbook, hybrid RAG grounds every claim in ATT&CK / Sigma / NIST, the agent is injection-hardened, and no containment lands without a human signing off. | `Python` `Docker` |
| **[enterprise-siem-soar-lab](https://github.com/0xHarshdeep/enterprise-siem-soar-lab)** | Full lab stack — Wazuh SIEM + Suricata IDS + automated SOAR containment mapped to MITRE ATT&CK, shipped with the detections and runbooks that make it usable. | `Python` `Shell` `Docker` |
| **[dfir-forensics-workbench](https://github.com/0xHarshdeep/dfir-forensics-workbench)** | Incident workbench for memory forensics, CTI scoring and NIST SP 800-61 response flow — evidence to finding to writeup down one path. | `Python` `YARA` `Shell` |
| **[devsecops-vapt-pipeline](https://github.com/0xHarshdeep/devsecops-vapt-pipeline)** | CI/CD security gates (Gitleaks, Semgrep, Trivy, ZAP) plus a VAPT microservice, so scanning is a build step and not a quarterly event. | `Python` `Docker` `Actions` |

<table>
<tr>
<td width="50%" valign="top">

**[Discordrpc](https://github.com/0xHarshdeep/Discordrpc)**<br />
<sub>rich presence client · `JavaScript`</sub>

</td>
<td width="50%" valign="top">

**[task-sheet-converter](https://github.com/0xHarshdeep/task-sheet-converter)**<br />
<sub>spreadsheet → clean output · `HTML`</sub>

</td>
</tr>
</table>

---

## pipeline

<img src="assets/pipeline.svg" alt="soc-copilot triage pipeline: alert → normalize → route → ground → human gate → action" width="100%" />

Five automated stages, one human gate, zero unreviewed containment. The gate is the
point — an agent that can contain a host without a signature on the action is a new
attack surface wearing a defender's badge.

---

## signal

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=0xHarshdeep&show_icons=true&count_private=true&include_all_commits=true&hide_rank=true&hide_border=true&bg_color=0D1117&title_color=22D3EE&icon_color=A78BFA&text_color=94A3B8&v=3" alt="github stats" height="168" />
<img src="https://streak-stats.demolab.com?user=0xHarshdeep&hide_border=true&background=0D1117&ring=22D3EE&fire=A78BFA&currStreakLabel=7DD3FC&sideLabels=94A3B8&dates=475569&currStreakNum=E2E8F0&sideNums=E2E8F0" alt="streak" height="168" />

<br />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=0xHarshdeep&layout=compact&langs_count=8&hide_border=true&bg_color=0D1117&title_color=22D3EE&text_color=94A3B8&v=3" alt="top languages" height="168" />

<br />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=0xHarshdeep&theme=tokyonight" alt="profile summary" width="98%" />

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/0xHarshdeep/0xHarshdeep/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/0xHarshdeep/0xHarshdeep/output/github-snake.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/0xHarshdeep/0xHarshdeep/output/github-snake.svg" width="100%" />
</picture>

</div>

<br />

<div align="center">

<sub>`alerts → evidence → decision`</sub>

<sub>open to collaboration on detection engineering, DFIR tooling and security automation.</sub>

</div>
