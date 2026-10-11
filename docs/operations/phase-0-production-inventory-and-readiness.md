# Phase 0 — Production Inventory & Migration Readiness
**Project:** BranchRoute  
**Migration:** Production infrastructure reconstruction (originally planned for a new AWS account; current account strategy is recorded separately)
**Phase:** 0 — Discovery, Inventory & Readiness  
**Status:** Complete — reconstruction baseline established  
**Date:** 2026-09-18  
**Migration Strategy:** Reconstruct infrastructure, initialize a new database, validate, then configure DNS and go live

> **Change in circumstances:** The previous AWS account expired and the old production environment is no longer available. BranchRoute was not yet operational as a live production platform and had no important production business data requiring migration. This is an infrastructure reconstruction, not a live production server or database migration.

> **Current account strategy and readiness:** The accepted [shared-account ADR](ADR-use-platform-engineering-aws-account-for-branchroute.md) is the authority for the initial reconstruction account: the existing Platform Engineering AWS account. This Phase 0 document preserves the earlier new-account assumption as historical context. No AWS resources have been created for this reconstruction. Before provisioning, complete the ADR’s readiness review for account identity, authorized least-privilege IAM, account policies/restrictions, billing visibility, budgets and cost alerts (which are not hard spending caps), network and operational boundaries, resource naming/tagging, and safeguards against lab cleanup or teardown affecting BranchRoute.

---

## 1. Purpose
Phase 0 establishes a verified understanding of the previously inventoried BranchRoute production environment before infrastructure is created for the reconstruction.

The purpose is to:

- inventory the current production infrastructure;
- understand application, database, cache, networking, monitoring, and deployment dependencies;
- identify production-specific configuration;
- distinguish intentional configuration from environment drift;
- identify migration risks and blockers;
- define the target environment without changing application architecture;
- establish the reconstruction baseline and readiness conditions for initializing and launching the new environment.

No production infrastructure changes were performed as part of Phase 0. The previous AWS production environment is no longer available because the AWS account expired. Phase 0 infrastructure discovery remains valid as source material for reconstructing production; the accepted shared-account ADR determines the current account strategy. The documented AWS, Docker, Nginx, monitoring, deployment, and application configuration does not imply that the old infrastructure still exists or that new infrastructure has been created.

---

## 2. Scope

### Included

- AWS infrastructure
- EC2 host configuration
- Docker and Docker Compose
- PostgreSQL
- Redis
- persistent volumes
- Docker networking
- Nginx
- TLS configuration
- Prometheus/Grafana monitoring
- application runtime
- Celery configuration
- GitHub Actions deployment
- DNS
- backups and recovery
- production configuration drift
- migration risks and prerequisites

### Excluded

Phase 0 does not include:

- application feature development;
- database schema redesign;
- frontend redesign;
- migration execution;
- DNS configuration and go-live;
- production infrastructure modification;
- unrelated security refactoring;
- microservice decomposition;
- architecture redesign.

The migration is an infrastructure/environment transition, not a product redesign.

---

# 3. Previously Inventoried Production Architecture
At the time of the Phase 0 inventory, the production design was a single EC2-based Docker Compose deployment. This is reference configuration for reconstruction, not an available environment to migrate or roll back to.

```
Internet
   |
   v
DuckDNS
   |
   v
EC2
   |
   +-----------------------------+
   |                             |
   v                             v
 Nginx                         Monitoring
   |                             |
   v                             +-- Prometheus
Gunicorn/Django                  +-- Grafana
   |
   +-- PostgreSQL
   |
   +-- Redis
```

The application is currently operated as a modular Django monolith.

The reconstruction will preserve this application architecture.

---

# 4. AWS Infrastructure Inventory

## 4.1 AWS Account
Previously inventoried AWS account (expired; no longer available):

```
Account: 516292808121
IAM user: terra-admin
```

The original reconstruction plan assumed a new AWS account. For the initial reconstruction, use the existing Platform Engineering AWS account as directed by the accepted shared-account ADR, after the required readiness reviews.

---

## 4.2 EC2
Previously inventoried EC2 instance (no longer available):

