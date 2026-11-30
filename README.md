<!-- ======================================================
     Replace every Akshat831mehra and https://www.linkedin.com/in/akshat-mehra-9a7ab9222/
     before you commit. Nothing else needs editing to go live.
     ====================================================== -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0b1220,50:0f766e,100:14b8a6&height=230&section=header&text=Akshat%20Mehra&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=40&desc=DevOps%20Engineer%20%7C%20AWS%20%7C%20Kubernetes%20%7C%20Terraform&descSize=18&descAlignY=62" alt="header" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=1000&color=2DD4BF&center=true&vCenter=true&width=760&height=50&lines=Shipping+code+to+production+without+drama;Terraform+%2B+AWS+ECS+%2F+EKS+in+production;On-prem+Kubernetes+%2B+Azure+DevOps+%2B+Jenkins;RHCSA+%7C+RHCE+%7C+Red+Hat+Containers+Specialist" alt="Typing SVG" />
</a>

<p>
  <img src="https://komarev.com/ghpvc/?username=Akshat831mehra&label=Profile%20Views&color=0f766e&style=flat-square" alt="views" />
  <a href="https://www.linkedin.com/in/https://www.linkedin.com/in/akshat-mehra-9a7ab9222/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:akshatmehra831@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Location-Jaipur%2C%20India-0f766e?style=flat-square&logo=googlemaps&logoColor=white" alt="Location" />
  <img src="https://img.shields.io/badge/Open%20to-Collaboration-14b8a6?style=flat-square" alt="Open to collaboration" />
</p>

</div>

---

## 👨‍💻 About Me

```bash
$ whoami
akshat-mehra

$ cat about.txt
role        : DevOps Engineer @ Zentek Infosoft
experience  : 1.4+ years (AWS, Kubernetes, CI/CD, Terraform)
certified   : RHCSA · RHCE · Red Hat Containers Specialist · OCI Foundations · OCI DevOps Professional
education   : B.Tech CSE, The ICFAI University Jaipur (2021 – 2025)
based_in    : Jaipur, India
learning    : Python for automation · Advanced Kubernetes · Cloud networking
```

I build and run the path from commit to production: Terraform-managed AWS infrastructure, CI/CD pipelines, containers, and the monitoring that tells me when something breaks. I like deployments that are repeatable, secure, and easy to roll back.

## 🛠️ What I Do

- ☁️ **Provision AWS with Terraform**: VPC, ALB, ECS Fargate, RDS, ElastiCache, Amazon MQ, Secrets Manager
- ⚙️ **Build CI/CD pipelines** in Azure DevOps, Jenkins, and Bitbucket Pipelines, with SonarQube quality gates
- ☸️ **Run Kubernetes** on-prem and on AWS EKS: Deployments, StatefulSets, Ingress, PVCs, HPA
- 🚀 **Ship safely** with blue-green and rolling deployments, approval gates, and fast rollbacks
- 🌐 **Connect environments**: VPC peering, site-to-site VPN tunnels, and on-prem connectivity
- 📈 **Monitor production** with Prometheus, Grafana, and CloudWatch

## 🧰 Tech Stack

<div align="center">

| Area | Tools |
|---|---|
| ☁️ **Cloud** | AWS (EKS, ECS Fargate, VPC, ALB, Route 53, RDS, ElastiCache, Amazon MQ, ECR, Secrets Manager, CloudWatch) · Azure (Azure DevOps, Key Vault, Azure SQL) |
| 📦 **Containers** | Docker · Kubernetes |
| 🔁 **CI/CD** | Azure DevOps · Jenkins · Bitbucket Pipelines |
| 🏗️ **IaC & Scripting** | Terraform · Ansible · Bash · Python |
| 📈 **Monitoring & Quality** | Prometheus · Grafana · CloudWatch · SonarQube |
| 🗃️ **Data & Messaging** | PostgreSQL · MySQL · MongoDB · Redis · Kafka · RabbitMQ |
| 🐧 **Other** | Linux · Nginx · Apache · Git · SSL/TLS |

<img src="https://skillicons.dev/icons?i=aws,azure,docker,kubernetes,terraform,ansible,jenkins,bitbucket,linux,nginx,apache,prometheus,grafana,postgres,mysql,mongodb,redis,rabbitmq,kafka,bash,python,git&perline=11" alt="Tech stack" />

</div>

## 💼 Experience

