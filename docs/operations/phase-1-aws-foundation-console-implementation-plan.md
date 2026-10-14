# BranchRoute — Phase 1 AWS Foundation Console Implementation Plan

**Status:** Implementation runbook — Console stage  
**Scope:** Stage 1 — Manual AWS Console mastery  
**Architecture:** One VPC, one public subnet, one Availability Zone, one EC2 instance  
**Region:** `us-east-1`

> This runbook describes the manual AWS Console implementation only. Do not use it as permission to create resources before Gate G0 and Gate G1 pass. AWS CLI reproduction and any automation/IaC evaluation belong to Stage 2, after the Console-built environment is operational and validated.

---

## Phase 1 objective

Build and validate only the AWS foundation:

```text
AWS Account
    │
    └── us-east-1
          │
          └── VPC 10.20.0.0/16
                │
                ├── Internet Gateway
                │
                └── Public Subnet 10.20.1.0/24
                      │
                      ├── Public Route Table
                      ├── Security Group
                      └── EC2
                            └── Encrypted EBS
```

The subnet and instance will use one selected Availability Zone in `us-east-1`. This is a single-instance design, not a highly available or multi-AZ architecture.

Nothing from the BranchRoute application runtime is deployed in Phase 1. Do not install Docker or Docker Compose, PostgreSQL, Redis, Django/Gunicorn, Nginx, Prometheus, or Grafana as part of this foundation build.

The Console exercise is not “click until it works.” For every resource, record what the AWS service does, why BranchRoute needs it, its dependencies, what the configuration means, its security implications, how to validate it, and how the concept maps to AWS CLI and possible later automation/IaC.

## Phase 1 mandatory resource tagging convention

Apply these five exact, case-sensitive key/value pairs to every BranchRoute Phase 1 AWS resource that supports tagging:

| Tag key | Required value |
|---|---|
| `Project` | `BranchRoute` |
| `Environment` | `production` |
| `Owner` | `BranchRoute` |
| `ManagedBy` | `aws-console` |
| `CostCenter` | `branchroute-production` |

Keep the existing resource-specific `Name` tags and naming conventions in this runbook; they are separate from these five canonical tags. Do not substitute tag key/value casing or add other mandatory tag keys without an approved change.

Apply the five tags to taggable foundation resources: the VPC, subnet, Internet Gateway, route table, security group, EC2 instance, EBS volume(s), and Elastic IP if one is separately approved. Use tag-on-create when the relevant AWS API and Console workflow expose that capability. The EC2 APIs support tag specifications at creation for these resource types where offered; verify the individual Console form/resource operation rather than assuming all resources share the same tagging workflow.

Some configuration values and relationships are not separate taggable resources in this plan: the selected Availability Zone, CIDR values, VPC DNS attributes, route entries, and subnet/route-table associations. Tag the containing AWS resource where supported and record these configuration values in the actual configuration evidence. Do not imply that an individual route, association, or attribute has received the five tags.

If the Console workflow only permits tagging a supported resource immediately after creation, apply the five tags before continuing to the next provisioning gate and verify each key/value in the resource details. Record any resource-specific inability to tag and stop for review rather than claiming compliance. `ManagedBy=aws-console` describes this initial Console-first stage; if a later approved phase changes resource management to AWS CLI, Terraform, or another automation mechanism, review and update this tag convention through the appropriate approval process. This does not select IaC or change the current workflow.

---

# Gate G0 — Pre-flight: account and region safety

Before creating anything, sign in to the AWS Console using the approved BranchRoute account context in the existing Platform Engineering AWS account.

Verify in the Console:

- the account ID is the intended BranchRoute account context in the existing Platform Engineering AWS account and not the expired/previous account;
- the signed-in IAM identity is the intended authorized administrator/operator for BranchRoute;
- the selected region is `us-east-1`;
- billing visibility, budgets and cost alerts, account-level policies/restrictions, quotas, and cost visibility are reviewed before provisioning (budgets and alerts are not guaranteed spending caps);
- shared-account network and operational boundaries, BranchRoute resource naming/tagging, and safeguards against lab cleanup or teardown affecting BranchRoute resources are reviewed;
- the account and region selectors show the expected context;
- no BranchRoute Phase 1 resources have already been created unexpectedly in the shared account or another account/region.
- no AWS resources have been created yet in the approved BranchRoute account context for this reconstruction phase.

Do not put passwords, access keys, private keys, or other credentials in this runbook or the configuration record.

### Gate G0 — Account safety

**Pass only if:**

