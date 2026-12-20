# Hi, I'm Yusuf Wardany 👋

### 🛡️ Blue Team | SOC Operations | Incident Response | Threat Hunting

**Computer Engineering · Cybersecurity**

> *Think like an attacker. Analyze like an engineer. Defend like a Blue Teamer.*

I'm a **Computer Engineer** focused on **cybersecurity**, with a strong interest in Blue Team operations, threat detection, and incident investigation.

I'm always curious about what's happening behind a security alert. I enjoy analyzing logs, investigating suspicious activity, understanding attack techniques, and connecting the evidence to build a clearer picture of what happened.

I learn by doing, so most of my work here comes from hands-on labs, team projects, and tools I built to investigate and detect suspicious activity.

---

## 🔍 What I'm Focused On

- **SOC Operations:** security monitoring, alert triage, log analysis, incident investigation.
- **Incident Response:** investigation workflow, evidence analysis, incident handling.
- **Threat Detection & Hunting:** endpoint telemetry, IOC analysis, MITRE ATT&CK mapping.
- **Network Security:** traffic analysis, firewall policies, network defense.
- **Digital Forensics:** Windows and Linux security fundamentals, endpoint investigation, malware analysis basics.

**Currently:** working through INE's eCIR and eCTHP learning tracks, and building my graduation project.

---

## 🧪 Hands-on SOC & IR Labs

I keep sharpening my investigation skills on the main Blue Team training platforms: alert investigations, log and network analysis, and incident response scenarios. My public profiles are below.

<p>
  <a href="https://tryhackme.com/p/YusufWardany">
    <img src="https://img.shields.io/badge/TryHackMe-Profile-212C42?style=for-the-badge&amp;logo=tryhackme&amp;logoColor=white" alt="TryHackMe profile" />
  </a>
  <a href="https://cyberdefenders.org/p/yusuf.yasser5454">
    <img src="https://img.shields.io/badge/CyberDefenders-Profile-1F6FEB?style=for-the-badge" alt="CyberDefenders profile" />
  </a>
  <a href="https://app.letsdefend.io/user/YusufWardany">
    <img src="https://img.shields.io/badge/LetsDefend-Profile-0A66C2?style=for-the-badge" alt="LetsDefend profile" />
  </a>
</p>

I'm also working through **INE's eCIR and eCTHP** tracks (see below).

---

## 🚀 Featured Projects

### 🛡️ SentinelView: Wazuh SIEM & Adversary Emulation
**Team project · DEPI Incident Response training**

<p align="center">
  <img src="https://github.com/YusufWardany/depi-ir-Adversary-Emulation-Detection-Platform/raw/main/docs/assets/gui_1.png" alt="SentinelView dashboard" width="85%" />
</p>

An end-to-end detection lab: a **Wazuh SIEM on AWS EC2**, Windows 11 and Ubuntu endpoints sending Sysmon and system telemetry, **MITRE ATT&CK emulation with Atomic Red Team**, and a custom **React dashboard** built on the Wazuh API.

**My part:** the Ubuntu endpoint. I enrolled the Wazuh agent, ran ATT&CK techniques on Linux (SSH brute force `T1110.001` with Hydra and local account creation `T1136.001`), and verified that the logs reached the manager.

**Technologies:** Wazuh · AWS EC2 · Sysmon · Atomic Red Team · MITRE ATT&CK · React

