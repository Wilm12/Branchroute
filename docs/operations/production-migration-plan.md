BranchRoute Production Infrastructure Reconstruction Plan

Status: Phase 0 complete — ready for Phase 1
Date: 2026-09-30

1. Purpose

Reconstruct BranchRoute production infrastructure using the existing source code, Git history, architecture documentation, production configuration, and Phase 0 infrastructure inventory as the reconstruction baseline. For the initial reconstruction account strategy, follow the accepted [ADR to use the Platform Engineering AWS account](ADR-use-platform-engineering-aws-account-for-branchroute.md); complete the required readiness checks before provisioning.

The previous AWS account expired and the old production environment is no longer available. BranchRoute was not yet operational as a live production platform and had no important production business data requiring migration. This is infrastructure reconstruction, not a live production server or database migration.

2. Migration Objectives

Preserve the BranchRoute Django modular monolith and required production capabilities.

Reconstruct the required AWS and Docker infrastructure using Phase 0 as reference configuration.

Provision a new PostgreSQL database and establish its schema with Django migrations; do not migrate production data.

Configure HTTPS and `branchroute.duckdns.org` for the reconstructed environment.

Re-establish GitHub Actions deployment, monitoring, logging, and operational readiness.

Implement application/deployment-level rollback because the old AWS environment is unavailable.

3. Migration Principles

Treat the existing Git, architecture, production configuration, and Phase 0 inventory as the reconstruction baseline.

Do not assume old AWS resources or production data remain available.

Initialize PostgreSQL as new production infrastructure; Django migrations establish the schema.

Freeze unrelated feature development during initial reconstruction.

Avoid unrelated architectural changes and microservice decomposition.

Use explicit validation gates.

Establish verified automated backups and restore testing before meaningful production data is introduced.

Implement deployment/application rollback without depending on the old environment; do not over-engineer the initial reconstruction.

4. Reconstruction Target Architecture

BranchRoute
Django modular monolith
        |
        +-- PostgreSQL
        +-- Redis
        +-- Gunicorn
        +-- Nginx
        +-- Monitoring

AWS provides the network, compute, encrypted storage, and security boundaries around this runtime.

Phase 0 reconstruction baseline

Record the exact current configuration:

AWS account and region

EC2 instance(s)

EBS volumes

Elastic IP(s), if applicable

Security groups

IAM users/roles/policies required for deployment

Docker and Docker Compose versions

Compose configuration

PostgreSQL version/configuration

Redis version/configuration

Celery configuration

Nginx configuration

TLS/HTTPS configuration

DuckDNS configuration

GitHub Actions workflows/secrets

environment variables/secrets

static/media storage

backups

monitoring/logging

other AWS resources

5. Reconstruction Phases

Phase 0 — Discovery & Reconstruction Baseline (Complete)

Activities

Document the previous production architecture.

Inventory AWS infrastructure, Docker/runtime configuration, monitoring, deployment, DNS, and production settings.

Identify known security weaknesses and configuration drift.

Establish the reconstruction baseline from source code, Git history, configuration, and architecture documentation.

Exit criteria

Previous production inventory and configuration baseline are documented.

The new migration circumstances and reconstruction decision are documented in the ADR.

Phase 1 — AWS Foundation

Build the Phase 1 foundation in the existing Platform Engineering AWS account, subject to the accepted account-strategy ADR and completion of account/readiness gates. The expired account and old environment are unavailable; there is no parallel environment or traffic migration. No AWS resources have been created for this reconstruction.

### Phase 1 implementation workflow

BranchRoute Phase 1 is a two-stage infrastructure exercise:

```text
Architecture
        |
        v
ADR
        |
        v
Stage 1 — Manual AWS Console mastery
        |
        v
Stage 2 — Automation
        |
        v
Review
        |
        v
Commit
```

#### Stage 1 — Manual AWS Console mastery

Build the exact approved Phase 1 architecture manually through the AWS Console:

```text
AWS Account
        │
        └── VPC
                 │
                 ├── Internet Gateway
                 │
                 └── Public Subnet
                          │
                          ├── Route Table
                          ├── Security Group
                          └── EC2
                                   └── Encrypted EBS
```

This is not a “click until it works” exercise. For every resource, document and understand:

1. What AWS service is doing.
2. Why BranchRoute needs it.
3. What dependency it has.
4. What the configuration means.
5. What security implication it has.
6. How to validate it.
7. How the same concept maps to AWS CLI and later automation/IaC.

Validate each resource before proceeding to the next, and record the actual configuration created. The Console is the first implementation method because deliberately strengthening AWS fundamentals is part of Phase 1.

#### Stage 2 — Automation

