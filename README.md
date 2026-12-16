# Intelligent Network Intrusion Detection and Monitoring System (NIDS)

## Project Overview

This project focuses on building a virtualized Network Intrusion Detection System (NIDS) to detect network attacks, centralize security alerts, and analyze suspicious activities using Artificial Intelligence.

The solution combines network security tools with a Python-based anomaly detection module to support security monitoring and incident investigation.

## Technologies Used

- **VMware Workstation** – Virtualized lab environment
- **pfSense** – Firewall and network segmentation
- **Suricata** – Network Intrusion Detection System
- **EveBox** – Security alert visualization
- **Wazuh** – Centralized security monitoring
- **Python & Scikit-learn** – AI-based anomaly detection
- **Isolation Forest** – Anomaly detection algorithm
- **Streamlit** – Interactive AI dashboard

## Attack Scenarios Tested

- Port Scanning
- SSH Brute Force
- SYN Flood
- Telnet Connection Attempts

All four scenarios were successfully detected during testing.

## AI-Based Anomaly Detection

The AI module analyzes Suricata alerts using the Isolation Forest algorithm.

- Total alerts analyzed: **1,000**
- Normal events: **950**
- Anomalous events: **50**

The module also provides explanations and recommendations to help administrators investigate suspicious events.

**Note:** The AI module supports security analysis and decision-making. It does not automatically block network traffic.

## Project Structure

The repository contains the AI module, configuration examples, architecture diagrams, screenshots, and project documentation.

## Project Context

Academic Cybersecurity Project — 2026

