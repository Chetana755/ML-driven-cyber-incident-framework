
# 🛡️ ML-Driven Cyber Incident Intelligence Framework

An **AI-powered Cyber Threat Intelligence (CTI) framework** designed to automatically collect, enrich, and analyze cyber incident information related to **Indian cyberspace**, with a focus on supporting the protection of **Critical Information Infrastructure (CII)**.

---

## 📌 Problem Statement

Cyber incidents impacting Indian cyberspace are frequently reported across multiple public platforms such as blogs, forums, developer communities, and vulnerability databases.
However, this information is:

* Scattered and unstructured
* Difficult to correlate with known vulnerabilities
* Challenging to analyze in real time

This limits the ability of stakeholders to gain timely and actionable threat intelligence.

---

## 🎯 Objective

To develop a **machine learning–based framework** that:

* Collects cyber incident information from public sources
* Filters real incidents from noise using NLP
* Enriches incidents with known CVE vulnerability data
* Generates structured insights for sectors, severity, and trends

> ⚠️ This system is designed as a **decision-support tool**, not a fully autonomous response mechanism.

---

## 🏗️ System Architecture

```
Public Web Sources + CVE Dataset
            ↓
     Data Collection & Scraping
            ↓
        ML & NLP Processing
            ↓
   Structured Incident Database
            ↓
    Analytics & Visualization
```

---

## 🧠 Machine Learning Components

### 1. CVE Severity Classification

* Model: TF-IDF + Logistic Regression
* Purpose: Classify vulnerabilities into severity levels (Low → Critical)

### 2. Incident Detection

* NLP-based text classification
* Filters true cyber incidents from discussions and noise

### 3. Incident → CVE Mapping

* Text embeddings + cosine similarity
* Links real-world incidents to known CVEs for enrichment

---

## 📊 Data Sources

* **CVE Dataset (Kaggle)** – Public vulnerability data with descriptions and severity
* **Cybersecurity Blogs / News Sites** – Incident reports
* **Developer / Community Platforms** – GitHub issues, forums, discussions

🔒 *Only publicly available data is used. No paid APIs.*

---

## 🗃️ Database Schema (Simplified)

| Field                | Description                    |
| -------------------- | ------------------------------ |
| Incident ID          | Unique identifier              |
| Source Platform      | Origin of the incident         |
| Incident Description | Raw extracted text             |
| Sector               | BFSI, Energy, Telecom, etc.    |
| Mapped CVE           | Related vulnerability          |
| Severity             | Low / Medium / High / Critical |
| Confidence Score     | ML confidence level            |

---

## 📈 Insights Generated

* Sector-wise cyber incident trends
* Vulnerability severity distribution
* Timeline-based attack spikes
* Identification of high-risk vulnerability clusters

Visualized through a lightweight dashboard (Streamlit / Power BI).

---

## ⚙️ Tech Stack

* **Programming Language:** Python
* **Machine Learning:** Scikit-learn, NLP
* **Data Processing:** Pandas, NumPy
* **Web Scraping:** BeautifulSoup / Requests
* **Visualization:** Streamlit / Power BI
* **Database:** CSV / SQLite (Prototype)

---

## 🚀 Feasibility & Impact

### Feasibility

* Open-source datasets
* Lightweight ML models
* Hackathon-ready and scalable

### Impact

* Enhances situational awareness for Indian CIIs
* Enables early identification of emerging cyber threats
* Serves as a foundation for national-scale CTI systems

---

## 🔮 Future Enhancements

* Real-time data streaming
* Additional social media sources
* Advanced APT attribution
* Human-in-the-loop analyst feedback
* Alerting and risk scoring mechanisms



