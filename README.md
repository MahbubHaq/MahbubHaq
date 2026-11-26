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

---

### 🛠️ Skills

- **Cloud & IaC:** Terraform, AWS, Linux, systemd, Nginx
- **Security:** PKI, HSM (CloudHSM, PKCS#11), TLS 1.2/1.3, certificate lifecycle, encryption at rest and in transit, secrets hygiene
- **Scripting:** Python, PowerShell, Bash
- **Process:** MOPs, change management, rollback planning, documentation

---

### 📫 Contact

Open to cloud security, PKI and security leadership roles. Contact details are available on request.