After the manual environment works and is validated, automate the same architecture. The progression within this stage is:

> **Console → AWS CLI → automation/IaC**

Recreate the architecture using AWS CLI commands, compare the CLI-created configuration with the manually created environment, and document any differences. Use this comparison to reinforce AWS API/resource relationships. Then evaluate whether Terraform or another IaC approach is justified; do not introduce IaC merely because it is common practice. Keep commands and configuration reviewed, documented, version controlled as appropriate, and separate from application deployment logic.

| Concept | AWS Console | AWS CLI | Later automation |
|---|---|---|---|
| VPC | Create VPC | `aws ec2 create-vpc` | Resource definition |
| Subnet | Create subnet | `aws ec2 create-subnet` | Resource definition |
| Internet Gateway | Create and attach IGW | `aws ec2 attach-internet-gateway` | Resource definition |
| Route | Create route | `aws ec2 create-route` | Resource definition |
| Security group | Configure rules | `aws ec2 authorize-security-group-ingress` | Resource definition |
| EC2 | Launch instance | `aws ec2 run-instances` | Resource definition |
| EBS | Configure storage | Block-device mapping | Resource definition |

This is a deliberate learning loop: understand AWS resources and relationships, then compare how the same architecture is expressed through the Console, CLI, and possible future automation.

The accepted architecture is intentionally simple: one EC2 instance, one public subnet, and Docker Compose, with Nginx as the public entry point and other services internal or restricted. Manual implementation is therefore manageable. The exercise builds AWS engineering intuition rather than memorization of Terraform resources.

The Gate G0–G12 Console build and validation runbook is [Phase 1 AWS Foundation Console Implementation Plan](phase-1-aws-foundation-console-implementation-plan.md). Stage 1 ends after the manual foundation is validated, documented, reviewed, and ready to commit. AWS CLI reproduction and any IaC evaluation follow as Stage 2; they are not prerequisites to completing the Console implementation.

### Phase 1 target architecture

Phase 1 reconstructs a single-EC2 Docker Compose production environment in one public subnet. It does not implement high availability or multi-AZ resilience.

```text
                                                 Internet
                                                        |
                                                        v
                                        Internet Gateway
                                                        |
                                                        v
                                         Public Subnet
                                                        |
                                                        v
                                                   EC2
                                                        |
                                  Docker bridge network
                                                        |
                  +-----------------+----------------+
                  |                 |                |
                  v                 v                v
                Nginx            PostgreSQL        Redis
                  |
                  v
        Gunicorn / Django
                  |
                  +----------------------+
                                                                 |
                                                  Monitoring Stack
```

#### AWS networking layer

```text
Internet
   |
Internet Gateway
   |
Public Subnet
   |
EC2
```

The Internet Gateway provides the VPC's route to and from the internet; it is not a firewall. The EC2 instance is placed in a public subnet because Nginx is the internet-facing application entry point. A public subnet does not make every service on the instance publicly accessible. AWS security groups attached to the EC2 network interface restrict which inbound traffic can reach the instance.

#### Docker networking layer

Inside EC2, Docker provides a private bridge network for application and observability services:

```text
EC2
 |
 +---------------- Docker bridge network ----------------+
 |                                                       |
 | Nginx                                                 |
 | Django / Gunicorn                                     |
 | PostgreSQL                                            |
 | Redis                                                 |
 | Prometheus                                            |
 | Grafana                                               |
 | Exporters                                             |
 +-------------------------------------------------------+
```

Docker services communicate on this internal network by Compose service name, not public IP address. For example, Django connects to `db:5432` and `redis:6379`; Prometheus scrapes exporter/application metrics endpoints; Grafana queries Prometheus. PostgreSQL, Redis, Prometheus, exporters, and application-only ports must not be published for public access.

#### Supporter request path

```text
Supporter
        |
        | HTTPS :443
        v
Internet
        |
        v
Internet Gateway
        |
        v
EC2
        |
        v
Nginx
        |
        v
Gunicorn
        |
        v
Django
        |
        +------> PostgreSQL
        |
        +------> Redis
```

Nginx is the public application entry point and terminates HTTPS. Gunicorn runs the Django application. Django communicates with PostgreSQL and Redis internally over the Docker bridge network.

#### Monitoring and observability

Monitoring is an observability layer, not part of the normal supporter request path:

```text
 Django metrics ----\
 Node Exporter ------+----> Prometheus ----> Grafana
 PostgreSQL Exporter-/
```

Prometheus collects metrics, Grafana visualizes them, Node Exporter exposes host metrics, PostgreSQL Exporter exposes database metrics, and Django/application metrics expose application telemetry. Monitoring administration and endpoints should not be unnecessarily exposed to the public internet.

