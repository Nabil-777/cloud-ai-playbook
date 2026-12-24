# 12-Week Killer Career Plan: KodeKloud AI (DevOps + Cloud + AI Engineering)

> [!TIP]
> **Target Profile by Week 12:** Full-Stack + Applied AI Engineer who can also **deploy, scale, automate, and monitor production systems on AWS & Kubernetes**. That combination puts you in the top 5% of candidates for Morocco, EU, and US remote roles.

---

## First 10 Minutes (Do Today Before Starting)

- [x] **Turn off Auto-Renewal** in KodeKloud billing settings (verified: **KodeKloud AI** stays active until **Dec 23, 2027**, no automatic renewal).
- [x] **Create one GitHub repo** called `cloud-ai-playbook` -> https://github.com/Nabil-777/cloud-ai-playbook
- [x] **Bookmark KodeKloud Engineer Pro** -> https://engineer.kodekloud.com/practice (also accessible via **Job Sim** in your KodeKloud top nav; all 100 Days of DevOps / Cloud / MLOps tracks unlocked).

---

## The Anti-Forgetting System (Non-Negotiable Rules)

Most developers watch 40 hours of video and forget 80% in 2 weeks. Follow these 4 rules so everything sticks permanently:

1. **One Track at a Time:** Never study Kubernetes, Terraform, and AI in the same week. Finish one block, build something with it, then move on.
2. **The 10-Minute Rule with AI Tutor:** When stuck in a KodeKloud lab, try debugging in the terminal yourself for **10 minutes** first (read error logs, `--help`, `man`). Only ask the AI Tutor after 10 minutes. Struggle = memory.
3. **Friday = Zero New Lessons (Review Day):** Every Friday, re-do **2 past labs from memory** without notes + review your 1-page cheat-sheet for 15 minutes.
4. **Daily Time Split (90 min/day ideal, or 60 min/day minimum):**
   - **30% Learning:** Watch lessons at 1.25x-1.5x speed.
   - **50% Labs:** Complete the KodeKloud interactive labs right after each video.
   - **20% Retention:** Solve **1 KodeKloud Engineer ticket** + write 5 bullet points in your `cloud-ai-playbook` cheat-sheet.
5. **Daily 15-Min Oral + Technical Speaking Drill (FR + EN, Camera ON):** Coding is not the same as explaining out loud under pressure. Never memorize full scripts; use **4 bullet anchors** and speak out loud daily:
   - **Pitch Drill (5 min/day for first 7 days, then weekly):** Record 60s FR + 60s EN on camera using 4 anchors (`1337 + SMI`, `ADS Backend`, `Transcendence Team`, `Cloud/AI Goal`), watch back, and do 1 cleaner take.
   - **Feynman Lab Recap (5 min/day after every lab):** Close the screen and explain the lab out loud (60s FR + 60s EN): what was the problem, what did I do, and *why* does it work?
   - **CV Tech Concept Drill (2x/week, Mon & Thu):** Explain 1 core CV concept out loud in 45s (FR + EN): `JWT`, `ORM/Prisma`, `WebSockets`, `Docker`, `SQL Joins/Indexes`, `REST API`.

---

## Roadmap Overview

```mermaid
flowchart LR
    P1["Weeks 1-3: Linux, Docker & CI/CD"] --> P2["Weeks 4-6: AWS Cloud & Terraform"]
    P2 --> P3["Weeks 7-9: Kubernetes (CKA) & Monitoring"]
    P3 --> P4["Weeks 10-12: AI Playgrounds, LLMOps & Portfolio Launch"]
```

---

## Phase 1 (Weeks 1-3): Linux, Production Docker & CI/CD

**Goal:** Turn your existing apps (`DocuMind RAG` & `JobRadar`) into rock-solid, secure, automated containers.