- the AWS account ID is confirmed as the approved BranchRoute account context in the existing Platform Engineering AWS account;
- the IAM identity is confirmed as authorized;
- the selected region is `us-east-1`;
- billing visibility, budgets and cost alerts, cost controls, account-level policies/restrictions, and relevant quotas have been reviewed (budgets and alerts are not guaranteed spending caps);
- shared-account network and operational boundaries, resource naming/tagging, and safeguards against lab cleanup or teardown affecting BranchRoute have been reviewed;
- resource state has been checked so there are no accidental BranchRoute foundation resources elsewhere.

**Do not proceed if this gate fails.**

---

# Gate G1 — Confirm the specification and open decisions

Record and confirm the specification before creating resources:

| Resource/property | Approved value |
|---|---|
| Region | `us-east-1` |
| VPC CIDR | `10.20.0.0/16` |
| Public subnet CIDR | `10.20.1.0/24` |
| Availability Zone | One available AZ in `us-east-1`, selected and recorded |
| VPC name | `branchroute-prod-vpc` |
| Subnet name | `branchroute-prod-public-1a` (adjust suffix if another AZ is selected) |
| Internet Gateway name | `branchroute-prod-igw` |
| Route table name | `branchroute-prod-public-rt` |
| Security group name | `branchroute-prod-ec2-sg` |
| EC2 instance name | `branchroute-prod-app-01` |
| Architecture | One EC2 instance, one public subnet, one AZ |
| Root EBS | Encrypted gp3; proposed starting size 30 GiB, confirm before launch |
| Instance type | `t3.small` is a starting capacity target, subject to account availability and cost review |

Confirm before Gate G6 how SSH administration will work and what restricted source CIDR or alternative access method will be used. If SSH will be allowed from a fixed administrator IP, record it as `SSH_CIDR=<restricted-address>/32` in the non-secret configuration record.

**Do not use `0.0.0.0/0` for SSH. Do not create the security group until the administration method and allowed source are decided.** If the decision is not ready, stop at Gate G1/G6 and resolve it before continuing.

Before any resource creation, confirm the applicable account-level restrictions, authorized administration path, billing visibility, and cost controls for the shared Platform Engineering account have been reviewed and approved.

### Gate G1 — Specification check

Pass if the values above match the accepted Phase 1 architecture, the selected AZ is available in `us-east-1`, the sizing/cost assumptions are approved, and no scoped resources have been created accidentally. Record any approved value changes before continuing.

---

# Gate G2 — Create the VPC

In the AWS Console, open **VPC → Your VPCs → Create VPC** and create a VPC with:

- Name tag: `branchroute-prod-vpc`;
- IPv4 CIDR: `10.20.0.0/16`;
- no IPv6 CIDR unless separately approved;
- DNS resolution enabled;
- DNS hostnames enabled;
- all five tags in the canonical Phase 1 mandatory resource tagging convention above.

Record the VPC ID and the exact DNS and tag settings in the configuration record. If any required tag is applied after VPC creation because of the selected Console workflow, apply and validate it before proceeding.

### Validate in the Console

Open the VPC details and confirm:

- the VPC is available;
- the CIDR is `10.20.0.0/16`;
- DNS resolution is enabled;
- DNS hostnames are enabled;
- the Name tag and all five canonical mandatory tags are present with exact case-sensitive values.

### Gate G2

Pass only when the VPC exists and all configuration above has been verified.

---

# Gate G3 — Create and attach the Internet Gateway

In **VPC → Internet Gateways**, create an Internet Gateway named `branchroute-prod-igw`, apply all five canonical mandatory tags, and attach it to the VPC created at G2. Use tag-on-create if exposed by the Console; otherwise tag the gateway immediately after creation and validate before proceeding.

### Validate in the Console

Confirm the Internet Gateway state is **Attached**, the attached VPC ID matches the BranchRoute VPC, and its Name plus five canonical mandatory tags have the exact expected values.

### Gate G3

Pass only when the Internet Gateway is attached to the correct VPC.

> The Internet Gateway provides VPC connectivity to and from the internet. It is not a firewall or security boundary; route tables and security groups have separate roles.

---

# Gate G4 — Create the single public subnet

First inspect the available Availability Zones in `us-east-1` in the Console. Select one available AZ and record it. The proposed name uses `1a`; change the name suffix if the selected AZ differs.

In **VPC → Subnets → Create subnet**, create exactly one subnet with:

- VPC: the BranchRoute VPC;
- Availability Zone: the selected `us-east-1` AZ;
- IPv4 subnet CIDR: `10.20.1.0/24`;
- Name tag: `branchroute-prod-public-1a` (or the recorded AZ-specific name);
- Map public IPv4 on launch: enabled;
- all five canonical mandatory tags from the Phase 1 tagging convention above.

### Validate in the Console

Confirm:

- the subnet belongs to the correct VPC;
- the CIDR is `10.20.1.0/24`;
- it is in the selected single AZ;
- public IPv4 auto-assignment is enabled;
- its Name tag and all five canonical mandatory tags have the exact expected values;
- exactly one Phase 1 public subnet is being created.

