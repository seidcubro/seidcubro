## Seid Cubro

Cloud Computing (B.S.) at Wilkes University, December 2026, with minors in Computer Science and Data Science. IT Coordinator at Evercor Facility Management, supporting 40–50 employees across 7 locations. Looking for remote cloud and infrastructure roles starting January 2027.

[seidcubro.com](https://seidcubro.com) · [LinkedIn](https://www.linkedin.com/in/seid-cubro/) · [Resume](https://seidcubro.com/resume.pdf) · [seidcubro754@gmail.com](mailto:seidcubro754@gmail.com)

---

### Projects

**[PriorLine](https://github.com/seidcubro/priorline)**: [priorline.io](https://priorline.io)
A machine learning platform for NFL player props that I built and run alone. It runs in production with no manual steps.
- Five systemd timers on a Linux server handle ingestion, feature builds, weekly retraining of 11 models, grading, and a data-freshness audit that fails the run on stale inputs
- Python, FastAPI, PostgreSQL, scikit-learn, React/TypeScript, Docker Compose, Caddy (TLS), GitHub Actions, Vercel
- Server sized from measured memory: peak ingest cut from 4.2 GB to 3.6 GB, with swap so the daily job can't be killed for running out of memory
- Models chosen by walk-forward cross-validation; 12,000+ predictions graded against real market prices
- 340+ commits

**[IoT Telemetry Platform on AWS EKS](https://github.com/seidcubro/cs361-iot-cloud-telemetry-platform)**
Event-driven sensor pipeline. I was the cloud, infrastructure, and security lead on a two-person team.
- `ESP32 → ingestion → SQS → worker → DynamoDB → API`
- Three containerized Python services, images in ECR, deployed to Amazon EKS
- SQS separates ingestion from storage; ingestion requires an API key; alerts fire on thresholds
- Validated on a local kind cluster with Horizontal Pod Autoscaling, then load-tested with k6 up to 150 concurrent virtual users
- OpenAPI spec, runbook, and troubleshooting guide included

**[Garage Environmental Monitor](https://github.com/seidcubro/Seid-Cubro-Garage-Environmental-Monitoring-System)**
Arduino + DHT11 → Python → MQTT over TLS (HiveMQ Cloud) → MongoDB Atlas → Tableau.

---

### Work: Evercor Facility Management

- Manage IT infrastructure and security for 40–50 employees across 7 locations
- Run virtualized infrastructure on Proxmox, including a PostgreSQL environment with automated ingestion and BI dashboards
- Built Python and REST API integrations that connect business systems, reconcile financial data, and generate scheduled reports
- Carried out network upgrades and a subnet migration
- Handle endpoint protection, patching, encryption, provisioning, and access control across Windows and iOS

---

### Current

- **Senior capstone, RF signal classification:** cloud infrastructure lead on a three-person team with industry stakeholders. I'm designing versioned S3 storage for large datasets, choosing EC2 compute for training, and planning least-privilege IAM and secure lab-to-cloud connectivity.
- **PriorLine:** in season, retraining weekly.

---

### Stack

**Cloud / Infra:** AWS (EKS, ECR, SQS, DynamoDB, S3, EC2, IAM) · Kubernetes · Docker · Linux · systemd · Caddy · Proxmox · GitHub Actions · Vercel
**Languages:** Python · SQL · TypeScript · Bash · PowerShell
**Data / Apps:** PostgreSQL · DynamoDB · MongoDB · FastAPI · React · pandas · scikit-learn