#### Security boundaries

The EC2 host being in a public subnet does **not** make every Docker service public. This is a layered security model:

| Exposure | Services |
|---|---|
| Public | Nginx over HTTPS (and HTTP only as needed for redirect/certificate validation) |
| Restricted | SSH administration and monitoring administration |
| Internal only | Django/Gunicorn, PostgreSQL, Redis, Prometheus, and exporters |

At the AWS layer, security groups restrict inbound traffic to the EC2 network interface. At the Docker layer, services use the private bridge network; internal service ports are not published to the host or internet. PostgreSQL and Redis must never be publicly exposed.

#### Why one public subnet in Phase 1?

> Phase 1 uses a single public subnet because the current BranchRoute production baseline consists of one EC2 instance. Introducing two Availability Zones and multiple public subnets at this stage would imply a high-availability architecture that is not currently required.

The instance runs in one Availability Zone, so this design does not provide multi-AZ resilience or high availability. The architecture is intentionally designed so that it can evolve toward multi-AZ deployment later if availability, scale, or operational requirements justify it.

#### Future architecture evolution (not Phase 1)

```text
                                 Internet
                                        |
                         Load Balancer
                           /       \\
                          v         v
                   EC2-A      EC2-B
                        AZ-a       AZ-b
```

This is a possible future evolution only, not the Phase 1 implementation. Depending on justified requirements, later options could include multiple EC2 instances, multiple Availability Zones, an Application Load Balancer, separate private application/data subnets, managed PostgreSQL such as RDS, managed Redis such as ElastiCache, or container orchestration such as ECS/EKS. These are not current requirements.

> **Build for the current requirement while preserving a path for future evolution.**

The Phase 1 architecture is intentionally simple, understandable, cost-conscious, production-oriented, secure, operationally observable, and capable of evolving later. Do not introduce infrastructure solely because it appears in a typical enterprise AWS architecture diagram.

Existing Platform Engineering AWS Account
   |
   +-- Region and IAM
          +-- VPC and one public subnet
   +-- Routing and security groups
   +-- EC2 and encrypted EBS
   +-- Required networking

Activities

Establish the AWS account and selected region, then build the approved foundation manually in the AWS Console.

For every resource, answer and record: what AWS service is doing; why BranchRoute needs it; what dependency it has; what its configuration means; what security implication it has; how to validate it; and how the concept maps to AWS CLI/IaC later.

Create and understand the VPC, one public subnet, Internet Gateway, public route table and association, security group, required IAM configuration, EC2 instance, and encrypted EBS. Validate each resource and dependency before proceeding.

Provision one EC2 instance with encrypted EBS and justified public addressing.

Record the actual resource configuration, names/tags, identifiers, and relevant account/region-specific values. Do not record secrets.

After the Console-built environment is working and validated, recreate the same accepted foundation with AWS CLI and compare the result against the documented configuration.

Evaluate whether IaC is justified only after the Console and CLI exercise; do not introduce it solely because it is common practice.

Review the implementation and documentation before committing the approved changes.

Stage 1 exit criteria — Manual AWS Console foundation

AWS foundation and EC2 are operational.

Network, IAM, storage encryption, and security boundaries are validated.

The actual Console-created configuration and resource learning/validation notes are documented.

The Phase 1 Console foundation has passed review and is ready to commit.

Stage 2 exit criteria — Automation

AWS CLI reproduction has been compared against the documented Console implementation.

Automation/IaC evaluation and review are documented; any IaC adoption is justified and separately agreed.

Phase 2 — Production Runtime

Reconstruct the application runtime from source and reviewed production configuration.

Activities

Reconstruct Docker and Docker Compose runtime.

Configure and initialize PostgreSQL; Django migrations establish the schema.

Configure Redis, Django, and Gunicorn.

Configure Nginx, static files, media, and HTTPS/TLS.

Use environment-specific secrets and issue a new certificate; do not copy old TLS private keys.

Do not add Celery worker/Beat without a confirmed production workload.

Run Django checks and verify container health and startup.

Exit criteria

Docker Compose, Django/Gunicorn, new PostgreSQL, Redis, and Nginx work.

Static/media serving and application health checks pass.

HTTPS/TLS configuration is ready for the production hostname.

Phase 3 — Observability

Reconstruct and validate Prometheus, Grafana, Node Exporter, PostgreSQL exporter, Django/application metrics, and logging. Keep Prometheus and Grafana private unless public access is explicitly required.

Exit criteria: monitoring targets, application metrics, logging, and dashboards are operational and not unnecessarily exposed publicly.

Phase 4 — Deployment

