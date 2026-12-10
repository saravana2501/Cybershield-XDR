<div align="center">

# 🛡️ CyberShield XDR

### CVE-Aware Extended Detection and Response with Real-Time Vulnerability Correlation

*Detect across network and host. Score by real-world exploitability. Respond safely.*

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Dashboard-Flask-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/Audit%20log-SQLite-003B57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/Status-Research%20Prototype-orange)
![License](https://img.shields.io/badge/License-TBD-lightgrey)

[Overview](#-overview) · [Quick Start](#-quick-start) · [How It Works](#-how-it-works) · [Results](#-results) · [Paper](#-citation)

</div>

---

## 📌 Overview

Modern attacks cross layers: an attacker scans a network, exploits a vulnerable service, then runs a malicious process on the host. Most tools watch only one layer, so analysts stitch alerts together by hand. Most research detectors also say *what* happened but not *how serious it is for this target*, and commercial XDR products are closed and hard to reproduce.

**CyberShield XDR** is an open prototype that closes this gap. It correlates network and host events into a single incident, scores it with **CVSS + EPSS + CISA KEV**, and responds automatically behind three safety layers. Every decision is written to an audit log and shown on a dashboard.

> This repository accompanies the conference paper *"CyberShield XDR: CVE-Aware Extended Detection and Response with Real-Time Vulnerability Correlation"*.

### At a glance

| | |
|---|---|
| **Overall accuracy** | 0.956 |
| **F1 gain from correlation** | 0.860 → 0.930 (network-only vs. correlated) |
| **Alert reduction** | 412 → 187 alerts per 100 attack runs (about 55% fewer) |
| **KEV-exploited cases ranked first** | 71% (CVSS only) → 92% (CVSS + EPSS + KEV) |
| **Detection latency** | 2 to 3 s for scans, floods and malicious processes |

## ✨ Features

- **Multi-source detection**: Scapy network sensor and psutil host sensor
- **Attack coverage**: port scans, DDoS floods, malicious processes, cryptomining
- **Cross-domain correlation**: events within a time window `τ` become one incident
- **Vulnerability-aware risk score** with four bands: Low, Medium, High, Critical
- **Safe automated response**: block an attacker IP or stop a process
- **Three safety layers**: allowlist, minimum-risk threshold, dry-run
- **Full audit trail** in SQLite and a **Flask dashboard**
- **`--simulate` mode** to run everything with no system changes and no special privileges

## 🚦 Project Status

| Component | Status |
|---|---|
| Network sensor (Scapy) | ✅ Implemented |
| Host sensor (psutil) | ✅ Implemented |
| Correlation engine | ✅ Implemented |
| Risk scoring and response engine | ✅ Implemented |
| SQLite audit log and Flask dashboard | ✅ Implemented |
| CVE enrichment (NVD, CPE, EPSS, KEV) | 🚧 In development |
| Multi-host agents, event-driven processing | 🗺️ Planned |

## 🚀 Quick Start

> Replace the repo URL and script names with your actual ones.

```bash
# 1. Clone
git clone https://github.com/<your-username>/cybershield-xdr.git
cd cybershield-xdr

# 2. Create an environment and install dependencies
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Run the full pipeline safely (no system changes)
python main.py --simulate

# 4. Open the dashboard
python dashboard.py                # then visit http://127.0.0.1:5000
```

**Requirements:** Python 3.13, Linux or Windows. Live capture needs elevated privileges (`sudo` on Linux, *Run as Administrator* on Windows).

### Operating modes

| Mode | What it does | Privileges |
|---|---|---|
| `--simulate` | Test mode, alters nothing | None |
| Real mode | Captures and processes live packets | Elevated |
| Dry-run | Logs actions without executing them (works with either mode) | Same as mode |

## 🧠 How It Works

```mermaid
flowchart TD
    A[Network sensor<br/>Scapy] --> C[Preprocessing and detection]
    B[System sensor<br/>psutil] --> C
    C --> D[Correlation engine<br/>window τ]
    V[CVE intelligence<br/>NVD + CPE, EPSS, CISA KEV, cache]:::proposed -.-> D
    D --> E[Risk scoring R]
    E --> S1{1. Allowlist}
    S1 --> S2{2. Risk ≥ R_min}
    S2 --> S3{3. Dry-run?}
    S3 --> F[Response engine<br/>block IP / kill process]
    F --> G[(SQLite audit log)]
    G --> H[Flask dashboard]
    classDef proposed stroke-dasharray: 5 5;
```

*The dashed block is the CVE enrichment component (in development).*

### Detection and correlation

- **Network:** PCAPs are read with Scapy; each source IP is summarised over a sliding `W = 10 s` window (1 s step) by unique destination ports, SYN packets, packet rate and bytes per second.
- **Host:** psutil reports process name, PID, path, CPU and parent PID. A 3-sample moving average on CPU prevents a single spike from triggering a cryptomining alert.
- **Correlation:**

| Situation | Outcome | Confidence `C` |
|---|---|---|
| Network event + matching host event within `τ` | One **Critical** incident | 1.0 |
| Network event only | Medium | 0.5 |
| Host event only | Medium | 0.5 |

### CVE enrichment (in development)

Software names are mapped to **CPE 2.3** identifiers (exact match first, then high-similarity matches), then to CVEs through the NVD API. CVSS (v3.1, v3.0, v2), EPSS and KEV data are attached per CVE. Results are cached in SQLite for 24 h, and NVD rate limits are respected. If a lookup fails, the system continues without enrichment.

### Risk scoring

With weights `w1..w4 = 0.4, 0.3, 0.2, 0.1`, the paper's worked examples are consistent with:

```
R = w1·C + w2·(CVSS / 10) + w3·EPSS + w4·KEV
```

`C` is the correlation confidence and `KEV` is 1 if the CVE is in the CISA KEV catalogue.

| Case | C | CVSS | EPSS | KEV | R | Band | Action |
|---|---|---|---|---|---|---|---|
| Patched, no CVE | 1.0 | 0.0 | 0.00 | 0 | 0.400 | Medium | Log |
| Old CVE, low EPSS | 1.0 | 7.5 | 0.12 | 0 | 0.649 | High | Block |
| CVSS 9.8, unexploited | 1.0 | 9.8 | 0.02 | 0 | 0.698 | High | Block |
| CVSS 9.8, EPSS 0.94, KEV | 1.0 | 9.8 | 0.94 | 1 | 0.982 | Critical | Block |
| Single-sensor probe | 0.5 | 9.8 | 0.94 | 1 | 0.782 | High | Block |

The same CVSS 9.8 can lead to different outcomes (0.698 vs. 0.982) once exploit likelihood and known exploitation are considered.

### Safety layers

Every automated action must pass all three:

1. **Allowlist**: allowlisted targets are never touched.
2. **Minimum risk** (`R_min = 0.6`): lower-risk events are only logged.
3. **Dry-run**: the action is logged but not executed.

## 📊 Results

Five attack scenarios, 30 runs each, reported as mean ± SD on a two-VM testbed (attacker: nmap, hping3, scripted miner; victim: OpenSSH, Apache httpd, vsftpd in patched and deliberately outdated versions).

### Ablation

| Configuration | F1 (± SD) | Alerts | KEV rank |
|---|---|---|---|
| Network only | 0.860 ± 0.020 | 412 | n/a |
| Host only | 0.840 ± 0.025 | 338 | n/a |
| Correlated (no CVE) | 0.930 ± 0.015 | 187 | n/a |
| Correlated + CVSS | 0.935 ± 0.014 | 187 | 0.71 |
| **Correlated + CVSS + EPSS + KEV** | **0.945 ± 0.013** | **187** | **0.92** |

<details>
<summary><b>Per-class detection performance</b></summary>

| Class | Precision | Recall | F1 | FPR |
|---|---|---|---|---|
| Benign | 0.933 | 0.957 | 0.945 | 0.027 |
| PortScan | 0.956 | 0.947 | 0.951 | 0.007 |
| DDoS | 0.963 | 0.967 | 0.965 | 0.006 |
| MalProc | 0.970 | 0.977 | 0.973 | 0.005 |
| Crypto | 0.979 | 0.953 | 0.966 | 0.003 |
| MultiStage | 0.959 | 0.937 | 0.948 | 0.007 |

</details>

<details>
<summary><b>CVE matching and latency</b></summary>

- **CPE matching** (80 curated software entries): 52 exact, 18 approximate, 10 unmatched. Of the 70 matched, 64 (91.4%) returned the correct CVEs on a manual NVD check.
- **Lookup time:** about 3 ms on a cache hit, about 640 ms for an NVD query without an API key.
- **Detection time:** 2 to 3 s for network attacks and malicious processes; cryptomining is slowest (7.40 ± 1.06 s) because it needs 3 consecutive high-CPU samples.

</details>

<details>
<summary><b>Configurable parameters</b></summary>

| Parameter | Meaning | Value | Tuned on |
|---|---|---|---|
| `W` | Sliding window | 10 s (step 1 s) | CIC-IDS2017 |
| `T_p`, `T_r` | Unique ports; packet rate per IP | 15; 1000 pkt/s | CIC-IDS2017 |
| `T_r,host`, `dt` | Host packet rate; polling interval | 5000 pkt/s; 2 s | Testbed |
| `T_c`, `k` | CPU threshold; samples | 80%; 3 | Testbed VM |
| `τ` | Correlation window | 30 s | Testbed |
| `w1..w4` | Risk weights | 0.4, 0.3, 0.2, 0.1 | Validation |
| TTL, `R_min` | Cache lifetime; minimum risk | 24 h; 0.6 | n/a; Validation |

</details>

## 🗂️ Datasets

Datasets are **not** included. Download them from the original sources and place them under `data/`.

| Purpose | Source | Use |
|---|---|---|
| Network attacks | CIC-IDS2017 | Tuning, validation |
| Generalisation | CSE-CIC-IDS2018, CIC-DDoS2019, UNSW-NB15 | Cross-dataset test |
| Host behaviour | MalwareBazaar blocklist; VM with benign CPU stress vs. miner-like load | Host rules, CPU calibration |
| Vulnerabilities | NVD CVE/CPE API 2.0, EPSS (FIRST.org), CISA KEV | CVE, CVSS, EPSS, KEV |
| End-to-end | Two-VM testbed (`--simulate` and attacker vs. victim) | Correlation, response |

Public datasets contain only network flows, which is why end-to-end correlation is evaluated on the custom testbed.

## ⚠️ Limitations

- Correlation was tested only on our own testbed, not on external data.
- Thresholds and weights were tuned on limited data and may not transfer to other traffic.
- NVD data can lag behind current vulnerability information.
- `C` and `KEV` take few distinct values, and a network-only event (`w1·C = 0.2`) cannot reach `R_min = 0.6` without vulnerability context.
- If CVE lookup is unavailable, no enrichment is applied.

## 🗺️ Roadmap

- [ ] Finish the CVE enrichment module
- [ ] Agent-based collection from multiple hosts
- [ ] Event-driven processing
- [ ] Learn weights and thresholds from labelled incidents
- [ ] Map incidents to MITRE ATT&CK tactics

## 📁 Repository Structure

> Suggested layout. Adjust to match your code.

```
cybershield-xdr/
├── README.md
├── LICENSE
├── requirements.txt
├── main.py                 # entry point (--simulate / real mode)
├── dashboard.py            # Flask dashboard
├── cybershield/
│   ├── sensors/            # network.py (Scapy), host.py (psutil)
│   ├── correlation.py
│   ├── cve/                # NVD, CPE, EPSS, KEV + cache
│   ├── scoring.py
│   ├── response.py         # response engine + safety layers
│   └── audit.py            # SQLite audit log
├── config/                 # thresholds, weights, allowlist
├── data/                   # datasets (not tracked)
├── testbed/                # attacker / victim VM setup
├── paper/                  # manuscript
└── docs/figures/
```

## 📖 Citation

```bibtex
@inproceedings{cybershieldxdr,
  title     = {CyberShield XDR: CVE-Aware Extended Detection and Response
               with Real-Time Vulnerability Correlation},
  author    = {Berlin Magthalin R and Saravana Kumar S and Mohan Raj S and Bala B},
  booktitle = {<Conference name>},
  year      = {2026}
}
```

## 👥 Authors

| Name | Role / Department | Affiliation |
|---|---|---|
| **Berlin Magthalin R** | Assistant Professor, AI & Data Science | Saveetha Engineering College, Chennai |
| **Saravana Kumar S** | Information Technology | Saveetha Engineering College, Chennai |
| **Mohan Raj S** | CSE (Cyber Security) | Saveetha Engineering College, Chennai |
| **Bala B** | CSE (Cyber Security) | Saveetha Engineering College, Chennai |

## 🤝 Contributing

Issues and pull requests are welcome. Please open an issue first to discuss larger changes.

## 📄 License

Add your chosen license (for example MIT or Apache-2.0) and a `LICENSE` file.

## 🔒 Responsible Use

This is a research prototype. Automated blocking and process termination can disrupt systems. Start with `--simulate` and dry-run mode, and only test on systems and networks you own or are authorised to test.