🔗 [View on GitHub](https://github.com/YusufWardany/depi-ir-Adversary-Emulation-Detection-Platform)

---

### 🌐 FortiGate Secure Network Lab
**Hands-on lab · Firewall & network security**

<p align="center">
  <img src="https://github.com/YusufWardany/FortiGate-Secure-Branch-Network/raw/main/screenshots/topology/eve-ng-topology.jpg" alt="EVE-NG topology with three FortiGate appliances and four Linux endpoints" width="85%" />
</p>

A FortiGate and EVE-NG lab (three FortiGate appliances, four Linux endpoints) combined with a Blue Team workflow:

- **Forward Traffic log triage:** reading allow/deny decisions by source, destination, service and policy.
- **Web Filter validation:** a controlled request confirmed that the local static URL filter blocks the tested site.
- **Policy, interface and routing review** to understand the context behind each traffic decision.

The write-up documents exactly what the evidence proves and what it doesn't, including a limitations section.

**Technologies:** FortiGate · EVE-NG · Firewall Policies · Web Filtering · Linux

🔗 [View on GitHub](https://github.com/YusufWardany/FortiGate-Secure-Branch-Network)

---

### 📡 IoT Network Intrusion Detection & Attack Analytics
**Data Mining project · Machine learning on network traffic**

<p align="center">
  <img src="https://github.com/YusufWardany/ton-iot-network-intrusion-detection-attack-analytics/raw/main/docs/readme/hero.png" alt="IoT intrusion detection dashboard overview" width="85%" />
</p>

Machine learning that detects attacks in IoT network traffic, with an interactive **Streamlit** dashboard to explore every result. Built on the **TON_IoT** dataset (211,043 flows, 48 features).

- **Attack vs normal** classification with Random Forest.
- **Attack-type** classification: scanning, DDoS, DoS, injection, password, backdoor, XSS, ransomware, MITM.
- **Unsupervised anomaly detection** with Isolation Forest.
- **13-page dashboard:** live traffic replay, alert center, What-If simulator, and file scoring.

**Results:** F1 of **0.999** for attack vs normal, with **0.45%** false alarms, measured on 38,095 flows not seen during training.

**Technologies:** Python · scikit-learn · pandas · Streamlit · Plotly · pytest · GitHub Actions

🔗 [Live demo](https://yusufwardany-ton-iot-network-intrusion-detection-att-app-3fjv28.streamlit.app/) · [GitHub](https://github.com/YusufWardany/ton-iot-network-intrusion-detection-attack-analytics)

---

### 🕸️ SOC Lateral Movement & Attack Scope Analyzer
**AIE111 final project · Alamein International University**

<p align="center">
  <img src="https://github.com/YusufWardany/SOC-Lateral-Movement-Analyzer/raw/main/screenshots/web_01_overview.png" alt="SOC Lateral Movement Analyzer dashboard" width="85%" />
</p>

An interactive browser dashboard that answers two questions a SOC analyst asks right after a workstation is compromised:

1. **How far can the attacker spread?** Attack scope and exposure, using **BFS**.
2. **What is the cheapest route to a critical asset?** Using **Uniform Cost Search**.

It models a company network as a weighted graph and shows BFS and UCS side by side on a live network map. In the benchmark, UCS found routes with a total cost of **64 vs 79** for BFS, at the price of checking more states.

It is an educational simulation: it doesn't monitor real traffic or detect live intrusions.

**Technologies:** Python (standard library only) · HTML/CSS/JS · GitHub Actions (16 automated tests)

🔗 [View on GitHub](https://github.com/YusufWardany/SOC-Lateral-Movement-Analyzer)

---

### 🤖 AI-Enabled Edge Intrusion Detection for IoT
**Graduation project · In progress**

An edge IDS running on a Raspberry Pi that monitors an IoT testbed (an ESP32-based cooling system communicating over MQTT) and feeds a SOC-style dashboard, combining traffic analysis, rule-based detection, and an AI model.

### 🧭 CyberLab Copilot
**In development**

An evidence-driven investigation platform built around evidence, IOCs, entities, timelines, and cases, designed to work with Wazuh, YARA, and MITRE ATT&CK, with an AI assistant that supports the analyst but never acts on its own.

---

## ⚙️ Technical Skills & Tools

| Domain | Technologies & Skills |
|:--|:--|
| 🛡️ SIEM & Monitoring | Wazuh, Sysmon, Splunk, ELK |
| 🔎 Detection & Investigation | MITRE ATT&CK, Atomic Red Team, IOC Analysis, Log Analysis |
| 🌐 Network Security | FortiGate, Wireshark, tcpdump, TCP/IP, DNS, HTTP/S |
| 💻 Systems | Windows, Linux (Ubuntu), SSH |
| ☁️ Infrastructure | AWS EC2, VMware vSphere, EVE-NG |
| 🧑‍💻 Programming | Python (Streamlit dashboards, ML with scikit-learn), Bash, Java |

---

## 🎓 Training Programs

<!-- TODO: add the month/year for each item from LinkedIn, for example "DEPI (Mar 2026 – Jun 2026)" -->
- **DEPI:** Cyber Security Incident Response Analyst Training (completed).
- **NTI:** CCNA v7 (120 hours).
- **NTI Creativa:** Fortinet Cybersecurity (90 hours).
- **NTI:** VMware vSphere 8 ICM (72 hours).

## 🌍 Global Platforms & Certifications

- **INE:** eCIR and eCTHP learning tracks (in progress).
- **IBM:** Cybersecurity Analyst Professional Certificate.
- **AWS Academy:** Cloud Foundations.
- **Hands-on labs:** [TryHackMe](https://tryhackme.com/p/YusufWardany) · [CyberDefenders](https://cyberdefenders.org/p/yusuf.yasser5454) · [LetsDefend](https://app.letsdefend.io/user/YusufWardany).

## 🎤 Community

- Presented at the **IEEE AIU Digital Forensics & Incident Response (DFIR) workshop** (December 2026).

<!-- TODO: upload your workshop photos to this profile repo under assets/community/, then remove the comment markers around this block to show them.
<p align="center">
  <img src="assets/community/dfir-workshop-1.jpg" alt="Presenting at the IEEE AIU DFIR workshop" width="48%" />
  <img src="assets/community/dfir-workshop-2.jpg" alt="IEEE AIU DFIR workshop" width="48%" />
</p>
-->


---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=YusufWardany&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true" alt="Yusuf's GitHub Stats" />
</p>

---

## 📫 Let's Connect

I'm open to opportunities in **SOC Analysis, Blue Team Operations, and Incident Response**.

<p align="center">
  <a href="https://www.linkedin.com/in/yusuf-wardany-8b5212296">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:yusuf.yasser5454@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/YusufWardany">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub" />
  </a>
</p>

---

<p align="center">
  <b>Follow the evidence. Document it clearly. Defend like a Blue Teamer. 🛡️</b>
</p>