Establish GitHub Actions, a dedicated deployment identity, a secure deployment mechanism, deployment health checks, and an application/deployment rollback mechanism.

Rollback may use the previous Git commit, a previous known-good deployment, a previous Docker image/version if a registry is introduced, a database migration rollback strategy where applicable, or infrastructure recreation through Terraform/automation. Do not over-engineer rollback during the initial reconstruction.

Exit criteria: deployments are gated on checks, deployment health is verified, and the application-level rollback procedure is documented and tested to the extent practical.

Phase 5 — Production Validation

Validate the reconstructed environment and critical BranchRoute functionality:

Supporter journey

Authentication; registration; branch selection; membership; payments; ticketing; transport; branch operations; supporter flows; monitoring; application health; and failure handling.

Validate the architecture and critical supporter/branch flows through payments, ticketing, transport, and operational use. Verify monitoring, application health, logging, and failure handling. Establish verified automated backups and restore testing before meaningful production data is introduced.

Exit criteria: critical flows and infrastructure checks pass, operational risks are recorded, and go-live readiness is approved.

Phase 6 — DNS & Go-Live

Configure `branchroute.duckdns.org` after validation. Issue/validate a new TLS certificate, configure Nginx with `server_name branchroute.duckdns.org;`, update DNS, verify HTTPS, and perform final production validation.

Do not carry `sundownswpa.duckdns.org` into the reconstructed environment unless a separate requirement is documented. DNS is configured for the new environment; it is not a switch between two live production environments.

Exit criteria: DNS resolves to the reconstructed environment, HTTPS works, and final production validation passes.

Phase 7 — Operational Hardening

After the reconstructed environment is operational, complete automated backups and restore testing, SLOs, alerting, incident response, disaster recovery, capacity planning, and security hardening.

Exit criteria: operational ownership and follow-up hardening work are documented, with backups and restore procedures verified before meaningful production data is introduced.

6. Validation Gates

Gate

Requirement

G1

Phase 0 reconstruction baseline complete

G2

New AWS foundation operational and security requirements validated

G3

Production runtime, including newly initialized PostgreSQL, operational

G4

Observability and deployment controls operational

G5

Production validation completed

G6

DNS, TLS, and go-live checks completed

G7

Operational hardening plan active, with verified backups before meaningful data

No gate should be skipped without documenting the reason and risk.

7. Risk Management

Risk

Mitigation

No live old-environment rollback

Document and test application/deployment rollback; maintain reproducible infrastructure where practical

Operational data loss after go-live

Establish verified automated backups and test restores before meaningful production data is introduced

DNS/TLS failure

Validate DNS and new certificate before go-live; use application/deployment rollback rather than old-host DNS rollback

HTTPS failure

Validate the new certificate before go-live

Missing environment variables

Complete configuration inventory

Configuration drift

Review source, Git history, production configuration, and Phase 0 inventory; document deliberate differences

Background-job failure

Explicit Redis/Celery validation

Hidden AWS dependency

Complete infrastructure inventory

Deployment failure

Health checks and previous known-good application/deployment rollback

Unexpected costs

Resource inventory and post-migration cost review

8. Security Requirements

Never commit production secrets.

Use least-privilege IAM where practical.

Restrict SSH access and use a dedicated deployment identity rather than root.

Keep PostgreSQL and Redis private; do not unnecessarily expose Prometheus or Grafana.

Use HTTPS and environment-specific secrets; never copy old TLS private keys.

Remove temporary migration credentials afterward.

Secure database backup files.

Never expose PostgreSQL or Redis publicly.

9. Cost Management

Track BranchRoute resources in the shared Platform Engineering AWS account using the approved naming, tagging, cost-visibility, IAM, network, and operational boundaries.

Avoid unnecessary services.

Review EC2, EBS, networking, storage, logging, and monitoring costs during reconstruction.

10. Completion Criteria

The reconstruction is complete when:

BranchRoute runs from the existing Platform Engineering AWS account for the initial reconstruction, subject to the accepted account-strategy ADR and documented review triggers.

The new PostgreSQL database is initialized and Django migrations have completed.

`branchroute.duckdns.org` points to the reconstructed environment.

HTTPS works.

GitHub Actions deployment works.

Redis works; Celery is validated only if a production workload is enabled.

Monitoring/logging work.

Backups work.

Critical supporter workflows pass.

Critical branch workflows pass.

Operational hardening is underway, including verified backups and restore testing before meaningful data is introduced.

Architecture documentation is updated.

Unexpected recurring charges are checked.

11. Related Documentation

Production Architecture

AWS Infrastructure Documentation

Backup and Disaster Recovery Documentation

Incident Response Documentation

Deployment Runbook

Migration ADR