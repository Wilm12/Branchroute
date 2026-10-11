# ADR: Provisioning Strategy for BranchRoute Phase 1 AWS Foundation
**Status:** Accepted  
**Date:** 2026-10-03  
**Decision Type:** Infrastructure / Production Operations

## Context
BranchRoute production infrastructure is being reconstructed using the existing Platform Engineering AWS account for the initial BranchRoute production setup. The previous AWS account expired and the original production environment is no longer available, but the current reconstruction does not require a newly created dedicated BranchRoute account at this stage.

This decision is subject to the current account-strategy ADR and the shared-account controls defined for BranchRoute production. No AWS resources have yet been created in the Platform Engineering account for this work.

The accepted Phase 1 architecture consists of:

- one AWS VPC;
- one public subnet;
- one Availability Zone;
- one EC2 instance;
- an Internet Gateway;
- a public route table;
- an EC2 security group;
- encrypted EBS storage;
- required IAM configuration; and
- the networking and security boundaries required to operate the EC2 instance.

BranchRoute is intentionally retaining a simple single-EC2 architecture during the initial reconstruction. Multi-AZ infrastructure, load balancing, managed databases, managed caches, and container orchestration are future evolution options rather than current requirements.

The reconstruction plan does not prescribe Terraform or another Infrastructure-as-Code platform as the provisioning mechanism.

The BranchRoute project also has a separate Platform Engineering Laboratory whose purpose includes learning and evaluating infrastructure technologies. Infrastructure tooling decisions for that laboratory should not automatically become architectural requirements for BranchRoute.

The provisioning approach needs to strengthen AWS fundamentals while providing a deliberate path toward repeatability and operational control, without introducing infrastructure complexity that is not currently justified by BranchRoute's requirements.

## Decision
Phase 1 will follow this workflow:

> **Architecture → ADR → AWS Console construction → Validation → Document actual configuration → AWS CLI reproduction → Evaluate IaC → Automate → Review → Commit**

For the initial reconstruction, BranchRoute will use the existing Platform Engineering AWS account subject to the shared-account controls and approval of the account-strategy ADR. The Phase 1 plan remains focused on the approved single-EC2, single-public-subnet, single-AZ architecture and does not select Terraform or another IaC tool for this stage.

The detailed Stage 1/Stage 2 execution remains:

> **Stage 1: Manual AWS Console mastery → Stage 2: AWS CLI reproduction → Evaluate IaC → Automate → Review → Commit**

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

This is not a “click until it works” exercise. For every resource, explain and record:

1. What AWS service is doing.
2. Why BranchRoute needs it.
3. What dependency it has.
4. What the configuration means.
5. What security implication it has.
6. How to validate it.
7. How the same concept maps to AWS CLI and later automation/IaC.

Validate each resource before proceeding and document the actual configuration created. The Console is the first implementation method because deliberately strengthening AWS fundamentals is part of this phase—not because console-only operation is the long-term goal.

#### Stage 2 — Automation

Once the manually created environment works and has been validated, automate the same architecture. The progression within this stage is:

> **Console → AWS CLI → automation/IaC**

First recreate the architecture using AWS CLI commands and compare the result with the manually created environment. Use the comparison to reinforce AWS API and resource relationships and to identify configuration differences. Keep commands/configuration version controlled, reviewed, parameterized where appropriate, documented, and separate from application deployment logic.

Then evaluate whether Terraform or another Infrastructure-as-Code approach is justified. Do not introduce IaC merely because it is common practice. Record any decision to adopt or defer IaC through review.

| Concept | AWS Console | AWS CLI | Later automation |
|---|---|---|---|
| VPC | Create VPC | `aws ec2 create-vpc` | Resource definition |
| Subnet | Create subnet | `aws ec2 create-subnet` | Resource definition |
| Internet Gateway | Create and attach IGW | `aws ec2 attach-internet-gateway` | Resource definition |
| Route | Create route | `aws ec2 create-route` | Resource definition |
| Security group | Configure rules | `aws ec2 authorize-security-group-ingress` | Resource definition |
| EC2 | Launch instance | `aws ec2 run-instances` | Resource definition |
| EBS | Configure storage | Block-device mapping | Resource definition |

This Console-to-CLI-to-automation comparison is the learning loop: it builds AWS engineering intuition rather than memorization of tool-specific resource syntax.

The initial Phase 1 provisioning scope is:

1. AWS account and selected region configuration;
2. VPC;
3. one public subnet;
4. Internet Gateway;
5. public route table and route association;
6. EC2 security group;
7. IAM configuration required for administration and deployment;
8. one EC2 instance;
9. encrypted EBS storage;
10. public addressing where justified;
11. resource tags and naming conventions; and
12. AWS cost controls and monitoring appropriate to the shared Platform Engineering account.

