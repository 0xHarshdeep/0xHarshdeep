<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner.svg" alt="Harshdeep Singh — blue team engineer" width="100%" />
</picture>

[**the short version**](#the-short-version) &nbsp;·&nbsp; [**selected work**](#selected-work) &nbsp;·&nbsp; [**how it flows**](#how-it-flows) &nbsp;·&nbsp; [**what comes out**](#what-comes-out) &nbsp;·&nbsp; [**toolkit**](#toolkit) &nbsp;·&nbsp; [**field notes**](#field-notes) &nbsp;·&nbsp; [**numbers**](#numbers)

</div>

<br />

## the short version

The alert queue is the product.

Most security tooling stops when it detects something. The interesting part is the
next ninety seconds: which alert is real, what evidence is attached to it, and who
signs off before anything gets contained.

That's the part I build. Right now that's **[soc-copilot](https://github.com/0xHarshdeep/soc-copilot)** —
Wazuh/Suricata-shaped alerts in, a gradient-boosted first pass, hybrid retrieval over
ATT&CK / Sigma / NIST 800-61 for the ambiguous middle, an agent that proposes
containment behind a human approval gate, and an evaluation suite that fails the build
on regression. No chat window. Output is a queue, a JSON verdict and a shift handover.

---

## selected work

| project | what it does | why it exists |
| :-- | :-- | :-- |
| **[soc-copilot](https://github.com/0xHarshdeep/soc-copilot)** `Python` `Docker` | Alert triage pipeline: 41-feature gradient-boosted router, BM25 + hashed-vector hybrid retrieval, injection-hardened agent, approval-gated containment, eval gate in CI. | Triage is a routing problem, not a chat problem. |
| **[enterprise-siem-soar-lab](https://github.com/0xHarshdeep/enterprise-siem-soar-lab)** `Python` `Shell` `Docker` | Wazuh 4.8 + Suricata + Sysmon + auditd wired into a Python SOAR daemon that can block on `iptables`/`netsh` or dry-run, mapped to ATT&CK T1059 / T1003.001 / T1110 / T1071. | Detections you can't test are folklore. |
| **[dfir-forensics-workbench](https://github.com/0xHarshdeep/dfir-forensics-workbench)** `Python` `YARA` `Shell` | Volatility 3 + KAPE/Autopsy workflow: `ioc_extractor.py` against VirusTotal/AbuseIPDB, `timeline_builder.py` for Prefetch/$MFT/EVTX, YARA sweep, NIST 800-61r2 report template. | An incident should end as a timeline, not a folder. |
| **[devsecops-vapt-pipeline](https://github.com/0xHarshdeep/devsecops-vapt-pipeline)** `Python` `Docker` `Actions` | Per-commit pipeline: Gitleaks → Semgrep SAST → Trivy SCA/container → ZAP DAST → `triage.py`, failing on `critical > 0 or high > 5` with CVSS v3.1 scoring. | A scan that doesn't fail the build is a newsletter. |

<sub>smaller: [Discordrpc](https://github.com/0xHarshdeep/Discordrpc) — Rich Presence client &nbsp;·&nbsp; [task-sheet-converter](https://github.com/0xHarshdeep/task-sheet-converter) — spreadsheet cleanup</sub>

---

## how it flows

<img src="assets/pipeline.svg" alt="triage pipeline: alert → normalize → route → ground → human gate → action" width="100%" />

Five automated stages, one human gate. The gate is not a limitation — an agent that can
contain a host without a signature on the action is a new attack surface wearing a
defender's badge.

---

## what comes out

<img src="assets/queue.svg" alt="verdict queue: three alerts showing confidence, technique, verdict and state" width="100%" />

Confident calls short-circuit at 0.70 and 0.35. The middle goes to retrieval. Every row
keeps its evidence, trace and cost-per-alert so the next shift can check the reasoning
instead of trusting it.

---

## toolkit

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,bash,docker,linux,git,githubactions,javascript,typescript&theme=dark" />
  <img src="https://skillicons.dev/icons?i=python,bash,docker,linux,git,githubactions,javascript,typescript&theme=light" alt="python, bash, docker, linux, git, github actions, javascript, typescript" />
</picture>

**Detection & response** — Wazuh, Suricata, Sysmon, auditd, Volatility 3, YARA, Sigma rules
**Delivery & supply chain** — Gitleaks, Semgrep, Trivy, OWASP ZAP, GitHub Actions, Docker
**Runs on** — Linux, Python 3.12+, zero-dependency where it counts

---

## field notes

> A classifier is cheap and right about the routine 80%. A model is expensive and right
> about the alerts it has never seen. Route between them; don't pick a side.

> If the evaluation doesn't fail the build on regression, it's a report, not a gate.

> Evidence grounding is the difference between a verdict and a guess. An output guard that
> checks the schema and the technique allowlist is cheaper than one bad containment.

<sub>borrowed from the READMEs of [`soc-copilot`](https://github.com/0xHarshdeep/soc-copilot) — the arguments are in the repos, not the marketing.</sub>

## by the numbers

| | |
| :-- | :-- |
| **620** | labelled alerts in the soc-copilot training set |
| **41** | numeric features fed to the router — no raw text downstream |
| **0.70 / 0.35** | confidence thresholds that short-circuit without touching a model |
| **4** | ATT&CK techniques wired into the SIEM lab (T1059, T1003.001, T1110, T1071) |
| **5** | CI gates on every commit — secrets, SAST, SCA/container, DAST, triage |

<sub>numbers pulled from the repos, not from a vanity graph.</sub>

---

<div align="center">

<sub>the banner, the pipeline diagram and the verdict queue are hand-built SVG in `assets/` — no generator, no template.</sub>
<sub>the only third-party widgets here are the skill icons.</sub>

</div>
