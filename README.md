# Varun Poojari

**AI security engineer in Dublin.** I build tests for how AI systems fail: prompt injection probes, red-teaming datasets and fuzz harnesses for the libraries that load models.

[Portfolio](https://varunpoojari.github.io) · [LinkedIn](https://www.linkedin.com/in/varunpoojari/) · [Email](mailto:varunrpoojari@gmail.com) · [Dev.to](https://dev.to/varun_poojari)

- Currently AI Security Engineer at RakFort, testing LLM applications against the OWASP LLM Top 10 and mapping risks to MITRE ATLAS
- 16 pull requests merged into ONNX, Microsoft PyRIT, the 0DIN AI Scanner and secfoo
- MSc Cyber Security, National College of Ireland
- Open to AI security and AI red-teaming roles in Ireland and the EU
- Full right to work in Ireland until December 2028 (Stamp 1G)

## Merged work

### AI red teaming and prompt injection

| Project | What I added | PR |
|:--|:--|:--|
| [0DIN AI Scanner](https://github.com/0din-ai/ai-scanner) | An experimental probe, off by default, that plants instructions in simulated tool results, and a detector that scores the tool call a model proposes. No real tool runs | [#224](https://github.com/0din-ai/ai-scanner/pull/224) |
| [Microsoft PyRIT](https://github.com/microsoft/PyRIT) | Loader for CyberSecEval's prompt injection benchmark: 251 direct and indirect cases across 15 injection variants | [#3419](https://github.com/microsoft/PyRIT/pull/3419) |
| [Microsoft PyRIT](https://github.com/microsoft/PyRIT) | Loader for CyberSecEval's MITRE benchmark: 1,000 prompts across ten ATT&CK categories, with 48 tests | [#3028](https://github.com/microsoft/PyRIT/pull/3028) |
| [secfoo](https://github.com/secfoo-com/secfoo) | Stopped AI-agent scans from loading the scanned repository's own settings, hooks and MCP servers | [#26](https://github.com/secfoo-com/secfoo/pull/26) |
| [secfoo](https://github.com/secfoo-com/secfoo) | Codex CLI adapter, token and cost tracking, input validation and packaging fixes | [8 more](https://github.com/secfoo-com/secfoo/pulls?q=is%3Apr+author%3AVarunpoojari+is%3Amerged) |

### Fuzzing ONNX

Four Atheris harnesses merged into [onnx/onnx](https://github.com/onnx/onnx), where OSS-Fuzz's build script picks them up.

| Target | PR |
|:--|:--|
| Model inliner | [#8846](https://github.com/onnx/onnx/pull/8846) |
| Reference operators: convolution, pooling, recurrent, attention, tree ensembles | [#8893](https://github.com/onnx/onnx/pull/8893) |
| Remaining reference operators, training optimizers and control flow | [#8944](https://github.com/onnx/onnx/pull/8944) |
| `numpy_helper`, `helper`, serialization and model tools | [#8924](https://github.com/onnx/onnx/pull/8924) |

## In review

| Project | Change | Status |
|:--|:--|:--|
| [joblib #1981](https://github.com/joblib/joblib/pull/1981) | **Bug fix, found by fuzzing:** seeking before the start of a compressed file corrupted later reads | ![status](https://img.shields.io/github/pulls/detail/state/joblib/joblib/1981?style=flat-square&label=) |
| [h5py #3059](https://github.com/h5py/h5py/pull/3059) | **Bug fix, found by fuzzing:** `iter_chunks()` raised on empty resizable datasets | ![status](https://img.shields.io/github/pulls/detail/state/h5py/h5py/3059?style=flat-square&label=) |
| [gguf-tools #39](https://github.com/antirez/gguf-tools/pull/39) | **Bug fix:** a 49-byte GGUF file could make the parser loop endlessly | ![status](https://img.shields.io/github/pulls/detail/state/antirez/gguf-tools/39?style=flat-square&label=) |
| [promptfoo #11898](https://github.com/promptfoo/promptfoo/pull/11898) | Tells the web-search grader to treat model output and web results as untrusted | ![status](https://img.shields.io/github/pulls/detail/state/promptfoo/promptfoo/11898?style=flat-square&label=) |
| [ONNX #8875](https://github.com/onnx/onnx/pull/8875) | Fuzz harness for the reference evaluator, covering every registered operator schema | ![status](https://img.shields.io/github/pulls/detail/state/onnx/onnx/8875?style=flat-square&label=) |
| [OSS-Fuzz #16871](https://github.com/google/oss-fuzz/pull/16871) | Fixes ONNX fuzz targets that crash at startup in coverage builds | ![status](https://img.shields.io/github/pulls/detail/state/google/oss-fuzz/16871?style=flat-square&label=) |
| [OSS-Fuzz #16816](https://github.com/google/oss-fuzz/pull/16816) | Repairs the failing Keras build and adds a `.keras` target that reports `safe_mode` bypasses | ![status](https://img.shields.io/github/pulls/detail/state/google/oss-fuzz/16816?style=flat-square&label=) |
| [OSS-Fuzz #16872](https://github.com/google/oss-fuzz/pull/16872) | Repairs the h5py build, failing since August 2024, and adds two targets (first proposed in [h5py #3061](https://github.com/h5py/h5py/pull/3061)) | ![status](https://img.shields.io/github/pulls/detail/state/google/oss-fuzz/16872?style=flat-square&label=) |
| [joblib #1982](https://github.com/joblib/joblib/pull/1982) and [OSS-Fuzz #16873](https://github.com/google/oss-fuzz/pull/16873) | Five fuzz targets, plus the NumPy install they need | ![status](https://img.shields.io/github/pulls/detail/state/joblib/joblib/1982?style=flat-square&label=) ![status](https://img.shields.io/github/pulls/detail/state/google/oss-fuzz/16873?style=flat-square&label=) |
| [SigmaHQ #6362](https://github.com/SigmaHQ/sigma/pull/6362) | macOS rule for TCC permission resets through `tccutil` (ATT&CK T1548.006) | ![status](https://img.shields.io/github/pulls/detail/state/SigmaHQ/sigma/6362?style=flat-square&label=) |

## Coverage

| Project | Line coverage | Measured by |
|:--|:--|:--|
| ONNX `inliner.py` | not in the report → 15 of 16 lines | OSS-Fuzz public reports, 19 Nov and 21 Dec 2026 |
| joblib | 26.9% → 51.6% | Local replay with the proposed targets, not yet merged |
| h5py | 25.3% → 54.5% | Local replay with the proposed targets, not yet merged |

## Vulnerability reports

**HDF5, December 2026.** Privately reported a denial-of-service hang when reading a corrupted file (GHSA-9ghh-8mj3-wwmc, reporter credit accepted). The HDF Group closed it as a duplicate of [#1707](https://github.com/HDFGroup/hdf5/issues/1707); their fix is in review in [#6921](https://github.com/HDFGroup/hdf5/pull/6921). The advisory is not public and has no CVE.

## Projects

- **[Cairn](https://cairn-iob6.onrender.com)**: an asset register for AI agents and MCP servers. A read-only collector finds agents, servers and permission settings on laptops and in repositories. Early access.
- **[MemHalfLife](https://github.com/Varunpoojari/memhalflife)**: measures how long fileless attack evidence survives in memory, using Volatility 3 and YARA. The tooling is ready; the first lab data is being collected.
- **[Malware Analysis Lab](https://github.com/Varunpoojari/Malware_Analysis_Lab)**: static triage with hashes, string extraction, PE analysis and custom YARA rules.

## Background

- Speaker, DevConf.IN 2025: [talk materials](https://github.com/Varunpoojari/ai-cybersecurity-dual-nature)
- BTech Computer Science (Cyber Security and Forensics), MIT World Peace University
- CEH v12, ISO 27001 Associate, Google Cybersecurity Professional
- Tools: Python, Atheris, libFuzzer, PyRIT, garak, Docker, Volatility 3, YARA, Sigma, Splunk, Burp Suite
