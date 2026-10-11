ADR: Reconstruct BranchRoute Production in a New AWS Account

Status: Accepted (historical record; superseded for current account strategy by ADR: Use the Platform Engineering AWS Account for BranchRoute, accepted 2026-10-10)
Date: 2026-09-30
Decision Type: Infrastructure / Production Operations

This ADR remains preserved as the historical record of the original account-strategy assumption. Its account-strategy assumption was superseded on 2026-10-10 by the accepted shared-account ADR for the initial BranchRoute production reconstruction. The technical and operational context captured in this document remains valid as historical background, but it is not the current authority for account strategy.

Context

The original plan assumed that a live BranchRoute production environment would remain available in the previous AWS account while a replacement was built in parallel.

The previous AWS account expired, and the old production environment is no longer available. BranchRoute was not yet operational as a live production platform and had no important production business data requiring migration.

The important assets that remain available are the source code, Git history, Docker Compose and production Docker configuration, Django production settings, Nginx and monitoring configuration, GitHub Actions deployment configuration, Phase 0 AWS infrastructure inventory, architecture and migration documentation, and historical configuration/operational knowledge.

Decision

Reconstruct BranchRoute production infrastructure in a new AWS account using the existing source code, Git history, architecture documentation, production configuration, and Phase 0 infrastructure inventory as the reconstruction baseline.

The reconstruction will:

- build a new AWS foundation using the documented inventory as reference configuration;
- preserve the BranchRoute Django modular monolith and required production capabilities;
- deploy the application from the available source and reviewed configuration;
- provision a new PostgreSQL production database and establish its schema with Django migrations;
- reconstruct Redis, Nginx/TLS, observability, and deployment capabilities;
- validate critical application and supporter flows before configuring DNS and going live;
- establish application/deployment-level rollback because the old AWS environment is unavailable;
- establish verified automated backups and restore testing before meaningful production data is introduced.

This is infrastructure reconstruction, not a live production server or database migration. It will not be combined with unrelated feature development or architectural redesign.

### Phase 1 AWS architecture decision

Phase 1 will use one EC2 instance in one public subnet, running the BranchRoute Docker Compose stack on a private Docker bridge network. Nginx is the only public application entry point; Django/Gunicorn, PostgreSQL, Redis, Prometheus, Grafana, and exporters remain internal or access-restricted. AWS security groups restrict traffic reaching the instance, while Docker networking separates internal service communication. The Internet Gateway provides VPC connectivity to and from the internet; it is not a firewall.

The single public subnet and single EC2 instance do not provide high availability or multi-AZ resilience. Two Availability Zones, multiple public subnets, load balancing, managed databases/caches, and orchestration are possible future evolution only, subject to justified availability, scale, or operational requirements.

> **Build for the current requirement while preserving a path for future evolution.**

Rationale

### Benefits

- Establishes a clean production baseline.
- Corrects known infrastructure weaknesses during reconstruction.
- Avoids implying or paying for an unneeded multi-AZ/high-availability design in Phase 1.
- Removes dependency on a legacy production database.
- Removes dependency on DNS rollback to an old environment.
- Simplifies initial deployment because no production dataset must be transferred.
- Uses Phase 0 inventory and retained configuration knowledge to make infrastructure reproducible.

### Risks

- There is no live old-environment rollback because the previous AWS environment is unavailable.
- The environment must be reconstructed correctly from retained documentation and configuration.
- Configuration drift must be managed carefully and differences deliberately reviewed.
- Rollback must be implemented at the deployment/application level.
- Operational backups must be established before meaningful production data is introduced.

Architectural Consequences

Positive

Clean production infrastructure baseline in the new AWS account.

Opportunity to correct known infrastructure security weaknesses.

No legacy production database migration dependency.

No DNS rollback dependency on the old environment.

Simpler initial deployment and validation.

Negative

No live old-environment rollback target exists.

The environment must be reconstructed correctly from available source material.

Configuration drift and undocumented differences may create reconstruction risk.

Application/deployment rollback must be defined and implemented.

DNS and HTTPS must be configured and validated for the reconstructed environment.

Secrets and deployment identity must be recreated securely.

Constraints

During reconstruction:

Do not reset or rewrite application history.

Do not combine migration with feature development.

Do not introduce unrelated architectural changes.

Do not expose production secrets.

Do not assume the previous AWS environment or its resources are available.

Do not copy old TLS private keys or production secrets into the reconstructed environment.

Do not introduce unrelated application architecture changes.

Rollback

The previous AWS environment is unavailable and cannot be used as a live rollback target. Rollback must be implemented at the application/deployment level. Initially, this may use the previous Git commit or a previous known-good deployment; it may later use a prior Docker image/version if a registry is introduced. Database migration rollback strategy applies to future schema changes where applicable. Infrastructure recreation through Terraform or other automation can be considered, but should not over-engineer the initial reconstruction.

Validation

The reconstruction must validate critical BranchRoute functionality, including:

Authentication, registration, branch selection, membership, payments, ticketing, transport, branch operations, supporter flows, monitoring, application health, and failure handling.

Infrastructure validation must include the newly initialized PostgreSQL database, Redis, Gunicorn, Nginx, HTTPS, DNS, monitoring, logging, and GitHub Actions. Verified automated backups and restore testing must be established before meaningful production data is introduced. Celery should be validated only if a production workload is enabled.

Related Documentation

docs/operations/production-migration-plan.md

docs/operations/phase-0-production-inventory-and-readiness.md