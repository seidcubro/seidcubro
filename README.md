<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f87171,100:5eead4&height=170&section=header&text=Seid%20Cubro&fontSize=54&fontColor=05070f&fontAlignY=36" width="100%" alt="Seid Cubro" />

<a href="https://seidcubro.com"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=900&color=5EEAD4&center=true&vCenter=true&width=640&lines=Cloud+and+infrastructure;AWS+%C2%B7+Kubernetes+%C2%B7+Linux+%C2%B7+Python;Built+and+run+priorline.io+solo;Open+to+remote+cloud+roles%2C+January+2027" alt="Cloud and infrastructure. AWS, Kubernetes, Linux, Python." /></a>

<br />

<a href="https://seidcubro.com"><img src="https://img.shields.io/badge/seidcubro.com-portfolio-5eead4?style=for-the-badge&labelColor=05070f" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/seid-cubro/"><img src="https://img.shields.io/badge/LinkedIn-seid--cubro-f87171?style=for-the-badge&logo=linkedin&logoColor=f87171&labelColor=05070f" alt="LinkedIn" /></a>
<a href="https://seidcubro.com/resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-5eead4?style=for-the-badge&labelColor=05070f" alt="Resume" /></a>
<a href="mailto:seidcubro754@gmail.com"><img src="https://img.shields.io/badge/Email-seidcubro754%40gmail.com-f87171?style=for-the-badge&logo=gmail&logoColor=f87171&labelColor=05070f" alt="Email" /></a>

</div>

<br />

Cloud Computing (B.S.) at Wilkes University, December 2026, with minors in Computer Science and Data Science. IT Coordinator at Evercor Facility Management, supporting 40–50 employees across 7 locations. Looking for remote cloud and infrastructure roles starting January 2027.

<br />

## Projects

### [PriorLine](https://github.com/seidcubro/priorline)

<a href="https://priorline.io"><img src="https://img.shields.io/website?url=https%3A%2F%2Fpriorline.io&style=flat-square&label=priorline.io&up_message=live&up_color=5eead4&labelColor=05070f" alt="priorline.io status" /></a>
<img src="https://img.shields.io/github/commit-activity/t/seidcubro/priorline?style=flat-square&label=commits&color=f87171&labelColor=05070f" alt="Commits" />
<img src="https://img.shields.io/github/last-commit/seidcubro/priorline?style=flat-square&label=last%20commit&color=5eead4&labelColor=05070f" alt="Last commit" />
<img src="https://img.shields.io/github/actions/workflow/status/seidcubro/priorline/ci.yml?style=flat-square&label=CI&labelColor=05070f" alt="CI status" />

A machine learning platform for NFL player props that I built and run alone. It runs in production with no manual steps.

```mermaid
flowchart LR
    A[nflverse data] --> B[Features]
    B --> C[11 models<br/>retrained weekly]
    O[Sportsbook lines] --> D
    C --> D[The board]
    D --> E[FastAPI]
    E --> F[priorline.io]
    D --> G[Grading]
    G --> H[Calibration]
    H --> D
```

- Five systemd timers on a Linux server handle ingestion, feature builds, weekly retraining, grading, and a data-freshness audit that fails the run on stale inputs
- Server sized from measured memory: peak ingest cut from 4.2 GB to 3.6 GB, with swap so the daily job can't be killed for running out of memory
- Models chosen by walk-forward cross-validation; 12,000+ predictions graded against real market prices

