# AS91908: Big Data Revision Notes

Welcome to the **Big Data** revision guide for **NZQA NCEA Level 3 (91908)**. These notes are aligned with the 2026 Assessment Specifications and based on the [Computer Science Field Guide (CSFG)](https://www.csfieldguide.org.nz/en/chapters/big-data/).

---

## 1. Characteristics of Big Data (The 3 Vs & Beyond)

Big Data refers to datasets that are too large, fast, or complex to process using traditional relational database systems or single-machine software.

### The Core 3 Vs

* **Volume (Amount):** The sheer quantity of data generated every second (measured in petabytes and exabytes).
  * *Examples:* Millions of global credit card transactions, HD video streaming uploads, satellite imagery.
* **Velocity (Speed):** The rate at which new data is generated, transmitted, and needs to be processed in real time or near-real time.
  * *Examples:* Stock market ticker streams, live sensor feeds from autonomous vehicles, real-time social media posts.
* **Variety (Type):** The diversity of data formats and structures coming from different sources.
  * **Structured:** Tables with strict schemas (e.g., SQL databases, CSVs).
  * **Semi-structured:** Data with tags/markers but no fixed schema (e.g., JSON, XML, log files).
  * **Unstructured:** Raw formats with no predefined model (e.g., videos, audio recordings, raw text, satellite images).

### Additional Dimensions

* **Veracity (Accuracy):** The trustworthiness and quality of the data (e.g., filtering out spam, noise, sensor glitches, or fake accounts).
* **Value (Utility):** The practical insights, operational efficiency, or business benefit derived from analyzing the data.

---

## 2. Generating, Collecting, & Storing Big Data


```

┌─────────────────┐      ┌──────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│ Data Generation │ ───► │ Collection/Ingest│ ───► │ Distributed Store│ ───► │ Data Analysis   │
│ (IoT, Web, Logs)│      │  (Streams, APIs) │      │ (HDFS, Cloud, NoSQL)│    │  (MapReduce, ML)│
└─────────────────┘      └──────────────────┘      └──────────────────┘      └─────────────────┘

```

### Generation Sources
1. **Human-Generated:** Social media posts, search queries, uploaded media, online reviews.
2. **Machine-Generated / IoT:** Smart meters, environmental sensors, GPS trackers, server traffic logs.
3. **Transactional:** E-commerce purchases, banking records, flight bookings.

### Storage & Architecture
Traditional single-server databases fail under Big Data scales. Solutions rely on **Distributed Computing**:
* **Distributed File Systems (e.g., HDFS):** Files are split into blocks and replicated across multiple computer clusters to prevent data loss and speed up access.
* **NoSQL Databases:** Non-relational databases (e.g., Document stores, Key-Value stores) designed to horizontally scale across thousands of servers without requiring a fixed table schema.
* **Cloud Storage & Data Lakes:** Centralized repositories allowing raw data storage in its natural format until needed for processing.

---

## 3. Processing and Analyzing Big Data

Processing vast datasets requires breaking computations into smaller tasks run simultaneously across a cluster.

### Key Processing Techniques
* **Parallel & Distributed Processing (e.g., MapReduce, Apache Spark):**
  * **Map:** Divide the dataset into chunks and process each chunk independently on separate nodes.
  * **Reduce:** Aggregate and combine the results from all nodes into a single summary output.
* **Batch Processing:** Processing large volumes of accumulated data at scheduled intervals (e.g., overnight billing reports).
* **Stream Processing:** Processing incoming data continuously as it arrives in real time (e.g., fraud detection alerts).
* **Machine Learning & Data Mining:** Automated algorithms discovering patterns, anomalies, and correlations within high-dimensional datasets.

---

## 4. Interpretation, Representation, & Visualisation

Data visualization turns raw numbers into human-interpretable insights, but choices in design can introduce bias or misrepresentation.

### Data Display Methods
* **Dashboards & Heatmaps:** Showing geographical distributions or live operational metrics.
* **Graphs & Networks:** Mapping relationships between entities (e.g., social connections, network traffic flows).

### Bias & Display Pitfalls
* **Sampling Bias:** If collected data over-represents a specific group (e.g., survey app used only by smartphone owners), the analysis will lead to flawed conclusions.
* **Visual Misrepresentation:** Truncated axes (not starting graphs at zero), selective time windows, or poor color choices can exaggerate or hide critical trends.
* **Correlation vs. Causation:** Big Data algorithms frequently discover statistical correlations that are purely coincidental or driven by confounding variables.

---

## 5. Big Data Considerations: Privacy, Ethics, & Governance

Big Data brings major societal, legal, and ethical responsibilities.

### 1. Privacy & Consent
* **Data Anonymisation & De-identification:** Removing direct identifiers (names, IDs). *Risk:* Re-identification is often possible when merging multiple large datasets.
* **Surveillance & Tracking:** Continuous location and activity tracking raises fundamental personal privacy questions.

### 2. Algorithmic Bias & Fairness
* Machine learning models trained on historical data reflect historical biases.
* *Example:* An AI hiring tool trained on historical company data may inadvertently downgrade applications from underrepresented demographic groups.

### 3. Data Governance & Security
* **Data Provenance:** Tracking where data originated, how it was modified, and who accessed it.
* **Compliance & Sovereignty:** Regulations (such as the NZ Privacy Act 2020) dictate how personal information must be collected, stored, and protected from breaches.

---

## 6. Overlap with Artificial Intelligence (AI)

Big Data and AI are deeply interdependent in modern computer science:
* **Training Data for AI:** Modern AI models (like Large Language Models and Computer Vision systems) require petabytes of diverse data to train effectively.
* **Automated Data Processing:** AI algorithms are used within Big Data pipelines to clean data, extract structure from raw text/images, and detect complex anomalies faster than human rules allow.

---

## 7. Video Resources & Interactive Demos

* [CS Field Guide: Big Data Chapter](https://www.csfieldguide.org.nz/en/chapters/big-data/)
* [YouTube: What is Big Data? (Computerphile)](https://www.youtube.com/watch?v=7D1CQ_LOizA)
* [YouTube: MapReduce Explained (GOTO Conferences)](https://www.youtube.com/watch?v=cvhKJiAymOU)
* [Interactive Demo: CSFG Big Data Visualisation Tools](https://www.csfieldguide.org.nz/en/chapters/big-data/#visualisation)

```