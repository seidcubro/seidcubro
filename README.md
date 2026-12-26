<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:f87171,100:5eead4&height=170&section=header&text=Seid%20Cubro&fontSize=54&fontColor=05070f&fontAlignY=36" width="100%" alt="Seid Cubro" />

<a href="https://seidcubro.com"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=900&color=5EEAD4&center=true&vCenter=true&width=640&lines=Cloud+and+infrastructure;AWS+%C2%B7+Kubernetes+%C2%B7+Linux+%C2%B7+Python;Built+and+run+priorline.io+solo" alt="Cloud and infrastructure. AWS, Kubernetes, Linux, Python." /></a>

<br />

<a href="https://seidcubro.com"><img src="https://img.shields.io/badge/seidcubro.com-portfolio-5eead4?style=for-the-badge&labelColor=05070f" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/seid-cubro/"><img src="https://img.shields.io/badge/LinkedIn-seid--cubro-f87171?style=for-the-badge&logo=linkedin&logoColor=f87171&labelColor=05070f" alt="LinkedIn" /></a>
<a href="https://seidcubro.com/resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-5eead4?style=for-the-badge&labelColor=05070f" alt="Resume" /></a>
<a href="mailto:seidcubro754@gmail.com"><img src="https://img.shields.io/badge/Email-seidcubro754%40gmail.com-f87171?style=for-the-badge&logo=gmail&logoColor=f87171&labelColor=05070f" alt="Email" /></a>

</div>

<br />

I build and run production systems on AWS, Kubernetes and Linux. IT Coordinator at Evercor Facility Management, with a B.S. in Cloud Computing from Wilkes University (December 2026) and minors in Computer Science and Data Science.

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
- Models chosen by walk-forward cross-validation; 15,000+ predictions graded against real market prices

![Python](https://img.shields.io/badge/Python-05070f?style=flat-square&logo=python&logoColor=5eead4)
![FastAPI](https://img.shields.io/badge/FastAPI-05070f?style=flat-square&logo=fastapi&logoColor=5eead4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-05070f?style=flat-square&logo=postgresql&logoColor=5eead4)
![scikit-learn](https://img.shields.io/badge/scikit--learn-05070f?style=flat-square&logo=scikitlearn&logoColor=5eead4)
![React](https://img.shields.io/badge/React-05070f?style=flat-square&logo=react&logoColor=5eead4)
![TypeScript](https://img.shields.io/badge/TypeScript-05070f?style=flat-square&logo=typescript&logoColor=5eead4)
![Docker](https://img.shields.io/badge/Docker_Compose-05070f?style=flat-square&logo=docker&logoColor=5eead4)
![Caddy](https://img.shields.io/badge/Caddy-05070f?style=flat-square&logo=caddy&logoColor=5eead4)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-05070f?style=flat-square&logo=githubactions&logoColor=5eead4)

### [IoT Telemetry Platform](https://github.com/seidcubro/iot-cloud-telemetry-platform)

Event-driven sensor pipeline on AWS. I was the cloud, infrastructure, and security lead on a two-person team.

```mermaid
flowchart LR
    A[ESP32 sensor] --> B[Ingestion service]
    B --> C[(Amazon SQS)]
    C --> D[Worker]
    D --> E[(DynamoDB)]
    E --> F[REST API]
    F --> G[UI]
```

- Three containerized Python services running on Kubernetes (EKS)
- SQS separates ingestion from storage; ingestion requires an API key; alerts fire on thresholds
- Validated on a local kind cluster with Horizontal Pod Autoscaling, then load-tested with k6 up to 150 concurrent virtual users

![AWS](https://img.shields.io/badge/AWS-05070f?style=flat-square&logo=amazonwebservices&logoColor=f87171)
![Kubernetes](https://img.shields.io/badge/Kubernetes-05070f?style=flat-square&logo=kubernetes&logoColor=f87171)
![SQS](https://img.shields.io/badge/Amazon_SQS-05070f?style=flat-square&logo=amazonsqs&logoColor=f87171)
![DynamoDB](https://img.shields.io/badge/DynamoDB-05070f?style=flat-square&logo=amazondynamodb&logoColor=f87171)
![Docker](https://img.shields.io/badge/Docker-05070f?style=flat-square&logo=docker&logoColor=f87171)
![k6](https://img.shields.io/badge/k6-05070f?style=flat-square&logo=k6&logoColor=f87171)

### RF Signal Classification

Senior capstone with RADX and G2CPU, completed December 2026. I was the cloud infrastructure lead on a three-person team. Our classifier ran live in RADX's real-time signal analyzer at AOC.

- Encrypted, versioned S3 data lake with least-privilege IAM, MFA and CloudTrail logging
- Python CLI for resumable, checksummed transfers that traces any model back to its raw data
- Serverless license API (API Gateway, Lambda, DynamoDB) and a Windows installer that builds the model for the client's GPU

![AWS](https://img.shields.io/badge/AWS-05070f?style=flat-square&logo=amazonwebservices&logoColor=5eead4)
![Python](https://img.shields.io/badge/Python-05070f?style=flat-square&logo=python&logoColor=5eead4)

## Work

IT Coordinator at Evercor Facility Management. I manage the company's IT infrastructure and security, run its virtualized servers and databases, and build the Python automations that connect its business systems.

<br />

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,kubernetes,docker,linux,python,postgres,fastapi,dynamodb&theme=dark" alt="AWS, Kubernetes, Docker, Linux, Python, PostgreSQL, FastAPI, DynamoDB" />

<img src="https://skillicons.dev/icons?i=githubactions,bash,powershell,ts,react,vite,tailwind,vercel&theme=dark" alt="GitHub Actions, Bash, PowerShell, TypeScript, React, Vite, Tailwind, Vercel" />

</div>

<br />

## Activity

<div align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=seidcubro&bg_color=05070f&color=5eead4&line=f87171&point=ffffff&area=true&area_color=5eead4&hide_border=true&radius=12" width="100%" alt="Contribution activity graph" />

<img src="https://streak-stats.demolab.com?user=seidcubro&background=05070f&ring=5eead4&fire=f87171&currStreakLabel=5eead4&sideNums=ffffff&sideLabels=b3b3b3&dates=808080&currStreakNum=ffffff&border=1f2430&stroke=1f2430" height="170" alt="Contribution streak" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=seidcubro&layout=compact&bg_color=05070f&title_color=5eead4&text_color=d4d4d4&border_color=1f2430&card_width=320" height="170" alt="Most used languages" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5eead4,100:f87171&height=90&section=footer" width="100%" alt="" />

</div>