### Gate G4

Pass only when the subnet matches the specification and the one-public-subnet design remains intact.

---

# Gate G5 — Create and associate the public route table

In **VPC → Route Tables**, create `branchroute-prod-public-rt` in the BranchRoute VPC and apply all five canonical mandatory tags. If tags cannot be entered in the create flow, apply and validate them immediately after creation. Route entries and the subnet association are configuration of the route table and subnet, not additional resources to which this runbook applies the mandatory tags independently.

Add the route:

| Destination | Target |
|---|---|
| VPC CIDR `10.20.0.0/16` | `local` (created automatically) |
| `0.0.0.0/0` | BranchRoute Internet Gateway |

Associate this route table with the single public subnet.

### Validate in the Console

Confirm:

- the local route for `10.20.0.0/16` exists;
- the default route `0.0.0.0/0` targets the BranchRoute Internet Gateway and is active;
- the BranchRoute public subnet is explicitly associated with this route table; and
- the route table Name tag and five canonical mandatory tags are present and exact.

### Gate G5

Pass only when both routes are correct and the subnet association is verified.

---

# Gate G6 — Create the EC2 security group

**Stop here if the SSH administration source/method has not been decided.** Do not use `0.0.0.0/0` for SSH.

In **VPC → Security Groups**, create `branchroute-prod-ec2-sg` in the BranchRoute VPC, apply the existing Name tag and all five canonical mandatory tags, and add only approved inbound rules:

| Port | Purpose | Allowed source |
|---|---|---|
| 80/TCP | HTTP redirect and/or certificate validation, if required | `0.0.0.0/0` |
| 443/TCP | Public HTTPS entry point for Nginx | `0.0.0.0/0` |
| 22/TCP | SSH administration, only if SSH is the approved method | Restricted administrator CIDR only |

Do not add inbound rules for PostgreSQL `5432`, Redis `6379`, Django/Gunicorn `8000`, Prometheus `9090`, Grafana `3000`, or exporter ports. Review outbound rules and record the intended policy; do not treat a security group as a substitute for Docker network isolation.

### Validate in the Console

Review the security group inbound and outbound rules. Confirm there is no broad SSH rule, no public application/database/cache/monitoring port, and the security group Name plus five canonical mandatory tags are present. Do not assume individual security-group rule objects use the same tag-on-create operation as the security group; their permissions and tagging support are outside this tag checklist unless separately documented.

### Gate G6

Pass only when the administration method is approved, SSH is restricted if enabled, and only the required public web traffic is allowed.

---

# Gate G7 — Select and validate the AMI and instance type

In **EC2 → Launch instance**, select a current supported Ubuntu LTS AMI for `us-east-1`. Do not reuse an AMI ID from the expired AWS account or hard-code an unverified AMI identifier into documentation.

Record the AMI name, publisher, release, and ID selected. Confirm that `t3.small` is available and that its expected cost and capacity are acceptable; change only through an explicit recorded decision.

### Gate G7

Pass only when the AMI publisher/release is verified, the AMI is available in the selected region, and the instance type is approved.

---

# Gate G8 — Confirm administrative access and key handling

Confirm the access method before launching the instance:

- use the approved restricted SSH method/key pair, or
- use another approved administrative access mechanism if selected.

If creating or using an EC2 key pair, verify it is approved for the BranchRoute account context in the existing Platform Engineering AWS account, store its private material securely outside source control, and confirm the local file is ignored by Git. Never include private key material or credentials in the runbook or configuration record.

Confirm that any instance profile/IAM permissions are least-privilege and required. Do not attach broad administrative permissions to the EC2 instance. If the instance does not need an IAM role at this phase, record that decision.

### Gate G8

Pass only when administrative access and required IAM configuration are defined and protected. Do not launch if access would require public SSH from all addresses or unnecessary broad IAM permissions.

---

# Gate G9 — Launch the single EC2 instance with encrypted EBS

Launch exactly one instance in the BranchRoute public subnet with:

- the approved AMI and instance type;
- the BranchRoute security group;
- the approved administrative access configuration;
- the approved IAM instance profile, if required;
- instance name `branchroute-prod-app-01`;
- encrypted gp3 root EBS (proposed starting size: 30 GiB, if approved);
- delete-on-termination behavior recorded and approved;
- all five canonical mandatory tags on the EC2 instance and root EBS volume, in addition to the existing instance Name tag.

Use `RunInstances` tag specifications for the instance and volume if available in the selected Console launch flow. If either resource can only be tagged after launch, apply its tags immediately and validate them before passing G9.

Ensure EBS encryption is explicitly enabled in the launch storage settings. Do not rely on assumptions about account defaults.

### Validate in the Console