![Python](https://img.shields.io/badge/Python-05070f?style=flat-square&logo=python&logoColor=5eead4)
![FastAPI](https://img.shields.io/badge/FastAPI-05070f?style=flat-square&logo=fastapi&logoColor=5eead4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-05070f?style=flat-square&logo=postgresql&logoColor=5eead4)
![scikit-learn](https://img.shields.io/badge/scikit--learn-05070f?style=flat-square&logo=scikitlearn&logoColor=5eead4)
![React](https://img.shields.io/badge/React-05070f?style=flat-square&logo=react&logoColor=5eead4)
![TypeScript](https://img.shields.io/badge/TypeScript-05070f?style=flat-square&logo=typescript&logoColor=5eead4)
![Docker](https://img.shields.io/badge/Docker_Compose-05070f?style=flat-square&logo=docker&logoColor=5eead4)
![Caddy](https://img.shields.io/badge/Caddy-05070f?style=flat-square&logo=caddy&logoColor=5eead4)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-05070f?style=flat-square&logo=githubactions&logoColor=5eead4)

### [IoT Telemetry Platform on AWS EKS](https://github.com/seidcubro/cs361-iot-cloud-telemetry-platform)

Event-driven sensor pipeline. I was the cloud, infrastructure, and security lead on a two-person team.

```mermaid
flowchart LR
    A[ESP32 sensor] --> B[Ingestion service]
    B --> C[(Amazon SQS)]
    C --> D[Worker]
    D --> E[(DynamoDB)]
    E --> F[REST API]
    F --> G[UI]
```

- Three containerized Python services, images in ECR, deployed to Amazon EKS
- SQS separates ingestion from storage; ingestion requires an API key; alerts fire on thresholds
- Validated on a local kind cluster with Horizontal Pod Autoscaling, then load-tested with k6 up to 150 concurrent virtual users

![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-05070f?style=flat-square&logo=amazoneks&logoColor=f87171)
![Kubernetes](https://img.shields.io/badge/Kubernetes-05070f?style=flat-square&logo=kubernetes&logoColor=f87171)
![SQS](https://img.shields.io/badge/Amazon_SQS-05070f?style=flat-square&logo=amazonsqs&logoColor=f87171)
![DynamoDB](https://img.shields.io/badge/DynamoDB-05070f?style=flat-square&logo=amazondynamodb&logoColor=f87171)
![Docker](https://img.shields.io/badge/Docker-05070f?style=flat-square&logo=docker&logoColor=f87171)
![k6](https://img.shields.io/badge/k6-05070f?style=flat-square&logo=k6&logoColor=f87171)

### [Garage Environmental Monitor](https://github.com/seidcubro/Seid-Cubro-Garage-Environmental-Monitoring-System)

Arduino + DHT11 → Python → MQTT over TLS (HiveMQ Cloud) → MongoDB Atlas → Tableau.

<br />

## Work: Evercor Facility Management

- Manage IT infrastructure and security for 40–50 employees across 7 locations
- Run virtualized infrastructure on Proxmox, including a PostgreSQL environment with automated ingestion and BI dashboards
- Built Python and REST API integrations that connect business systems, reconcile financial data, and generate scheduled reports
- Carried out network upgrades and a subnet migration
- Handle endpoint protection, patching, encryption, provisioning, and access control across Windows and iOS

<br />

## Current

- **Senior capstone, RF signal classification:** cloud infrastructure lead on a three-person team with industry stakeholders. I'm designing versioned S3 storage for large datasets, choosing EC2 compute for training, and planning least-privilege IAM and secure lab-to-cloud connectivity.
- **PriorLine:** in season, retraining weekly.

<br />

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,linux,python,postgres,fastapi,dynamodb,mongodb&theme=dark" alt="AWS, Kubernetes, Docker, Linux, Python, PostgreSQL, FastAPI, DynamoDB, MongoDB" />

<img src="https://skillicons.dev/icons?i=githubactions,bash,powershell,ts,react,vite,tailwind,vercel,git&theme=dark" alt="GitHub Actions, Bash, PowerShell, TypeScript, React, Vite, Tailwind, Vercel, Git" />

</div>

<br />

## Activity

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=seidcubro&bg_color=05070f&color=5eead4&line=f87171&point=ffffff&area=true&area_color=5eead4&hide_border=true&radius=12" width="100%" alt="Contribution activity graph" />

<img src="https://streak-stats.demolab.com?user=seidcubro&background=05070f&ring=5eead4&fire=f87171&currStreakLabel=5eead4&sideNums=ffffff&sideLabels=b3b3b3&dates=808080&currStreakNum=ffffff&border=1f2430&stroke=1f2430" height="170" alt="Contribution streak" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=seidcubro&layout=compact&bg_color=05070f&title_color=5eead4&text_color=d4d4d4&border_color=1f2430&card_width=320" height="170" alt="Most used languages" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5eead4,100:f87171&height=90&section=footer" width="100%" alt="" />

</div>
