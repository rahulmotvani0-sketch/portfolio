# 60-Day Proctored Certification Sprint Plan

Adding **2 proctored certifications** is the highest-ROI upgrade for your international DevOps/Cloud/SRE shortlist rate. Your hands-on repos already cover most of the practical objectives.

---

## Sprint 1 (Days 1–14): HashiCorp Certified: Terraform Associate (003)
- **Why First:** Fastest win (~2 weeks) and directly validates your AWS/Azure IaC repos.
- **Exam Focus:**
  - State management (`terraform state`, remote backends, S3 + DynamoDB locking, drift)
  - Modules, variables, outputs, `for_each` vs `count`, workspaces
  - Provisioners, `import`, `moved` blocks, HCP Terraform basics
- **Your Existing Practice Asset:** `aws-serverless-secure-api/terraform/`

---

## Sprint 2 (Days 15–42): AWS Certified Solutions Architect – Associate (SAA-C03) *(or Azure AZ-104)*
- **Why Second:** Most widely filtered cloud credential in international DevOps/Cloud job descriptions.
- **Exam Focus:**
  - VPC networking (subnets, NAT Gateway, VPC endpoints, Transit Gateway, Security Groups vs NACLs)
  - IAM policies, OIDC federation, KMS, Secrets Manager, WAFv2
  - Compute & storage trade-offs (ECS/EKS vs Lambda, ALB vs API Gateway, RDS Multi-AZ vs DynamoDB, S3 lifecycle/encryption)
- **Your Existing Practice Asset:** `aws-serverless-secure-api/` (WAFv2 + OIDC + Lambda + DynamoDB)

---

## Sprint 3 (Days 43–60): CKA (Certified Kubernetes Administrator) *or* LFCS
- **Why Third:** Proves hands-on, performance-based cluster administration under time pressure.
- **CKA Focus:**
  - `kubeadm` cluster upgrades, `etcd` backup & restore, RBAC, NetworkPolicies
  - Pod troubleshooting (`CrashLoopBackOff`, scheduling, affinity, PVC/PV, Ingress, CoreDNS)
- **LFCS Focus (Alternative Quick Win):**
  - You already completed the curriculum—focus 1–2 weeks on timed `systemd`, `lvm`, `iptables`/`nftables`, `ss`, and `journalctl` drills.

---

## Weekly Cadence
- **Mon–Fri (45–60 min/day):** Official exam objectives + hands-on CLI/lab drills (no passive video bingeing).
- **Sat (90 min):** Timed practice exam + review every wrong answer.
- **Sun:** Update portfolio/LinkedIn/resume as soon as the Credly badge is issued.
