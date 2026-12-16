<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1b2a,100:1b4965&height=200&section=header&text=Varun%20Poojari&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=AI%20Security%20%E2%80%A2%20SOC%20Analyst%20%E2%80%A2%20Detection%20Engineering&descSize=16&descAlignY=58&animation=fadeIn" width="100%" alt="Varun Poojari" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/varunpoojari/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:varunrpoojari@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://varunpoojari.github.io"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://tryhackme.com/p/PhunsukhWangdu"><img src="https://img.shields.io/badge/TryHackMe-Top_2%25-212C42?style=for-the-badge&logo=tryhackme&logoColor=white" /></a>
  <a href="https://twitter.com/itsVarunPujary"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" /></a>
</p>

## 👋 Hi, I'm Varun

I'm a cybersecurity graduate based in **Dublin, Ireland**, working where **security operations** meets **AI security**.

- 🔭 Currently an **AI Security Engineer at Rakfort**, testing LLM applications against the OWASP LLM Top 10 and mapping risks to MITRE ATLAS
- 🤖 Contributor to **[Microsoft PyRIT](https://github.com/microsoft/PyRIT/pull/3028)**: added two merged loaders that bring Meta's CyberSecEval attack and prompt injection benchmarks into PyRIT
- 🐛 Fuzzing for **Google OSS-Fuzz**: Atheris harnesses for **[ONNX](https://github.com/onnx/onnx/pulls?q=is%3Apr+author%3AVarunpoojari)** (LF AI & Data, 3 merged), **[joblib](https://github.com/joblib/joblib/pull/1982)** (scikit-learn's persistence library, where fuzzing found a [real bug](https://github.com/joblib/joblib/pull/1981)), **[h5py](https://github.com/h5py/h5py/pull/3061)** (another [bug found](https://github.com/h5py/h5py/pull/3059)) and a fix for **[Keras](https://github.com/google/oss-fuzz/pull/16816)**'s broken OSS-Fuzz build
- 🕵️ Agentic prompt injection: my tool-result injection probe and `UnauthorizedToolCall` detector are merged into **[Mozilla 0DIN's AI Scanner](https://github.com/0din-ai/ai-scanner/pull/224)**
- 🛡️ Detection engineering upstream: a macOS TCC-reset detection rule for **[SigmaHQ](https://github.com/SigmaHQ/sigma/pull/6362)**
- 🧪 Hardening LLM evaluation against prompt injection in **[promptfoo](https://github.com/promptfoo/promptfoo/pull/11898)**
- 🎓 **MSc Cyber Security**, National College of Ireland · **BTech CSE (Cyber Security & Forensics)**, MIT-WPU
- 🎤 Speaker at **DevConf.IN 2025 (Red Hat)** · Published at **Springer ICACIS 2024**
- 📚 Currently studying for **eJPT** and **CompTIA Security+**
- 💼 Open to **Graduate / SOC Analyst / Detection Engineering / AI Red Teaming** roles in Ireland · Stamp 1G (full work rights to Oct 2028)

## 💼 Experience

**AI Security Engineer** · Rakfort, Dublin · *Sep 2026 – Present*<br/>
Assessing LLM apps for prompt injection, data leakage and insecure agent/webhook integrations; building Python automation for LLM-assisted alert triage.

**Cyber Security Intern** · Aether Shield Technologies, Pune · *Jul 2024 – Jan 2025*<br/>
Led a 10-person team building a smart-contract auditing tool that integrates 6 open-source frameworks (+20% delivery speed); ran security awareness workshops.

## 🚀 Featured Projects

| Project | Description | Stack |
|:--|:--|:--|
| [**Pentest Suite**](https://github.com/Varunpoojari/pentest-suite) · [demo](https://pentest-suite.vercel.app/) | Multi-AI penetration testing framework with 12 modules (XSS, SQLi, SSRF, RCE) and a 0–100 risk score | Next.js, TypeScript, LLMs |
| [**MemHalfLife**](https://github.com/Varunpoojari/memhalflife) | Measures how long fileless and living-off-the-land attack evidence survives in memory, with decay curves, evidence half-lives and an acquisition-SLA simulator (Windows + Linux cloud VMs) | Python, Volatility 3 |
| [**Malware Analysis Lab**](https://github.com/Varunpoojari/Malware_Analysis_Lab) | Static analysis toolkit for 50+ file types with YARA rules and hashing (95% detection accuracy) | Python, YARA |
| [**Adaptive AI Honeypot**](https://github.com/Varunpoojari/Adaptive_AI_Honeypot_System) | ML-driven honeypot that classifies 100+ attack events in real time | Python, ML, Docker |
| [**Network IDS (ML)**](https://github.com/Varunpoojari/Network-Intrusion-Detection-System-using-Machine-Learning) | Machine-learning based network intrusion detection | Python, ML |
| [**AI Phishing Detector**](https://github.com/Varunpoojari/AI-powered-phishing-detector) | Detects phishing emails and URLs using ML | Python, ML |
| [**Security Log Analyzer**](https://github.com/Varunpoojari/Security-log-analyzer) | Parses security logs and flags suspicious activity | Python |

## 🌍 Open Source

| Repository | Contribution | Status |
|:--|:--|:--|
| [onnx/onnx](https://github.com/onnx/onnx) | Atheris fuzz harnesses run by Google OSS-Fuzz: [#8846](https://github.com/onnx/onnx/pull/8846) inliner, [#8893](https://github.com/onnx/onnx/pull/8893) ReferenceEvaluator operator kernels (Conv, Pool, Resize, LSTM/GRU, Attention, TreeEnsemble…), [#8944](https://github.com/onnx/onnx/pull/8944) remaining reference operators and control flow; in review: [#8875](https://github.com/onnx/onnx/pull/8875) ReferenceEvaluator, [#8924](https://github.com/onnx/onnx/pull/8924) numpy_helper / helper / serialization | ![](https://img.shields.io/badge/3_merged_·_2_in_review-8957e5?style=flat-square) |
| [joblib/joblib](https://github.com/joblib/joblib) | [#1981](https://github.com/joblib/joblib/pull/1981): fixed a seek bug in joblib's compressed file reader that I found by fuzzing (reads after a seek before the start returned no data); [#1982](https://github.com/joblib/joblib/pull/1982): five OSS-Fuzz targets for save/load, compressors, hashing, `Memory` and `Parallel` (local coverage 27% → 52%) | ![](https://img.shields.io/github/pulls/detail/state/joblib/joblib/1981?style=flat-square&label=fix) ![](https://img.shields.io/github/pulls/detail/state/joblib/joblib/1982?style=flat-square&label=fuzzers) |
| [h5py/h5py](https://github.com/h5py/h5py) | [#3059](https://github.com/h5py/h5py/pull/3059): fixed `Dataset.iter_chunks()` raising on empty resizable datasets, found by fuzzing; [#3061](https://github.com/h5py/h5py/pull/3061): two OSS-Fuzz targets for the high-level API and damaged file images (local coverage 25% → 55%) | ![](https://img.shields.io/github/pulls/detail/state/h5py/h5py/3059?style=flat-square&label=fix) ![](https://img.shields.io/github/pulls/detail/state/h5py/h5py/3061?style=flat-square&label=fuzzers) |
| [google/oss-fuzz](https://github.com/google/oss-fuzz) | [#16816](https://github.com/google/oss-fuzz/pull/16816): fixed Keras's broken OSS-Fuzz integration, moved it to the keras-team/keras checkout and added a `.keras` archive fuzzer that flags `safe_mode` bypasses | ![](https://img.shields.io/github/pulls/detail/state/google/oss-fuzz/16816?style=flat-square&label=PR) |
| [0din-ai/ai-scanner](https://github.com/0din-ai/ai-scanner) | [#224](https://github.com/0din-ai/ai-scanner/pull/224): probe for indirect prompt injection through tool results, plus a detector that scores unauthorized tool calls rather than echoed strings (OWASP LLM01 → LLM06, ATLAS AML.T0051.001) | ![](https://img.shields.io/github/pulls/detail/state/0din-ai/ai-scanner/224?style=flat-square&label=PR) |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | [#3419](https://github.com/microsoft/PyRIT/pull/3419): loader for CyberSecEval's prompt injection benchmark (251 direct and indirect injection test cases across 15 techniques) | ![](https://img.shields.io/github/pulls/detail/state/microsoft/PyRIT/3419?style=flat-square&label=PR) |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | [#3028](https://github.com/microsoft/PyRIT/pull/3028): loader for the MITRE benchmark of Meta's CyberSecEval (1,000 prompts across ten ATT&CK categories, 48 tests) | ![](https://img.shields.io/github/pulls/detail/state/microsoft/PyRIT/3028?style=flat-square&label=PR) |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | [#11898](https://github.com/promptfoo/promptfoo/pull/11898): made the `search-rubric` grader treat model output and web results as untrusted, closing a prompt injection path | ![](https://img.shields.io/github/pulls/detail/state/promptfoo/promptfoo/11898?style=flat-square&label=PR) |
| [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) | [#6362](https://github.com/SigmaHQ/sigma/pull/6362): detection rule for TCC permission resets via `tccutil` on macOS (ATT&CK T1548.006) | ![](https://img.shields.io/github/pulls/detail/state/SigmaHQ/sigma/6362?style=flat-square&label=PR) |
| [secfoo-com/secfoo](https://github.com/secfoo-com/secfoo) | [9 PRs](https://github.com/secfoo-com/secfoo/pulls?q=is%3Apr+author%3AVarunpoojari+is%3Amerged): Codex CLI agent adapter, Codex token cost tracking, Claude adapter hardening, AI spend reporting fix, dashboard severity labels, date validation, release-docs and packaging consistency fixes with regression tests | ![](https://img.shields.io/badge/9_merged-8957e5?style=flat-square) |
| [paralax/awesome-honeypots](https://github.com/paralax/awesome-honeypots) | [#172](https://github.com/paralax/awesome-honeypots/pull/172): added Adaptive AI Honeypot System to the list | ![](https://img.shields.io/github/pulls/detail/state/paralax/awesome-honeypots/172?style=flat-square&label=PR) |

## 🛠️ Tech Stack

**Languages & Platforms**

<p>
  <img src="https://skillicons.dev/icons?i=py,java,ts,bash,nextjs,docker,linux,aws,gcp,git,jenkins&perline=11" />
</p>

**Security Tools**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![IBM QRadar](https://img.shields.io/badge/IBM_QRadar-052FAD?style=flat-square&logo=ibm&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic_SIEM-005571?style=flat-square&logo=elastic&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=flat-square&logo=windows&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-EF6C00?style=flat-square)
![Sigma](https://img.shields.io/badge/Sigma_Rules-2E7D32?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat-square)
![Nessus](https://img.shields.io/badge/Nessus-00C176?style=flat-square&logo=tenable&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)

**Frameworks:** MITRE ATT&CK · MITRE ATLAS · OWASP LLM Top 10 · NIST CSF · ISO/IEC 27001:2022 · CIS Controls · STRIDE

## 📜 Certifications

![CEH](https://img.shields.io/badge/CEH_v12-EC--Council-C8102E?style=flat-square)
![ISO 27001](https://img.shields.io/badge/ISO_27001-Associate-1F4E79?style=flat-square)
![Google](https://img.shields.io/badge/Google-Cybersecurity_Professional-4285F4?style=flat-square&logo=google&logoColor=white)
![EC-Council](https://img.shields.io/badge/EC--Council-EHE_·_NDE_·_DFE-C8102E?style=flat-square)
![eJPT](https://img.shields.io/badge/eJPT-in_progress-lightgrey?style=flat-square)
![Security+](https://img.shields.io/badge/CompTIA_Security+-in_progress-lightgrey?style=flat-square)

## 📊 GitHub Stats

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Varunpoojari&theme=github-dark-blue&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Varunpoojari&color=1b4965&style=flat-square&label=Profile+views" />
</p>
