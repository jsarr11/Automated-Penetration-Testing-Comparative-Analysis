# Comparative Analysis of Advanced Cybersecurity Frameworks

This repository contains the English translation and documentation of a comparative research analysis conducted at the **University of the Aegean** (Academic Year: 2025-26) for the course *Information and Communication Systems Security*. 

The analysis synthesizes defensive Machine Learning paradigms with offensive automated hacking frameworks based on Hierarchical Reinforcement Learning (HRL).

## Referenced Document
The primary source report file for this analysis is referenced verbatim as: 
`Comparative_Report.pdf`

---

## Technical Overview

### 1. First Paper Analysis
* **Title:** *Penetration Testing and Machine Learning-Driven Cybersecurity Framework for IoT and Smart City Wireless Networks* (IEEE Access, 2025)
* **Core Focus:** Proactive edge-layer defense using an **Isolation Forest** algorithm for unsupervised anomaly detection, alongside **SVM** and **XGBoost** for binary and multiclass threat classification.

### 2. Second Paper Analysis
* **Title:** *An Automated Penetration Testing Framework Based on Hierarchical Reinforcement Learning* (MDPI Electronics, 2024)
* **Core Focus:** Mitigating the "curse of dimensionality" in large networks via dual-layered intelligence (**Network Intelligence** & **Host Intelligence**). It introduces Action-Masking, Invalid Action Discrimination, and Optimistic Estimation to stabilize scaling behavior.

### 3. Proposed "Purple Team" Integration
The repository highlights a strategic closed-loop integration framework:
1. **Red Team Engine:** Autonomous exploratory reinforcement learning agents continuously map and exploit paths to generate dynamic, realistic datasets.
2. **Blue Team Engine:** Real-time collection of this attack traffic feeds back into the defensive Unsupervised/Supervised ML models to constantly update signatures against zero-day threats.

---

## Comparative Matrix

| Feature | ML-Driven Framework (Paper 1) | Hierarchical RL Framework (Paper 2) |
| :--- | :--- | :--- |
| **Primary Stance** | Defensive (Blue Team / Detection) | Offensive (Red Team / Penetration) |
| **Target Environment** | Physical IoT Devices (Edge Networks) | Simulated Enterprise Environments (CybORG) |
| **Key Algorithms** | Isolation Forest, SVM, XGBoost | DDQN, Action-Masking, Optimistic Estimation |
| **Evaluation Metric** | 97% Binary Accuracy / 0.99 Multi-class F1 | Stable 14-step convergence across scaling targets |
| **Main Limitation** | Relies on static data updates | Tied to simulated noise-free boundaries |

---

## Translation & Document Index

The complete translated structure includes:
* **Section 1:** First Paper Analysis (Metadata, Preprocessing, Detection Mechanics, and Metrics)
* **Section 2:** Second Paper Analysis (HRL Tiers, Search Space Reduction Mechanisms, and CybORG Benchmarks)
* **Section 3:** Comparison and Integration (Defensive vs. Offensive complementary metrics, Purple Team Loop)
* **Section 4:** Conclusions & Remaining Gaps (Fog Computing overhead, Adversarial AI manipulations, and VANET mobility flaws)

*Reviewers / Authors of the original report: Georgios Mazis & Ioannis Sarris.*