| When | Role | What I focus on |
|---|---|---|
| **Aug 2026 – Present** | DevOps Engineer, **Zentek Infosoft** | On-prem Kubernetes (Dev / Pre-Prod / Prod), Azure DevOps and Jenkins pipelines, SonarQube, AWS EKS/ECS, VPN and VPC connectivity |
| **May 2025 – Aug 2026** | DevOps Engineer, **Emizen Tech** | Terraform on AWS (provisioning effort down 70%), Bitbucket Pipelines (deploy time down 40%), blue-green and rolling releases, Prometheus and Grafana |

## 🚀 Featured Projects

### 🚕 Ride-Sharing Platform on AWS ECS Fargate

A microservices ride-sharing platform deployed on ECS Fargate, with the entire AWS setup written in **Terraform**.

**Stack:** `Terraform` `ECS Fargate` `ALB` `RDS PostgreSQL` `ElastiCache` `Amazon MQ` `ECR` `Secrets Manager`

```mermaid
flowchart LR
    U[Users] --> ALB[Application Load Balancer]
    ALB --> S1[ECS Fargate service A]
    ALB --> S2[ECS Fargate service B]
    S1 --> DB[(RDS PostgreSQL)]
    S2 --> DB
    S1 --> C[(ElastiCache)]
    S2 --> MQ[[Amazon MQ]]
    ECR[(ECR images)] -.pull.-> S1
    ECR -.pull.-> S2
    SM[(Secrets Manager)] -.secrets.-> S1
    SM -.secrets.-> S2
```

### ☁️ Azure DevOps CI/CD for a Java Finance Application

A multi-stage **Azure DevOps YAML pipeline** for Java and Node.js apps, with approval gates, artifact versioning, and secrets in **Azure Key Vault**.

```mermaid
flowchart LR
    A[Commit / PR] --> B[Build & Test]
    B --> C[SonarQube Quality Gate]
    C --> D[Versioned Artifact]
    D --> E[Dev]
    E --> F{Approval}
    F --> G[Staging]
    G --> H{Approval}
    H --> I[Production]
    K[(Azure Key Vault)] -.secrets.-> E
    K -.secrets.-> G
    K -.secrets.-> I
```

## 🏆 Certifications & Education

<div align="center">

![RHCSA](https://img.shields.io/badge/RHCSA-Red%20Hat%20Certified%20System%20Administrator-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![RHCE](https://img.shields.io/badge/RHCE-Red%20Hat%20Certified%20Engineer-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Containers](https://img.shields.io/badge/Red%20Hat-Certified%20Specialist%20in%20Containers-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![OCI](https://img.shields.io/badge/Oracle-OCI%20Foundations%20Associate-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![OCI DevOps](https://img.shields.io/badge/Oracle-Cloud%20DevOps%20Professional-F80000?style=for-the-badge&logo=oracle&logoColor=white)

</div>

🎓 B.Tech, Computer Science & Engineering — The ICFAI University, Jaipur (2021 – 2025), CGPA 8.65/10

## 📈 GitHub Stats

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Akshat831mehra&show_icons=true&hide_border=true&count_private=true&bg_color=0b1220&title_color=2dd4bf&icon_color=14b8a6&text_color=cbd5e1" alt="stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Akshat831mehra&layout=compact&hide_border=true&bg_color=0b1220&title_color=2dd4bf&text_color=cbd5e1" alt="top languages" />
  <br/>
  <img src="https://streak-stats.demolab.com?user=Akshat831mehra&hide_border=true&background=0b1220&ring=14b8a6&fire=2dd4bf&currStreakLabel=2dd4bf&sideLabels=cbd5e1&currStreakNum=ffffff&sideNums=ffffff&dates=94a3b8" alt="streak" />
</div>

## 🐍 Contribution Snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Akshat831mehra/Akshat831mehra/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Akshat831mehra/Akshat831mehra/output/github-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/Akshat831mehra/Akshat831mehra/output/github-snake.svg" />
  </picture>
</div>

## 🤝 Let's Connect

Ask me about **Terraform, AWS, Kubernetes, CI/CD pipelines, and Linux**. I'm open to DevOps and cloud collaboration.

<div align="center">
  <a href="https://www.linkedin.com/in/https://www.linkedin.com/in/akshat-mehra-9a7ab9222/"><img src="https://img.shields.io/badge/Connect%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:akshatmehra831@gmail.com"><img src="https://img.shields.io/badge/Email%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</div>

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:14b8a6,50:0f766e,100:0b1220&height=110&section=footer" width="100%" alt="footer" />
