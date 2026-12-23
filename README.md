# Faseeh Padinjarathil

Computer Science undergraduate at the University of Wollongong in Dubai (UOWD) focused on **defensive cybersecurity**, **threat intelligence**, **AI/ML engineering**, **cloud/Kubernetes security**, and **Python backend engineering**.

📍 Abu Dhabi, UAE · 📫 [faseehp@outlook.com](mailto:faseehp@outlook.com) · [![ISC2 CC](https://img.shields.io/badge/ISC2-CC-005A9C?style=flat-square)](https://www.isc2.org/certifications/cc) [![AZ-900](https://img.shields.io/badge/Microsoft-AZ--900-0078D4?style=flat-square)](https://learn.microsoft.com/en-us/credentials/) [![SC-900](https://img.shields.io/badge/Microsoft-SC--900-5C2D91?style=flat-square)](https://learn.microsoft.com/en-us/credentials/) [![CS50x](https://img.shields.io/badge/Harvard-CS50x-A51C30?style=flat-square)](https://cs50.harvard.edu/x/)

---

### Featured Project — [Outpost](https://github.com/faseehfawaz/outpost)

A self-hosted phishing-kit intelligence pipeline for defensive security research. Ingests public phishing feeds, isolates exposed kit archives in a no-network sandbox, extracts credential-exfiltration indicators statically, clusters related campaigns, and generates redacted IOC feeds and abuse-report workflows.

- **Stack:** Python 3.12 · FastAPI · PostgreSQL 16 · Docker · Terraform
- **Artifacts:** [v1.0.0 Release](https://github.com/faseehfawaz/outpost/releases/tag/v1.0.0) · [![Report DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21826361.svg)](https://doi.org/10.5281/zenodo.21826361) [![Software DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21826597.svg)](https://doi.org/10.5281/zenodo.21826597)

---

### Open-Source Contributions

| Project | Domain | Contribution | Status |
| :--- | :--- | :--- | :--- |
| [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy/pull/11184) | AI / LLM Frameworks | Replaced manual `Literal` annotation quoting in `dspy/adapters/utils.py` with `repr(s)` to fix invalid syntax on backslashes, newlines, and mixed quotes, with round-trip regression tests | Open PR |
| [huggingface/datasets](https://github.com/huggingface/datasets/pull/9390) | AI / ML Data Infrastructure | Fixed leading space in Elasticsearch default `"stopwords"` analyzer key (`src/datasets/search.py` and matching docstrings) with an analyzer-config assertion in `tests/test_search.py` | Open PR |
| [evidentlyai/evidently](https://github.com/evidentlyai/evidently/pull/2032) | AI / ML Evaluation & Monitoring | Handled `pd.NA`, `pd.NaT`, and `np.floating` NaN in `TextLength` and `TextMatch` descriptors to prevent `TypeError` crashes and false `"<NA>"` matches, with regression tests | Open PR |
| [MISP/PyMISP](https://github.com/MISP/PyMISP/pull/1536) | Threat Intelligence | Offline endpoint contract tests (36 cases), stdlib AST/PHP controller/OpenAPI API drift checker, and weekly drift workflow covering MISP `2.5` & `3.0` (addresses [#1522](https://github.com/MISP/PyMISP/issues/1522)) | Open PR |
| [cisagov/trustymail](https://github.com/cisagov/trustymail/pull/177) | Email Security (DMARC) | Fixed subdomain DMARC reporting URI inheritance (`rua`/`ruf`) per RFC 7489 / RFC 9989 with DNS-fixture regression tests (fixes [#168](https://github.com/cisagov/trustymail/issues/168)) | Open PR |
| [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma/pull/6836) | Detection Engineering | Scoped Linux React2Shell command-line detection to `sh -c` children and tightened `' -c '` flag matching to eliminate unrelated Node.js false positives (fixes [#6731](https://github.com/SigmaHQ/sigma/issues/6731)) | Open PR |
| [mandiant/flare-floss](https://github.com/mandiant/flare-floss/pull/1575) | Malware Analysis | Streamed overlapping 8KB chunks past the leading sniff window in `detect_file_type()` (with NUL-byte rejection) so large FLOSS JSON reports load instead of being re-analyzed as samples (fixes [#1555](https://github.com/mandiant/flare-floss/issues/1555)) | Open PR |
| [CERT-Polska/karton](https://github.com/CERT-Polska/karton/pull/373) | Malware Analysis Orchestration | Added `karton.print_exception_to_stderr` option to sync & async `Consumer`, docs entry, and unit tests (implements [#283](https://github.com/CERT-Polska/karton/issues/283)) | Open PR |
| [mandiant/capa-rules](https://github.com/mandiant/capa-rules/pull/1240) | Malware Analysis | Added undotted `petite` PE section header matching to `packed with petite` so packed samples trigger the packer limitation rule (fixes [#1238](https://github.com/mandiant/capa-rules/issues/1238)) | Open PR |

---

### Selected Repositories

| Repository | Focus |
| :--- | :--- |
| [vera](https://github.com/faseehfawaz/vera) | Digital integrity engine designed to detect manipulated online reviews and ratings across regulated sectors |
| [kubernetes-security-hardening](https://github.com/faseehfawaz/kubernetes-security-hardening) | Kubernetes cluster hardening with RBAC and network policies restricting unauthorized pod access |
| [ai-cloud-security-anomaly-detection](https://github.com/faseehfawaz/ai-cloud-security-anomaly-detection) | Unsupervised Isolation Forest model (scikit-learn) for authentication anomalies in server logs |
| [ai-document-intelligence](https://github.com/faseehfawaz/ai-document-intelligence) | Semantic search engine using FAISS and Transformers for large PDF collections |
| [azure-mlops-pipeline](https://github.com/faseehfawaz/azure-mlops-pipeline) | Cloud ML operations pipeline built for Microsoft Azure |
| [german-wind-forecast-errors](https://github.com/faseehfawaz/german-wind-forecast-errors) | Holdout study of German day-ahead onshore wind forecasts using SMARD data |

---

### Technical Toolkit

- **Languages:** Python, C/C++, SQL, JavaScript, HTML/CSS, HCL (Terraform), Shell
- **Security & Threat Intel:** Phishing-kit analysis, DMARC/email auth, Sigma rules, capa rules, MISP/PyMISP, Kubernetes RBAC & NetworkPolicies
- **Backend & Cloud:** FastAPI, REST APIs, PostgreSQL, Docker, Kubernetes, Microsoft Azure, Linux, GitHub Actions
- **Data & ML:** pandas, NumPy, scikit-learn, FAISS, Transformers
