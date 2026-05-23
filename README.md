# Operation Swift Recovery: Cybersecurity Incident Analysis

## 🛡️ Project Overview
This project is a comprehensive forensic analysis of a simulated, multi-vector cyber attack against a financial institution (GlobalTrust Bank). Over a 3-hour window, the bank experienced over 15,500 attack events, including volumetric DDoS traffic and application-layer attacks.

As a simulated Security Operations Center (SOC) analyst, I utilized Python and SQL to structure incident logs, map threat vectors, and translate raw data into strategic, executive-level insights.

## 🛠️ Tools & Technologies

Python (Jupyter Notebooks): Used for data processing, volume trend analysis, and geographic distribution mapping.

SQL: Used to engineer a custom database linking attack logs with affected services and IP threat intelligence.

Data Visualization: Created charts to track attack volume trends and adversary nation concentration.

## 🔍 Key Findings

Coordinated Threat: Identified an adversary coalition heavily utilizing TOR/VPN obfuscation (62% of traffic).

Vulnerability Prioritization: Built a "Danger Score Matrix" highlighting SQL Injections (1.2% bypass rate) as a Critical priority, despite lower overall volume compared to brute force attempts.

Operational Impact: Mapped UTC log data to CST headquarters time to reveal staffing vulnerabilities during the peak attack window (08:00 AM CST).

## 📂 Repository Contents

/sql_scripts: Contains the schema creation and data insertion scripts for the globaltrust_incident database.

/analysis: Contains the primary Jupyter Notebook with the Python-based forensic investigation.

/reports: Includes the raw case study brief and my final Strategic Analysis slide deck.
