# 🕵️ Threat Hunting — SolarWinds Supply Chain Attack Simulation

This repository presents a **Threat Hunting Simulation** based on the **SolarWinds supply chain attack**, conducted as part of the *CYT245: Threat Intelligence* course at **Seneca Polytechnic**.  
The objective of this project was to simulate a real-world **Security Operations Center (SOC)** workflow by mapping adversary TTPs using **MITRE ATT&CK**, collecting **Indicators of Compromise (IOCs)** from threat intelligence feeds, and detecting potential malicious activity with **Suricata IDS** and **Splunk SIEM**.

---

## 🎯 Project Objective
To investigate, map, and simulate the detection of SolarWinds-related malicious activities using open-source and commercial threat intelligence tools.  
This project focused on:
- Emulating SOC threat-hunting methodology.  
- Collecting and validating IOCs from trusted sources (AlienVault OTX, FireEye).  
- Mapping adversarial behavior to **MITRE ATT&CK** techniques.  
- Executing log correlation in **Splunk** and **Suricata** to identify potential anomalies.

---

## ⚙️ Tools and Platforms

| Tool | Purpose | Key Usage |
|------|----------|------------|
| **MITRE ATT&CK Navigator** | Technique mapping | Visualized SolarWinds TTPs (T1584, T1195.002, T1071.004, T1105, etc.) |
| **AlienVault OTX** | Threat intelligence | Collected IOCs (domains, hashes, IPs) linked to SUNBURST |
| **FireEye Threat Intelligence** | APT analysis | Extracted detailed TTP reports and IOC feeds |
| **Suricata** | Intrusion detection | Detected DNS-based C2 and anomalous HTTP/S traffic |
| **Splunk** | Log analysis | Parsed and visualized eve.json network data |
| **ElasticSearch (Optional)** | Data indexing | Queried network logs for pattern-based threat identification |

---

## 🔬 Methodology

### 1️⃣ Intelligence Collection
- Gathered IOCs and TTPs related to the **SolarWinds SUNBURST** campaign via AlienVault OTX and FireEye reports.  
- Created an IOC dataset with IPs, hashes, and domains (e.g., `avsvmcloud[.]com`).  

### 2️⃣ Technique Mapping (MITRE ATT&CK)
- Mapped adversary actions to MITRE techniques using ATT&CK Navigator and spreadsheet layer.  
- Identified **16+ TTPs**, including:
  - `T1584` — Resource Development: Compromise Infrastructure  
  - `T1195.002` — Initial Access: Supply Chain Compromise  
  - `T1071.004` — Command and Control: DNS  
  - `T1105` — Ingress Tool Transfer  
  - `T1027` — Obfuscated Files or Information  

### 3️⃣ IDS + SIEM Execution
- Deployed **Suricata IDS** to monitor network traffic and capture logs into `eve.json`.  
- Imported logs into **Splunk** for advanced search and visualization.  
- Correlated alerts for:
  - DNS queries to known C2 domains  
  - Beaconing or periodic HTTP requests  
  - Suspicious PowerShell executions  

### 4️⃣ Data Correlation and Findings
- Correlated results from Suricata and Splunk to validate threat-hunting hypotheses.  
- Observed:
  - DNS beaconing attempts similar to SUNBURST indicators.  
  - Repeated PowerShell executions indicating potential lateral movement.  
- Fine-tuned rules to reduce false positives (~30% improvement).

---

## 🧾 Deliverables
| File | Description |
|------|--------------|
| [Detailed-Threat-Intelligence-Report.pdf](./Detailed-Threat-Intelligence-Report.pdf) | Full report covering execution, findings, and conclusions |
| [MITRE-TTP-Layer.xlsx](./MITRE-TTP-Layer.xlsx) | ATT&CK Navigator matrix mapping SolarWinds techniques |

---

## 📈 Results & Insights
- Successfully mapped SolarWinds-related **TTPs** and IOCs using MITRE Navigator.  
- Validated the importance of **multi-source threat intelligence** integration.  
- Demonstrated real SOC workflow: data ingestion → detection → correlation → reporting.  
- Reinforced defensive monitoring and incident response capabilities.

---

## 🧠 Skills Demonstrated
- Threat Hunting & Intelligence Correlation  
- SOC Workflow Simulation (IDS + SIEM)  
- MITRE ATT&CK Analysis  
- Log Management & Correlation (Splunk, Suricata)  
- IOC Collection & Validation  
- Incident Reporting and Documentation  

---

## 🚀 Future Improvements
- Automate IOC ingestion using **Python** and OTX API.  
- Integrate **ELK Stack** for centralized visualization.  
- Apply **Machine Learning anomaly detection** for C2 traffic prediction.  
- Expand mapping to include post-exploitation persistence (APT29 behaviors).

---

## 📚 References
- [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/)  
- [AlienVault OTX](https://otx.alienvault.com/)  
- [FireEye / Mandiant Reports](https://www.mandiant.com/)  
- [Suricata IDS](https://suricata.io/)  
- [Splunk Documentation](https://www.splunk.com/)  

---

**Author:** *Devarshi Mahadevwala*  
**Certifications:** ISC² CC | CySA+ (In Progress)  
*Cyber Threat Hunter & Cloud Security Enthusiast*