### Week 1: Linux Essentials + Shell Scripting (Fast Refresh)
- [ ] KodeKloud Course: **Linux Basics / Shell Scripts for Beginners** (skip anything you already mastered at 1337, do ALL the labs).
- [ ] Focus areas: `systemd`, `journalctl`, networking (`ss`, `curl`, `dig`, `iptables`/UFW), permissions, cron, process troubleshooting.
- [ ] Complete **5 KodeKloud Engineer Linux tickets**.
- [ ] Write `linux-cheatsheet.md` (top 25 debugging & networking commands).

### Week 2: Production-Grade Docker
- [ ] KodeKloud Course: **Docker for the Absolute Beginner** + **Docker Certified Associate** (focus on multi-stage builds, networking, volumes, security).
- [ ] Focus areas: slim/distroless images, non-root containers, healthchecks, Docker Compose profiles, build cache optimization.
- [ ] Complete **5 KodeKloud Engineer Docker tickets**.

### Week 3: CI/CD Pipelines (GitHub Actions) + Milestone 1
- [ ] KodeKloud Course: **GitHub Actions** (or **CI/CD fundamentals**).
- [ ] **Portfolio Milestone #1 (Ship to GitHub):** Upgrade **DocuMind RAG**:
  - Multi-stage Dockerfile (cut image size by 50%+, non-root user, `/health` endpoint).
  - GitHub Actions workflow: lint + pytest + build Docker image + Trivy vulnerability scan + push to GHCR.
  - Add a clean CI badge + before/after image size metrics in the README.

---

## Phase 2 (Weeks 4-6): AWS Cloud + Terraform (IaC)

**Goal:** Stop clicking manually in cloud dashboards. Provision real AWS architecture with code (and get 80% ready for the **AWS Solutions Architect Associate** exam).

### Week 4: AWS Core Services (Hands-On in AWS Playground)
- [ ] KodeKloud Course: **AWS Certified Solutions Architect Associate (SAA-C03)** (Part 1: IAM, VPC, Subnets, Security Groups, EC2, ALB, Auto Scaling).
- [ ] Practice every day inside **KodeKloud AWS Playground** (zero risk of surprise AWS bills!).
- [ ] Draw a VPC + Public/Private subnet architecture diagram from memory on Friday.