| Property | Current value |
|---|---|
| Instance ID | `i-0ba67d2cc73fa781c` |
| Name | `sundowns-prod-server` |
| Region | `us-east-1` |
| Availability Zone | `us-east-1a` |
| Instance type | `t3.micro` |
| Private IP | `172.31.13.39` |
| Public IP / EIP | `50.16.120.223` |
| VPC | `vpc-02c1bbc2871093f49` |
| Subnet | `subnet-01f7d60711ab47216` |
| Security group | `sg-0121fc14baa3134c8` |
| Root volume | `vol-0417d47ec1f7d9331` |
| IAM instance profile | None |

---

## 4.3 EBS
Previously inventoried root volume:

- 20 GiB
- gp3
- 3000 IOPS
- `us-east-1a`
- currently unencrypted

### Target requirement
The new production root volume must use encryption.

The existing unencrypted volume will not be copied directly as the target storage configuration.

---

# 5. Network Inventory

## VPC

```
VPC: vpc-02c1bbc2871093f49
CIDR: 172.31.0.0/16
```

## Subnet

```
Subnet: subnet-01f7d60711ab47216
CIDR: 172.31.0.0/20
AZ: us-east-1a
MapPublicIpOnLaunch: true
```

## Internet Gateway

```
igw-01faf9ff1b7680f91
Status: attached / available
```

## Route Table

```
172.31.0.0/16 -> local
0.0.0.0/0     -> Internet Gateway
```

The application operated on a public EC2 subnet in the inventoried environment.

The target environment should retain public access only where required for the web entry point and administrative access.

---

# 6. Previously Inventoried Security Group
The previous security group's inbound rules included:

| Port | Purpose | Current exposure |
|---|---|---|
| 22 | SSH | `0.0.0.0/0` |
| 80 | HTTP | `0.0.0.0/0` |
| 443 | HTTPS | `0.0.0.0/0` |
| 3000 | Grafana | `0.0.0.0/0` |
| 9090 | Prometheus | `0.0.0.0/0` |

Outbound IPv4 traffic is unrestricted.

### Reconstruction finding
The previous security group contained several exposures that should **not** be reproduced in the new environment.

The target environment should:

- restrict SSH access;
- avoid exposing Prometheus publicly;
- avoid exposing Grafana publicly unless explicitly required;
- keep PostgreSQL and Redis internal;
- expose only the required web ports publicly.

These are reconstruction security requirements, not application architecture changes.

---

# 7. Application Runtime
Previously inventoried production application stack:

```
Django
Django REST Framework
Gunicorn
Nginx
PostgreSQL 15
Redis 7
Docker Compose
```

The production application runs inside Docker.

Web container state at the time of inventory:

```
sundowns_app-web-1
Port: 8000
Health: healthy
```

Nginx forwards requests to Gunicorn/Django on the internal Docker network.

---

# 8. Docker Services
Running containers at the time of inventory included:

```
sundowns_app-web-1
sundowns_app-db-1
sundowns_app-redis-1
sundowns_app-nginx-1
sundowns_app-postgres-exporter-1
prometheus
grafana
node-exporter
```

### Important finding
No Celery worker or Celery Beat process was running in the inventoried environment.

Celery exists in the application as a capability, but no production asynchronous workload requiring a worker was confirmed during inventory.

Therefore:

- Redis remains part of the application runtime reconstruction;
- Celery worker/Beat should not be introduced as part of the initial reconstruction without a confirmed workload;
- future asynchronous workloads can activate Celery independently.

---

# 9. Docker Volumes
Persistent Docker volumes include:

```
sundowns_app_grafana_data
sundowns_app_postgres_data
sundowns_app_redis_data
```

PostgreSQL persistent data is mounted at:

```
/var/lib/postgresql/data
```

Redis persistent data is mounted at:

```
/data
```

Grafana persistent data is stored separately.

### Reconstruction decision
PostgreSQL will be provisioned as a new production database in the target AWS environment. Django migrations will establish the database schema. No production database dump, transfer, or restore is required because the platform was not yet operational with important production business data. Historical SQL dumps may exist, but they are not required for reconstruction unless a specific recovery need is identified.

Redis will be created anew; it is not an authoritative application data source to be migrated.

