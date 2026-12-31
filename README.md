# Hi, I'm Eufronio Baltazar

**Systems Engineer (11+ Years in Tokyo) | Bilingual EN/JP | Mission-Critical Enterprise Integration & Production Support**

I have spent over a decade in Tokyo building, modernizing, and supporting mission-critical electric utility software running on **Linux (RHEL)**, **Apache Tomcat**, and **Windows** as a long-term outsourced partner to **Toshiba Group**.

Working daily in Japanese with project leads while coordinating technical handoffs across bilingual Japanese–Filipino engineering teams, I bridge enterprise business requirements, legacy system modernization, and high-reliability production operations.

---

### Enterprise Engineering Highlights

* **Enterprise Integration & Modernization (`全社連係サーバ`):** Owned basic/detailed design, application development (`Java`, `JSP`, `JavaScript`, `HTML`, `CSS`, `C`, `Shell`), CSV inter-subsystem data exchange, and legacy **IE Mode → Microsoft Edge (Chromium)** web UI migration across grid-constraint, renewable curtailment, and dispatch systems.
* **High-Reliability Production Delivery:** Maintained operator web UIs and backend modules for renewable energy output control, solar forecasting, and automated dispatch; refactored legacy modules prior to AI coding tools to reduce regression risk; executed live on-site production deployments and verification.
* **Quality & Governance:** Daily delivery inside Japanese prime-contractor standards using **Coverity (SAST)** static analysis, **Redmine** defect tracking, schedule estimation, and structured UAT.
* **Standalone Infrastructure & Industrial Controls:** Built `C/C++` grid monitoring and fault-response modules (`Linux`/`Windows`), provisioned environments (`Shell`/`Batch`), and delivered a factory central power monitoring system (`PLC MELSEC-Q` / `GX Works`).

---

### Featured Independent Project

#### [Real-Time Bank Fraud Detection MLOps Platform ($0 FinOps Architecture)](https://github.com/erbaltazar/fraud-detection-mlops)
An end-to-end real-time fraud scoring and explainability platform engineered under a strict **$0.00/month cloud budget** to complement enterprise systems stability with modern cloud-native and fintech operations practices:

* **Cloud-Agnostic IaC & FinOps:** Provisioned raw ARM `k3s` on Oracle Cloud Free Tier (`2 OCPU / 12GB RAM`) via modular Terraform (`HCP` remote state) with Infisical secret sync, offloading stateful workloads to serverless tiers (Neon PostgreSQL, Upstash Redis, Aiven Kafka) and capping Prometheus/Grafana memory to prevent OOM evictions.
* **GitOps & Progressive Delivery:** Automated `linux/arm64` container builds in GitHub Actions (GHCR) deployed through ArgoCD and Argo Rollouts (`10%` canary pause).
* **Decoupled Inference & Async XAI:** Real-time XGBoost scoring via FastAPI, Feast, and MLflow, with high-risk predictions (`prob > 0.85`) asynchronously dispatched via `RedisHuey` to the Groq LLM API (`openai/gpt-oss-20b`, Singapore **MAS FEAT**-aligned prompts) so third-party latency or rate limits never block real-time transactions.

---

### Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Core Production Stack** | Java, JSP, JavaScript, HTML, CSS, C, C++, Linux (RHEL), Apache Tomcat, Windows, Shell, Batch, Coverity (SAST), Redmine, CSV Data Exchange, PLC Ladder (GX Works) |
| **Cloud, DevOps & MLOps (Independent Project)** | Terraform (HCP), Kubernetes (`k3s`), Docker, GitHub Actions, ArgoCD, Argo Rollouts, Prometheus/Grafana, Infisical, Python, FastAPI, MLflow, Feast, XGBoost, Huey, PostgreSQL, Redis, Kafka |
| **Languages** | English (Fluent) · Japanese (Business-Level — 11+ yrs daily work in Tokyo) · Tagalog (Native) |

---

### Open to Opportunities (Starting April 2027)

Looking for **Singapore**, **Metro Manila (Hybrid)**, or **APAC Remote** roles in Banking, Fintech, and Enterprise Infrastructure:
* Enterprise Application / Production Support Engineer (L2/L3)
* Bilingual Systems / Integration / Implementation Engineer (EN/JP)
* Bridge SE / Technical Operations

**Connect:** [LinkedIn](https://www.linkedin.com/in/eufroniobaltazar) · [eufroniobaltazar@gmail.com](mailto:eufroniobaltazar@gmail.com)
