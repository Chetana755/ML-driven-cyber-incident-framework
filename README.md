
# 🛡️ ML-Driven Cyber Incident Intelligence Framework

An **AI-powered Cyber Threat Intelligence (CTI) framework** that automatically collects, enriches, and analyzes cyber incident information related to **Indian cyberspace**, supporting early awareness for **Critical Information Infrastructure (CII)** protection.

---

## 📌 Problem Statement

Cyber incidents impacting Indian cyberspace are frequently discussed and reported across multiple public online platforms.
However, this information is:

* Distributed across developer forums and social platforms
* Mostly unstructured and noisy
* Difficult to correlate with known vulnerabilities

As a result, timely and actionable cyber threat intelligence remains limited.

---

## 🎯 Objective

To design a **machine learning–based framework** that:

* Scrapes cyber incident data from public platforms
* Identifies real cyber incidents using NLP
* Enriches incidents with CVE vulnerability information
* Generates structured insights for analysis and visualization

> ⚠️ The system acts as a **decision-support tool**, not an automated response system.

---

## 🏗️ System Architecture

```
GitHub + Mastodon + Reddit + CVE Dataset
                    ↓
           Data Scraping & Collection
                    ↓
              ML & NLP Processing
                    ↓
         Structured Incident Database
                    ↓
          Analytics & Visualization
```

---

## 🌐 Data Sources & Scrapers

### 1. GitHub

* Issues, discussions, and repositories related to:

  * Security vulnerabilities
  * Incident disclosures
* Scraped using keyword-based filtering and metadata analysis

### 2. Mastodon

* Public cybersecurity-related posts
* Decentralized social platform useful for early threat signals
* Scraped without paid APIs

### 3. Reddit

* Security and technology subreddits
* Community-driven incident discussions
* Filtered using NLP-based relevance classification

### 4. CVE Dataset (Kaggle)

* Structured vulnerability data
* Used for severity enrichment and incident correlation

🔒 **Only publicly available data is used. No paid APIs.**

---

## 🧠 Machine Learning Components

### 1. Incident Detection

* NLP-based classification
* Distinguishes:

  * Actual cyber incidents
  * Discussions / opinions
  * Irrelevant noise

### 2. CVE Severity Classification

* Model: TF-IDF + Logistic Regression
* Categorizes vulnerabilities into:

  * Low | Medium | High | Critical

### 3. Incident → CVE Mapping

* Text embeddings + cosine similarity
* Enriches incidents with known vulnerability context

---

## 🗃️ Database Schema (Prototype)

| Field            | Description                 |
| ---------------- | --------------------------- |
| Incident ID      | Unique identifier           |
| Source Platform  | GitHub / Mastodon / Reddit  |
| Incident Text    | Extracted content           |
| Sector           | BFSI, Energy, Telecom, etc. |
| Related CVE      | Mapped CVE ID               |
| Severity         | Vulnerability severity      |
| Confidence Score | ML confidence level         |

---

## 📊 Insights Generated

* Sector-wise cyber incident trends
* Severity distribution of related CVEs
* Timeline-based attack spikes
* Identification of high-risk vulnerability clusters

Insights are visualized using a lightweight dashboard.

---

## ⚙️ Tech Stack

* **Language:** Python
* **Scraping:** Requests, BeautifulSoup
* **Machine Learning:** Scikit-learn, NLP
* **Data Processing:** Pandas, NumPy
* **Visualization:** Streamlit / Power BI
* **Database:** CSV / SQLite (Prototype)

---

## 🚀 Feasibility & Impact

### Feasibility

* Open-source datasets only
* Lightweight ML models
* Hackathon-ready implementation

### Impact

* Improves cyber situational awareness
* Enables early identification of emerging threats
* Scalable for national-level CTI systems

---

## 🔮 Future Enhancements

* Real-time data streaming
* Additional OSINT platforms
* Advanced APT attribution
* Analyst feedback loop
* Automated alert generation