Wait for the instance state and status checks to report healthy. Open the instance storage details and verify the root volume ID, type, size, encryption state, subnet, AZ, security group, IAM profile, and public addressing.

Verify the five canonical mandatory tags on both the EC2 instance and root EBS volume, as well as the existing instance Name tag. Record exact tag values and whether each was applied during launch or immediately afterward.

### Gate G9

Pass only when one EC2 instance is operational with the intended network/security settings and an encrypted EBS root volume.

---

# Gate G10 — Public addressing decision

A public IPv4 address is required for this public-subnet design unless a separately approved access/egress architecture replaces it. Decide whether the automatically assigned public IPv4 address is sufficient or whether a static Elastic IP is justified for a stable endpoint.

If an Elastic IP is approved, allocate and associate it through **EC2 → Elastic IPs**, apply the five canonical mandatory tags at allocation if supported or immediately afterward, record the allocation/association and tag evidence, and review its cost implications. Do not allocate one automatically without the stability requirement being understood.

### Gate G10

Pass when public addressing is intentional, the selected address is associated as expected, its five canonical tags are verified if an Elastic IP was allocated, and its costs and lifecycle are recorded.

---

# Gate G11 — Foundation connectivity validation

Validate the network path and access using the Console and approved administrative tools:

```text
EC2 → Subnet route table → Internet Gateway → Internet
```

Confirm:

- the instance is in the intended subnet and AZ;
- the subnet is associated with the public route table;
- the route to the Internet Gateway is active;
- the instance has the intended public address;
- HTTP/HTTPS ingress rules are as approved;
- administrative access works only through the approved restricted method;
- PostgreSQL, Redis, Django, Prometheus, Grafana, and exporter ports are not public.

Do not install Docker or application services at this stage.

### Gate G11

Pass only when the AWS foundation connectivity and security boundaries behave as designed.

---

# Gate G12 — Final Phase 1 validation and handoff

Review all relevant Console pages and record the actual resource identifiers and settings in the Phase 1 configuration record. Do not record credentials, private keys, or secrets.

| Area | Required validation |
|---|---|
| Account/region | Approved BranchRoute account context in the existing Platform Engineering AWS account and `us-east-1` confirmed |
| VPC | `10.20.0.0/16`, DNS resolution/hostnames enabled, correct tags |
| Subnet | One `10.20.1.0/24` subnet in one selected AZ; public IPv4 behavior recorded |
| Internet Gateway | Attached to the BranchRoute VPC |
| Routing | Local VPC route plus active default route to the IGW; subnet association correct |
| Security group | Only approved ingress; SSH restricted; internal services not public |
| EC2 | One operational instance with intended AMI, type, subnet, AZ, and IAM settings |
| EBS | Root volume encryption enabled; type, size, and lifecycle recorded |
| Addressing | Public address choice documented; Elastic IP only if justified |
| Tags/cost | Each applicable taggable Phase 1 resource has the five exact canonical key/value pairs; preserve the existing resource-specific Name tags where defined; record non-taggable configuration separately, any post-create tagging, and costs reviewed |

### Gate G12 — Phase 1 foundation acceptance

Pass only when all checks above are evidenced in the configuration record and the result matches the accepted single-EC2 Phase 1 architecture.

The Phase 1 exit condition is:

> **The AWS foundation and one EC2 instance are operational, and account context, networking, IAM, encrypted storage, public exposure, and security boundaries have been validated and documented.**

After G12, do not immediately install Docker. Complete the Phase 1 review and commit the approved documentation/configuration record. Then proceed to **Stage 2 — Automation**: reproduce the same architecture with AWS CLI, compare it against the Console-built environment, and evaluate IaC only if justified. Application runtime reconstruction remains a subsequent phase.

---

## Resource learning record

For each VPC, subnet, Internet Gateway, route table/route, security group, IAM configuration, EC2 instance, EBS volume, and public address, record:

- AWS service/resource responsibility;
- BranchRoute requirement it satisfies;
- dependencies and creation order;
- selected configuration and why it was selected;
- security implications;
- Console location and validation evidence;
- resource ID/name/tags (where applicable);
- presence and exact case-sensitive values of the five canonical mandatory tags on each applicable taggable resource, plus any documented tag-on-create limitation and post-create validation evidence; and
- the corresponding AWS CLI/IaC concept for Stage 2 learning.

## Related documentation

- [Phase 0 production inventory and reconstruction baseline](phase-0-production-inventory-and-readiness.md)
- [BranchRoute production reconstruction plan](production-migration-plan.md)
- [Phase 1 provisioning strategy ADR](ADR-provisioning-strategy-branchroute-phase-1-aws-foundation.md)
- [BranchRoute production reconstruction ADR](ADR-migrate-branchroute-production-to-new-aws-account.md)