The Phase 1 AWS foundation workflow will not provision or configure the BranchRoute application runtime.

The following remain outside the Phase 1 infrastructure-foundation scope:

- Docker and Docker Compose;
- PostgreSQL;
- Redis;
- Django/Gunicorn;
- Nginx;
- Prometheus;
- Grafana;
- application logging;
- GitHub Actions deployment;
- DNS;
- TLS/HTTPS; and
- application-level configuration.

These will be addressed during the subsequent reconstruction phases.

## Rationale
The accepted architecture is intentionally simple: one EC2 instance, one public subnet, and Docker Compose, with Nginx as the public entry point and other services internal or restricted. A manual build is therefore manageable and gives a direct way to understand the resources and their dependencies.

Starting in the Console strengthens AWS fundamentals. Reproducing the same architecture with AWS CLI then develops repeatability and creates a version-controlled record of resource operations. Comparing both implementations strengthens understanding of AWS API/resource relationships and exposes configuration differences.

Terraform or another Infrastructure-as-Code platform is not introduced solely because it is commonly used for production AWS environments. Evaluate it after the Console and CLI stages, based on actual repeatability, safety, and scale requirements.

If BranchRoute later develops requirements that materially increase infrastructure complexity—such as multiple EC2 instances, multiple Availability Zones, load balancing, managed AWS services, or substantially larger infrastructure—the provisioning strategy can be reassessed through a separate architectural decision.

## Consequences

### Positive

- Builds AWS engineering intuition through deliberate Console implementation and CLI reproduction.
- Validates dependencies and configuration resource by resource.
- Produces an actual configuration record and an automated reproduction for repeatability.
- Infrastructure commands/configuration are version controlled after reproduction.
- Appropriate complexity for the current single-EC2 architecture.
- Defined separation between BranchRoute resources and Platform Engineering Lab resources through naming, tagging, IAM boundaries, networking discipline, and operational controls within the shared account.
- Provides a practical reconstruction mechanism if the environment must be recreated.

### Negative

- AWS CLI reproduction commands require careful maintenance as infrastructure evolves.
- CLI-based provisioning may become less suitable if BranchRoute infrastructure grows substantially.
- Idempotency and safe re-execution must be considered explicitly.
- Manual Console work can be slower and more vulnerable to undocumented drift unless actual configuration is recorded and compared with the CLI reproduction.
- CLI scripts provide less declarative infrastructure management than a mature Infrastructure-as-Code platform.

### Future Evolution
The provisioning strategy must be reassessed if BranchRoute evolves toward:

- multiple Availability Zones;
- multiple EC2 instances;
- Application Load Balancing;
- RDS;
- ElastiCache;
- ECS/EKS;
- larger infrastructure estates;
- multiple environments requiring consistent automated provisioning; or
- infrastructure changes whose complexity makes scripted provisioning difficult to manage safely.

A future Infrastructure-as-Code decision may then be appropriate.

## Constraints
During Phase 1:

- Do not automate the foundation before the Console architecture has been built and validated.
- Do not introduce Terraform or another IaC platform before the Console implementation and AWS CLI reproduction have been reviewed.
- Do not introduce IaC merely because it is common practice; evaluate it against actual requirements.
- Do not assume that Platform Engineering Lab identities, automation, networking, or account settings are appropriate for BranchRoute production administration without explicit review and approval.
- Do not introduce unrelated infrastructure services.
- Do not change the accepted single-EC2 architecture.
- Do not expose PostgreSQL or Redis publicly.
- Do not place production secrets in AWS CLI commands, scripts, or configuration records.
- Do not hard-code sensitive credentials.
- Do not mix application deployment with AWS foundation provisioning.
- Do not modify BranchRoute application functionality as part of this decision.

## Validation
During Stage 1, explain and validate each resource and record the actual configuration. Stage 2 automation is considered successful only when it recreates the accepted architecture and its configuration has been compared with the documented Console implementation.

Phase 1 infrastructure is considered validated only when:

- the VPC exists;
- the public subnet is correctly associated with the intended Availability Zone;
- the Internet Gateway is attached;
- the route table provides the intended internet route;
- the security group permits only the required inbound traffic;
- the EC2 instance is operational;
- EBS storage encryption is enabled;
- required IAM access works;
- resource tags and naming are correct;
- no unintended public services are exposed; and
- AWS costs/resources can be identified and monitored.

The resulting infrastructure must be validated against the accepted Phase 1 BranchRoute architecture before proceeding to the production runtime reconstruction.

## Related Documentation

- `docs/operations/phase-0-production-inventory-and-readiness.md`
- `docs/operations/production-migration-plan.md`
- BranchRoute Phase 1 AWS architecture documentation
- BranchRoute production reconstruction ADR
