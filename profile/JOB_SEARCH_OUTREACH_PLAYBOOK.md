# Job Search, Outreach & Technical Interview Playbook

Use this playbook alongside your 1-page (`Rahul_Motvani_Resume_1Page_2026.pdf`) and 2-page (`Rahul_Motvani_Resume_2026.pdf`) ATS resumes.

---

## 1. Which Resume to Send?
- **US / UK / EU Startups & Fast Screens:** Send **`Rahul_Motvani_Resume_1Page_2026.pdf`** (1 page, crisp, scannable in 6 seconds).
- **Enterprise / Consulting / Technical Hiring Managers:** Send **`Rahul_Motvani_Resume_2026.pdf`** (2 pages with full project breakdown and credentials).

---

## 2. Role-Tailoring Presets (Top 1/3 of Page 1)
Before applying, swap your **Headline** and reorder the first line of **Technical Skills** to match the Job Description:

1. **AWS / Terraform DevOps Role:**
   - Headline: `DevOps Engineer | AWS, Terraform, Kubernetes (EKS) & GitHub Actions`
   - Lead Skills: `AWS (EKS, ECS, Lambda, IAM, VPC, WAFv2), Terraform, GitHub Actions, Docker, Helm, Prometheus`
2. **Azure / AKS DevOps Role:**
   - Headline: `Azure DevOps Engineer | AKS, Terraform, CI/CD & Cloud Security`
   - Lead Skills: `Microsoft Azure (AKS, Azure Monitor, Key Vault, VNet, RBAC), Terraform, Kubernetes, Helm, Argo CD`
3. **DevSecOps / Cloud Security Role:**
   - Headline: `DevSecOps Engineer | Kubernetes Security, Supply-Chain CI/CD & Cloud IAM`
   - Lead Skills: `Kyverno, Cilium Tetragon (eBPF), Sigstore Cosign, Syft, Trivy, Semgrep, Gitleaks, Checkov, Vault/ESO`
4. **Site Reliability Engineer (SRE) Role:**
   - Headline: `Site Reliability Engineer (SRE) | Kubernetes, Prometheus, Grafana & IaC`
   - Lead Skills: `Prometheus, Grafana, Loki, Alertmanager, SLIs/SLOs, Kubernetes, Argo CD, Terraform, Incident RCA`

---

## 3. Direct Outreach Templates (Send After Every Application)

### A. To a Technical Recruiter (LinkedIn / Email)
```text
Hi [Name], I just applied for the [Role Title] role at [Company].

I have 4+ years across Linux/networking and cloud/DevOps operations (AWS, Azure, Terraform, Kubernetes, GitHub Actions, Prometheus/Grafana), plus open-source reference implementations in K8s admission security and DevSecOps CI/CD.

Portfolio & live demos: https://rahul.techiking.com
GitHub: https://github.com/rahulmotvani0-sketch

Happy to share any details—thanks for taking a look!
```

### B. To an Engineering / Hiring Manager
```text
Hi [Name], I applied for [Role Title] on your team and wanted to share one relevant project directly.

I recently built an open-source Kubernetes Zero-Trust Admission & eBPF reference repo (Kyverno + Cosign + Cilium Tetragon) and a reusable DevSecOps CI/CD template (Semgrep, Trivy, Gitleaks, Syft SBOMs):
https://github.com/rahulmotvani0-sketch/kubernetes-zero-trust-admission-shield

Combined with my hands-on experience in AWS/Azure, Terraform, and EKS/AKS operations, I'd love a quick chat if the team is still interviewing.
```

### C. Connection Notes (≤300 chars) & Follow-Up DMs for HR, CTOs & CEOs

> **Note:** LinkedIn connection notes are capped at **300 characters**. Keep daily invites to **10–15/day** (~100/week limit) and personalize `[Company]` / `[Detail]`.