---

# 10. Docker Networking
Previously inventoried Compose network:

```
sundowns_app_default
Type: bridge
CIDR: 172.18.0.0/16
```

Services communicate internally through the Docker network.

The target environment will preserve the same logical service relationships.

---

# 11. Nginx and TLS
The previous Nginx configuration referenced:

```
branchroute.duckdns.org
sundownswpa.duckdns.org
```

HTTP traffic redirects to HTTPS.

HTTPS listens on port 443.

Nginx proxies application traffic to:

```
web:8000
```

Static and media files are served through Nginx aliases.

Previously inventoried TLS certificate paths referenced the old hostname:

```
/etc/letsencrypt/live/sundownswpa.duckdns.org/
```

### Reconstruction decision
The historical hostname will **not** be carried into the reconstructed production environment unless a separate requirement is documented.

Primary production hostname:

```
branchroute.duckdns.org
```

The reconstructed environment will receive a new TLS certificate for the BranchRoute hostname. Old TLS private keys and certificates must not be copied.

---

# 12. DNS
DNS resolution recorded during the previous inventory:

```
branchroute.duckdns.org  -> 50.16.120.223
sundownswpa.duckdns.org  -> 50.16.120.223
```

The previously inventoried production public IP was:

```
50.16.120.223
```

### Reconstruction approach
The old DNS resolution is historical reference only; the old endpoint is unavailable. Configure `branchroute.duckdns.org` for the reconstructed environment only after the application, new PostgreSQL database, HTTPS, monitoring, and critical functionality have been validated. DNS will not be used to switch between two live production environments.

---

# 13. Monitoring
Previously inventoried monitoring stack:

```
Prometheus
Grafana
Node Exporter
PostgreSQL Exporter
Django metrics
```

Prometheus scrape interval:

```
15 seconds
```

Targets in the previous configuration included:

- Node Exporter
- Django application metrics
- PostgreSQL exporter

### Reconstruction decision
Monitoring is part of the production capabilities to reconstruct.

However, the target environment should avoid exposing Prometheus/Grafana directly to the public internet.

---

# 14. CI/CD
Previously inventoried deployment architecture:

```
GitHub
  |
  v
GitHub Actions
  |
  v
SSH
  |
  v
EC2
  |
  +-- git pull origin master
  |
  +-- docker compose build
  |
  +-- docker compose up -d
```

The inventoried production deployment workflow triggered on pushes to `master`.

The workflow performed deployment through SSH and did not use an image registry.

The workflow did not explicitly wait for a post-deployment application health check; it checked running containers with `docker ps`.

### Reconstruction finding
The inventoried deployment mechanism was functional but had operational weaknesses:

- deployment and CI are separate workflows;
- deployment is not explicitly gated on successful CI;
- SSH is used for deployment;
- production currently uses a privileged/root deployment context;
- no explicit post-deployment health gate exists;
- application images are built directly on the production host.

### Target
The reconstruction should preserve deployment functionality while improving security and reliability where practical.

These improvements must not become a reason to expand migration scope unnecessarily.

---

# 15. Production Git State
At the time of the Phase 0 inventory:

```
HEAD == origin/master
```

The inventoried production tree contained four tracked modifications:

```
deploy.sh
docker-compose.prod.yml
nginx/default.conf
sundowns_app/settings/prod.py
```

The differences were investigated.

Findings:

- `deploy.sh`: executable permission change;
- `docker-compose.prod.yml`: production monitoring/exporter configuration;
- `nginx/default.conf`: BranchRoute hostname and related production configuration;
- `sundowns_app/settings/prod.py`: production HTTPS/CSRF configuration.

The differences were traced through Git history and are understood as production/environment configuration rather than unexplained application corruption.

### Important reconstruction decision
These changes should not simply be discarded or blindly copied.

Environment-specific configuration must be reviewed and deliberately reproduced in the target environment.

In particular, the old TLS certificate paths are tied to the previous production environment and must not be copied unchanged.

---

# 16. Application Data
The previously inventoried application used:

```
PostgreSQL
```

BranchRoute was not yet operational as a live production platform and had no important production business data requiring migration. Redis was not identified as an authoritative business-state source.