### Week 5: AWS Data, Serverless & Security
- [ ] KodeKloud Course: **AWS SAA-C03** (Part 2: RDS/PostgreSQL, S3, CloudFront, Route 53, ECS/ECR, Lambda, SQS, CloudWatch, Secrets Manager).
- [ ] Take 1 mock exam on KodeKloud to spot weak areas (don't stress the score yet, just log gaps).

### Week 6: Terraform + Milestone 2
- [ ] KodeKloud Course: **Terraform for Beginners** (providers, variables, state, modules, remote backend).
- [ ] **Portfolio Milestone #2 (Ship to GitHub):** Create a `terraform-aws-saas-infra` repo (using your `JobRadar` or `DocuMind` architecture):
  - Full AWS VPC (public + private subnets, NAT, Security Groups), ALB, ECS Fargate (or EC2), RDS PostgreSQL, S3, CloudWatch alarms.
  - Modular Terraform code (`modules/network`, `modules/compute`, `modules/database`) + `terraform plan` validated in GitHub Actions + architecture diagram in README.
- [ ] *(Optional Decision Point)*: If you score 80%+ on 2 practice exams, book the official **AWS SAA-C03** exam!

---

## Phase 3 (Weeks 7-9): Kubernetes (CKA Track) + Observability

**Goal:** Master the #1 most demanded DevOps skill in remote EU/US jobs and deploy your AI backend on Kubernetes with real monitoring.

### Week 7: Kubernetes Core Concepts
- [ ] KodeKloud Course: **Kubernetes for the Absolute Beginners** (finish 100% of labs).
- [ ] Core objects: Pods, ReplicaSets, Deployments, Services (ClusterIP, NodePort, LoadBalancer), ConfigMaps, Secrets.
- [ ] Complete **5 KodeKloud Engineer Kubernetes tickets**.

### Week 8: Production Kubernetes (CKA Track)
- [ ] KodeKloud Course: **Certified Kubernetes Administrator (CKA)** (focus on Networking, Ingress, PersistentVolumes, RBAC, Troubleshooting, HPA Autoscaling, Helm).
- [ ] Practice cluster troubleshooting labs from memory on Friday.

### Week 9: Monitoring (Prometheus + Grafana) + Milestone 3
- [ ] KodeKloud Course: **Prometheus & Grafana** (metrics, dashboards, alerting).
- [ ] **Portfolio Milestone #3 (Flagship AI + DevOps Project):** **Cloud-Native DocuMind RAG on Kubernetes**:
  - Package DocuMind RAG (FastAPI + pgvector) as a **Helm Chart** with Deployments, Ingress, Secrets, Readiness/Liveness probes, and Horizontal Pod Autoscaler (HPA).
  - Add `/metrics` endpoint (Prometheus) tracking: request latency, retrieval latency, LLM token usage, refusal rate, and error rate.
  - Ship a pre-built **Grafana Dashboard JSON** + screenshots in your README.

---

## Phase 4 (Weeks 10-12): KodeKloud AI Playgrounds, LLMOps & Career Launch

**Goal:** Use your **KodeKloud AI** exclusive playgrounds (AWS AI, NVIDIA AI, K8s AI, MCP, n8n) to add cutting-edge AI Infrastructure & Agentic Automation to your portfolio, then convert it into interviews.

### Week 10: AI Infrastructure & Model Serving (Kubernetes AI / NVIDIA AI / AWS AI Playgrounds)
- [ ] Explore **KodeKloud AI Playgrounds**: AWS AI (Bedrock / SageMaker), NVIDIA AI, and Kubernetes AI.
- [ ] Practice serving an open-source LLM (Ollama / vLLM) inside containers/K8s, measuring tokens/sec, latency, and cost vs hosted APIs.
- [ ] Build a clean comparison table (Open-Source Self-Hosted vs Hosted API: Latency, Cost per 1M tokens, Accuracy on your 30-question DocuMind eval).

### Week 11: MCP, n8n & Agentic DevOps Workflows
- [ ] Use **KodeKloud MCP & n8n Playgrounds** to build an **AI DevOps / Incident Triage Agent** (e.g., reads Kubernetes pod crash logs or GitHub Actions failures, diagnoses root cause via LLM + MCP tools, and posts a structured fix summary).
- [ ] Publish clean repo + 2-minute Loom/screen demo video showing it working live.

### Week 12: Portfolio Polish, Mock Interviews & High-Conversion Applications
- [ ] Update your CV (EN + FR) and `nabilbaghoughi.tech` with your 3 upgraded flagship projects (with real metrics: image size reduction, Terraform modules, K8s Helm + Grafana, LLM eval/cost benchmarks).
- [ ] Re-run **100 Days of DevOps / Cloud** review labs for anything rusty.
- [ ] Run **2 technical mock interviews** (System Design + DevOps + AI RAG architecture) — you can do them right here with me!
- [ ] Target roles: **AI Engineer (Applied AI / LLMOps)**, **Full-Stack + AI Engineer**, and **Cloud / DevOps Engineer** (Morocco + Remote EU/US).

---

## Weekly Scorecard (Check Every Sunday)

| Check | Target |
| :--- | :--- |
| KodeKloud labs completed | 5+ labs / week |
| KodeKloud Engineer tickets | 3-5 tickets / week |
| Friday review done (no new lessons) | 2 old labs redone from memory |
| Cheat-sheet updated (`cloud-ai-playbook`) | 10-15 concise lines added |
| Daily 15-min Oral + Tech Drills (FR + EN) | 5+ camera/voice takes / week |
| GitHub commit on active project | At least 2 meaningful commits |

---

## Suggested Start Right Now (Day 1)

1. Turn off **Auto-Renewal** in KodeKloud settings.
2. Open **Linux Basics** (jump straight to the labs to test your 1337 level and skip easy videos).
3. Solve **1 ticket** in **KodeKloud Engineer Pro**.
4. Create `cloud-ai-playbook` repo on GitHub.
