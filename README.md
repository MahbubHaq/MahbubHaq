### Hi, I'm MahbubHaq 👋

**Cloud Security · PKI & HSM · Infrastructure as Code**

I design and automate secure infrastructure, with a focus on cryptographic key management, PKI and TLS, and Terraform on AWS.

---

### 🔐 Featured project

**terraform-aws-demo** · 🔒 *private repository, available for review on request*

An end-to-end AWS environment provisioned entirely with Terraform: a user-management API with a web dashboard, optional CloudHSM-backed PKI and TLS validation tooling.

| Area | What it shows |
|---|---|
| **Infrastructure as Code** | Terraform for the VPC, subnets, routing, EC2, S3, IAM and logging. Repeatable `plan`/`apply`/`destroy`, with a pinned provider lock file. |
| **Network security** | Admin access limited to allow-listed IPs, least-privilege security groups, and private subnets for the HSMs |
| **Key management & PKI** | Optional **AWS CloudHSM** cluster. PKCS#11 key generation (FIPS 140-2/140-3 path) or an AES-256 encrypted software-key mode. CSR and certificate issuance with a SHA-256 manifest. |
| **Verification** | OpenSSL-based checks of key, CSR, certificate and public-key integrity, plus a desktop GUI for certificate requests |
| **TLS** | TLS 1.3 handshake testing and packet-level analysis |
| **Operations** | A full Method of Procedure (pre-checks, implementation, rollback, post-checks, tests), backup automation with systemd timers, and cost controls (pause/resume/destroy) |

**Stack:** Terraform · AWS (VPC, EC2, S3, IAM, CloudHSM) · Python · Flask/Gunicorn · Nginx · OpenSSL · PKCS#11 · PowerShell · Bash

> The source code is private because it contains infrastructure and security details.
> I'm happy to give reviewers temporary access or walk through it live during an interview.
> Showcase: [aws-terraform-cloudhsm-pki](https://github.com/MahbubHaq/aws-terraform-cloudhsm-pki)

---

### 🧩 More projects

| Project | What it shows |
|---|---|
| [**spiffe-spire-lab**](https://github.com/MahbubHaq/spiffe-spire-lab) | Workload identity with SPIFFE/SPIRE on Kubernetes (kind). It is chained to an externally signed subordinate CA (no self-generated roots), uses mutual TLS with SPIFFE-ID authorization, and has a standards-validating PKI form, HTTPS and API-token tests, and 16 automated tests. *Showcase; source private.* |
| [**hpc-monitoring-lab**](https://github.com/MahbubHaq/hpc-monitoring-lab) | HPC monitoring with Prometheus, Alertmanager and Grafana. It covers GPU (DCGM) and Slurm metrics, XDMoD-style usage reporting, facility telemetry (rack power, inlet temperature, coolant loop, PUE), fault-injection scenarios and an end-to-end alert test. *Showcase; source private.* |

---

### 🛠️ Skills

- **Cloud & IaC:** Terraform, AWS, Linux, systemd, Nginx
- **Security:** PKI, HSM (CloudHSM, PKCS#11), TLS 1.2/1.3, certificate lifecycle, encryption at rest and in transit, secrets hygiene
- **Workload identity & containers:** SPIFFE/SPIRE, Kubernetes (kind), Docker, mTLS
- **Observability:** Prometheus, PromQL, Alertmanager, Grafana, node_exporter, DCGM GPU metrics, facility telemetry
- **Scripting:** Python, PowerShell, Bash
- **Process:** MOPs, change management, rollback planning, documentation

---

### 📫 Contact

Open to cloud security, PKI and security leadership roles. Contact details are available on request.