PostgreSQL will be initialized as a new production database in the target AWS environment. Django migrations/schema will establish its structure.

Historical SQL dumps may exist, but are not required for infrastructure reconstruction unless a specific recovery need is identified. No production data migration or validation against the unavailable old server is required.

---

# 17. Backup and Recovery Finding
This is an operational readiness finding, not a migration blocker.

The existing production cron configuration attempts to execute:

```
./scripts/backup_db.sh
```

from:

```
/home/ubuntu/Sundowns_app
```

However, the referenced backup script does not exist.

The backup log contains repeated failures equivalent to:

```
./scripts/backup_db.sh: not found
```

Therefore the previous automated database backup process was non-functional.

Historical SQL dumps may exist, but they do not constitute current recovery assurance and are not required to reconstruct the platform.

### Operational readiness consequence
The platform was not yet handling important production data, so there is no production dataset that needs recovery from the failed mechanism. Verified automated backups and a tested restore procedure must nevertheless be established before BranchRoute begins handling meaningful production data. This requirement belongs to production operational hardening, not as a blocker to infrastructure reconstruction.

---

# 18. Multiple Production Application Trees
Two application trees were observed on the previous host:

```
/root/Sundowns_app
/home/ubuntu/Sundowns_app
```

The root-owned tree contained the Git production checkout and production Docker configuration at inventory time.

The `/home/ubuntu` tree was an older/secondary copy.

The old host is unavailable, so neither tree is a target runtime dependency. The reconstructed environment should establish a single documented production application location.

---

# 19. Previously Identified Production Risks

| Risk | Status | Reconstruction treatment |
|---|---|---|
| Automated DB backup was broken | Operational readiness finding — not a migration blocker | Establish and test verified automated backups before meaningful production data is introduced |
| Root deployment context | High | Use a dedicated deployment identity rather than root |
| SSH open to internet | High | Restrict SSH access |
| Prometheus publicly exposed | High | Do not expose publicly unless explicitly required |
| Grafana publicly exposed | High | Do not expose publicly unless explicitly required |
| Unencrypted root EBS | High | Encrypt target EBS |
| Old TLS hostname/certificate paths | Medium | Configure `branchroute.duckdns.org`; do not copy old TLS private keys |
| Multiple application trees | Medium | Establish one documented application location |
| CI/CD not explicitly gated | Medium | Improve when practical |
| No explicit deployment health gate | Medium | Add target deployment health checks |
| `latest` monitoring images | Medium | Pin versions as controlled hardening |

---

# 20. Reconstruction Decisions
The following decisions establish the reconstruction baseline for Phase 1.

### Decision 1 — Infrastructure reconstruction
The previous AWS account expired and the old production environment is unavailable. The original reconstruction assumption was to use a new AWS account. The current account strategy for the initial reconstruction is the existing Platform Engineering AWS account, as recorded in the accepted shared-account ADR. Use the source code, Git history, architecture documentation, production configuration, and this Phase 0 inventory as reconstruction references. The old environment is not a live rollback source.

### Decision 2 — Preserve application architecture
BranchRoute remains:

```
Django modular monolith
+
PostgreSQL
+
Redis
+
Docker Compose
+
Nginx/Gunicorn
```

No application architecture redesign is part of this migration.

### Decision 3 — Initialize PostgreSQL as new production infrastructure
Provision a new production PostgreSQL database in the target AWS environment. Django migrations/schema will establish its structure. No production data dump, transfer, or restore is required because no important production business data existed. Historical SQL dumps are optional recovery material only if a specific need is identified.

### Decision 4 — Recreate Redis
Redis will be provisioned for the reconstructed environment; no Redis data migration is required.

### Decision 5 — BranchRoute hostname
The target environment will use:

```
branchroute.duckdns.org
```

as the primary production hostname.

### Decision 6 — Historical hostname excluded

```
sundownswpa.duckdns.org
```

is historical and will not be carried into the reconstructed environment unless a separately documented requirement is approved.

### Decision 7 — Target security improvements
The new environment will improve:

- EBS encryption;
- SSH exposure;
- monitoring exposure;
- separation of public and internal services;
- dedicated deployment identity rather than root;
- HTTPS and environment-specific secrets;
- no copying of old TLS private keys.

### Decision 8 — No feature changes
The migration must not introduce unrelated product or application changes.

---

# 21. Reconstruction Readiness / Required Actions
There is no production PostgreSQL migration prerequisite. PostgreSQL will be provisioned as a new database and its schema established with Django migrations.

Before BranchRoute handles meaningful production data:

- Establish verified automated database backups.
- Establish off-host backup storage.
- Test database restore procedures.

Before go-live:

- New AWS foundation and EC2 operational.
- Docker runtime and production Compose configuration operational.
- BranchRoute deployed and Django migrations applied.
- New PostgreSQL database and Redis operational.
- Nginx operational with a new certificate for `branchroute.duckdns.org`.
- Monitoring, application health checks, and logging operational.
- Critical supporter and branch workflows validated.
- Deployment/application rollback mechanism documented and tested to the extent practical.
- DNS configured only after the reconstructed environment passes validation.

---

# 22. Phase 0 Exit Criteria
Phase 0 — Discovery & Reconstruction Baseline is complete when:

- AWS infrastructure inventoried.
- Network configuration inventoried.
- EC2 configuration inventoried.
- Docker services inventoried.
- Docker volumes inventoried.
- Docker networking inventoried.
- PostgreSQL architecture identified.
- Redis architecture identified.
- Celery production usage assessed.
- Nginx configuration inventoried.
- TLS dependencies identified.
- Monitoring stack inventoried.
- CI/CD deployment flow documented.
- Production Git drift investigated.
- Previous DNS state recorded as historical reference.
- Previous backup failure identified and reclassified as an operational readiness finding.
- Reconstruction strategy defined.
- Target architecture defined.

Creating the AWS environment in the account selected by the accepted shared-account ADR, initializing PostgreSQL, validating BranchRoute, and configuring DNS belong to the execution phases, not Phase 0.

---

# 23. Phase 1 Handoff
Phase 1 begins after the accepted account strategy and required readiness gates have been reviewed; no infrastructure is implied to exist by this handoff.

> **Build the AWS production foundation in the existing Platform Engineering AWS account, subject to the accepted shared-account ADR and readiness gates, using the Phase 0 reconstruction baseline.**

Target baseline:

```
Existing Platform Engineering AWS Account
      |
      v
VPC
      |
      +-- Public web entry
      |
      +-- Application runtime
      |
      +-- Internal PostgreSQL
      |
      +-- Internal Redis
      |
      +-- Monitoring
```

The target environment is a clean reconstruction, not a copy of an available server. It must reproduce the application's required production capabilities while improving identified infrastructure security weaknesses. The previous AWS environment is unavailable and cannot serve as a rollback source; implement rollback at the application/deployment level without over-engineering the initial reconstruction.

---

## 24. Final Phase 0 Assessment
**Phase 0 assessment: COMPLETE — reconstruction baseline ready for Phase 1 planning. This does not indicate AWS account readiness or infrastructure validation.**

The previous production architecture and configuration are sufficiently understood to plan reconstruction of the target AWS environment. The previous AWS account expired and the old environment is no longer available. Phase 0 remains the reconstruction baseline. No AWS resources have been created for this reconstruction; perform and document the account and operational readiness checks before provisioning.

BranchRoute was not yet operational as a live production platform and had no important production business data requiring migration. PostgreSQL will be provisioned as a new production database, with schema established through Django migrations. Verified automated backups and restore testing must be in place before meaningful production data is introduced.

The migration should therefore proceed in this order:

```
Existing Git + Architecture + Infrastructure Inventory
                    |
                    v
              Existing Platform Engineering AWS Account
                    |
                    v
          Reconstruct Infrastructure
                    |
                    v
             Deploy BranchRoute
                    |
                    v
          Initialize PostgreSQL
                    |
                    v
          Validate Production
                    |
                    v
          Configure DNS + TLS
                    |
                    v
                  Go Live
```

**Phase 0 principle:**

> Reconstruct from verified source material. Initialize a new database. Establish backups before meaningful production data is introduced.