#### 1. Technical Recruiter / HR
- **Connection Note (214 chars):**
```text
Hi [Name], I'm a DevOps & Cloud Engineer (AWS, Azure, Kubernetes, Terraform, DevSecOps) with 4+ years across systems, networking & cloud automation. Would love to connect and stay on your radar for [Company] roles!
```
- **Follow-Up DM (After Accepting):**
```text
Thanks for connecting, [Name]! I'm exploring DevOps, SRE, and Cloud Infrastructure roles (remote / hybrid).

Here is my portfolio with live architecture & CLI demos: https://rahul.techiking.com
GitHub: https://github.com/rahulmotvani0-sketch

If [Company] has any upcoming Cloud or DevOps openings, I'd love to share my resume.
```

#### 2. CTO / VP of Engineering / Head of Infrastructure
- **Connection Note (243 chars):**
```text
Hi [Name], following [Company]'s engineering work in [cloud/SaaS/AI]. I work on Kubernetes, Terraform, OpenTelemetry SLOs, and eBPF/Kyverno security, and love connecting with engineering leaders building reliable platforms.
```
- **Follow-Up DM (After Accepting):**
```text
Thanks for connecting, [Name]! I'm a DevOps Engineer working across AWS/Azure, Terraform, Kubernetes, and DevSecOps.

I recently open-sourced two reference architectures on K8s admission/eBPF security and OpenTelemetry SLO burn-rate alerting:
https://github.com/rahulmotvani0-sketch/kubernetes-zero-trust-admission-shield

If your team ever needs hands-on help with cloud reliability, CI/CD security, or observability, I'd value a brief chat.
```

#### 3. Startup CEO / Founder (10–100 Person Companies)
- **Connection Note (221 chars):**
```text
Hi [Name], great seeing what you're building at [Company]. I'm a DevOps & Cloud Engineer (AWS, Azure, Kubernetes, Terraform, DevSecOps) who enjoys helping fast-moving SaaS teams ship securely and reliably. Let's connect!
```
- **Follow-Up DM (After Accepting):**
```text
Thanks for connecting, [Name]! Congrats on the momentum at [Company].

I focus on keeping cloud infrastructure fast, secure, and cost-controlled (Terraform IaC, Kubernetes/ECS, GitHub Actions DevSecOps, and Prometheus/OpenTelemetry observability).

Portfolio: https://rahul.techiking.com — if you're scaling infra or hiring in DevOps/SRE, I'd be glad to connect with your team.
```

---

## 4. High-Probability Technical Interview Answers (Panel Trap Questions)

### Q1: Bitbucket Migration & PostgreSQL 10 → 15 Cutover
- **Trap:** *"If it was a 2-hour maintenance window, why call it zero-downtime, and how does an 8-minute rollback work if developers already pushed code?"*
- **Strong Answer:**
  > "It was a planned 2-hour cold-cutover window rather than zero-downtime—we froze writes before running `pg_dumpall` and the final `rsync` delta so there would be zero split-brain corruption during the PostgreSQL 10-to-15 major upgrade. The 8-minute DNS/service rollback script is strictly for pre-open validation failure; once developers resume pushing commits after cutover, rolling back would discard post-cutover writes unless replayed."

### Q2: Vault + External Secrets Operator (ESO) Credential Rotation
- **Trap:** *"ESO updates the Kubernetes `Secret` every 15 minutes, but pods don't reload `envFrom` variables or active DB pools. How do running apps avoid failing when the 1-hour Vault lease expires?"*
- **Strong Answer:**
  > "Environment variables from `envFrom` are static for the pod's lifetime, so rotation requires either mounting the secret as a volume (where kubelet updates the file and the app/connection pooler reloads on change or auth error) or triggering a rolling restart with a controller like Stakater Reloader before the 1-hour TTL expires."

### Q3: Kyverno `failurePolicy` & Tetragon Runtime Enforcement
- **Trap:** *"What happens to HPA scale-ups if Kyverno goes down under `failurePolicy: Fail`, and how do you prevent Tetragon from killing legitimate shell entrypoints?"*
- **Strong Answer:**
  > "Under `failurePolicy: Fail`, unreachable webhooks block new Pod creation—including HPA scale-ups—so in production you run multi-replica Kyverno with a PodDisruptionBudget and exclude `kube-system`/`kyverno` namespaces. For Tetragon, you roll out `TracingPolicy` in audit/alert mode first, scope selectors to specific workload namespaces, and exclude approved maintenance or break-glass namespaces before enabling `Sigkill`."
