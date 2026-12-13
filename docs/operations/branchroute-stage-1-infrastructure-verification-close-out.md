# BranchRoute — Stage 1 Infrastructure Verification Close-Out

**Close-out date:** 13 December 2026
**AWS account:** `300718421244`
**Region:** `us-east-1`
**Status:** VERIFIED INFRASTRUCTURE FOUNDATION; application deployment and production readiness remain outside scope
**Implementation record:** [`branchroute-auth-07-and-st1-01-implementation-runbook.md`](branchroute-auth-07-and-st1-01-implementation-runbook.md)

## 1. Purpose and conclusion

This record closes the infrastructure-verification portion of BranchRoute Stage 1. It records the AWS resources and administrative access controls verified by the completed evidence process and separates those findings from application deployment, HTTPS/TLS validation, database setup, Docker runtime deployment, and production readiness.

BranchRoute Stage 1 infrastructure verification completed on 13 December 2026. The approved infrastructure foundation and recorded administrative access controls were verified against the available evidence. Resource-level EC2, EBS and public IPv4 usage was reconciled with launch and volume creation timestamps. For the recorded budget-performance period, the December actual of approximately USD 0.167 was below the USD 5 threshold; this performance-history amount excludes credits/refunds and is subject to estimated and final billing. It does not establish future-period affordability or guaranteed credit coverage. Application deployment and production readiness are outside this verification.

This close-out does not authorize infrastructure changes, application deployment, SSH policy changes, IAM policy changes, EC2 lifecycle operations, cost upgrades, or any other subsequent implementation phase.

## 2. Verified resource inventory

### 2.1 VPC and subnet

| Resource | Verified configuration |
|---|---|
| VPC | `vpc-07c137eaa92ddd4b6`, CIDR `10.20.0.0/16`, state `available`, not the default VPC, name `BranchRoute-VPC` |
| Public subnet | `subnet-0bccf40d8c1a6a891`, CIDR `10.20.1.0/24`, AZ `us-east-1a`, map public IPv4 on launch enabled, state `available` |

VPC DNS support and DNS hostnames are enabled. The associated DHCP options use `ec2.internal` and `AmazonProvidedDNS`; no custom DNS server was verified.

### 2.2 Internet connectivity and routing

| Resource | Verified configuration |
|---|---|
| Internet Gateway | `igw-01abf813b5c3fa24e`, attached to `vpc-07c137eaa92ddd4b6` |
| Public route table | `rtb-08b48aaf50747224a`, explicitly associated with `subnet-0bccf40d8c1a6a891` |
| Local route | `10.20.0.0/16` → `local`, active |
| Default route | `0.0.0.0/0` → `igw-01abf813b5c3fa24e`, active |

### 2.3 Network ACL

The public subnet is associated with default NACL `acl-0edbb24eab757abe7`. Rule 100 allows all inbound and outbound traffic from/to `0.0.0.0/0`; rule 32767 denies remaining traffic. Because rule 100 is allow-all, the default NACL adds no additional restrictive subnet-level filtering; security groups provide the more specific service restrictions. This is an architectural characteristic, not a failed NACL verification check.

### 2.4 Security groups

| Security group | Verified configuration |
|---|---|
| `BranchRouteAdminSG` | `sg-05713cdb1514ba7e9`; inbound TCP 22 restricted to `105.4.6.84/32`; no other inbound rule was recorded; outbound TCP 443 to `0.0.0.0/0` |
| `BranchRouteWebSG` | `sg-0d07cd6e334d24f89`; inbound TCP 80 and TCP 443 from `0.0.0.0/0`; outbound TCP 443 to `0.0.0.0/0` |

The EC2 instance is attached to only these two security groups.

### 2.5 EC2 instance

| Property | Verified configuration |
|---|---|
| Instance | `i-0039907d5361f54f5` |
| Instance type | `t3.small` |
| State | `running` |
| Availability Zone | `us-east-1a` |
| Private IP | `10.20.1.182` |
| Public IP | `3.91.25.40` |
| Instance profile | `BranchRouteEC2SSMProfile` |
| Workload role | `BranchRouteEC2SSMRole` |
| Metadata endpoint | enabled |
| IMDS | `HttpTokens=required` |
| Metadata hop limit | `1` |
| Termination protection | `DisableApiTermination=true` |
| EC2 system status | `ok` |
| EC2 instance status | `ok` |

### 2.6 EBS

| Property | Verified configuration |
|---|---|
| Volume | `vol-0b1621659e060e147` |
| Size/type | 30 GiB, gp3 |
| State | `in-use` |
| Device | `/dev/xvda` |
| Encryption | enabled |
| Delete on termination | enabled |
| IOPS | 3000 |
| Throughput | 125 MiB/s |
| KMS key | AWS-managed EBS key `alias/aws/ebs`; key state `Enabled` |

## 3. IAM and administrative access verification

### 3.1 EC2 workload identity

`BranchRouteEC2SSMRole` was verified with:

- EC2-only trust for `ec2.amazonaws.com`;
- attached AWS-managed policy `AmazonSSMManagedInstanceCore`;
- no additional managed policy or inline role policy found;
- no permissions boundary;
- instance profile `BranchRouteEC2SSMProfile` with root path `/`;
- profile membership in `BranchRouteEC2SSMRole`.

Role/profile tags were not included in the mandatory Stage 1 evidence; live absence of tags is not classified as an implementation deviation unless later tagging requirements make it mandatory.

### 3.2 Human operator identity

The dedicated operator IAM user `branchroute-session-operator` was verified with:

- AWS account `300718421244`;
- virtual MFA assignment;
- Console authentication using MFA;
- no access keys;
- no inline policy;
- no IAM group membership;
- attached `BranchRouteSessionManagerOperatorPolicy`;
- attached AWS-managed `IAMUserChangePassword` policy;
- no AdministratorAccess or Session Manager policy creation recorded as pending beyond the verified test.

The `BranchRouteSessionManagerOperatorPolicy` was validated with IAM Access Analyzer and returned no findings. The policy is operational evidence only to the extent of the verified target-instance test; static validation does not guarantee future session connectivity.

### 3.3 Session Manager test

A Session Manager shell was successfully opened on instance `i-0039907d5361f54f5` using the dedicated operator user. The shell verified:

- OS user: `ssm-user`;
- host: `ip-10-20-1-182.ec2.internal`.

This establishes working Session Manager access at verification time. It does not guarantee future connectivity after instance restart, network change, IAM change, agent failure, or credential disruption.

### 3.4 SSH fallback test

SSH access through EC2 Instance Connect was also successfully tested. This is documented as a successfully tested fallback, not as evidence that SSH is the permanent administrative method.

Session Manager remains the intended permanent administrative method. SSH remains a retained restricted fallback pending a separately approved change to administration strategy.

## 4. Cost verification

### 4.1 Budget record

The available cost evidence identifies account budget `platform-lab-monthly-budget`:

- amount: USD 5;
- budget type: COST;
- metric: UnblendedCost;
- credits and refunds excluded from the recorded filter.

The budget is an alert/notification control, not a hard spending cap. The budget is account-level evidence and is not proof that it exclusively isolates or covers BranchRoute project spend.

### 4.2 Performance evidence

- November 2026 actual: USD 0;
- December 2026 budget actual: approximately USD 0.167 for the recorded performance-history period;
- the budget filter excludes credits and refunds;
- December Cost Explorer data was estimated and covered 1–14 December, with final billing still outstanding.

### 4.3 Verified usage quantities

| Usage category | Quantity/amount |
|---|---|
| EC2 `BoxUsage:t3.small` | USD 0.104; 5 hours |
| EBS `EBS:VolumeUsage.gp3` | USD 0.0064516128; 0.08064516 GB-Month billed quantity (approximately two hours is a derived interpretation, not an AWS-reported duration) |
| Public IPv4 `USE1-PublicIPv4:InUseAddress` | USD 0.03624722; 7.249444 hours |
| Other | Small Cost Explorer API and S3 request charges |

Cost Explorer record-type grouping showed credits offsetting usage charges, explaining why unfiltered net Cost Explorer results appeared close to zero while the budget reported approximately USD 0.167.

### 4.4 Resource/charge reconciliation

- EC2 launch time: `2026-12-12T11:45:01+00:00`;
- root EBS creation time: `2026-12-12T11:45:01.541000+00:00`.

The timestamps differ by approximately 0.541 seconds and are consistent with the known EC2 instance and root volume.

Recorded gross usage remains below the USD 5 monthly ceiling. December billing remains estimated. Credits are not guaranteed to continue. Future monthly affordability is not established, and no claim of permanent Free Tier coverage or fully free operation is made.

## 5. Governance reconciliation and contradictions

### 5.1 SSH versus original G1 guidance

The current G1 and baseline records generally describe Session Manager as the intended administrative method and no routine inbound SSH. The live verified AdminSG permits TCP 22 from `105.4.6.84/32` and SSH through EC2 Instance Connect was successfully tested.

This close-out records SSH as an intentionally retained restricted fallback as an explicit operational decision in the completed Stage 1 evidence. This close-out does not formally amend the historical G1 architecture/ADR guidance. It does not remove or rewrite the historical G1 expectation of no routine SSH. A later architecture/ADR reconciliation should explicitly decide whether the restricted SSH fallback remains part of the approved test environment or is retired after Session Manager becomes the complete permanent method.

### 5.2 Session Manager human access

The runbook's earlier D-05 pending wording is an implementation record of when the target policy and runtime test were not complete. The close-out supersedes that pending status only for the verified instance and successful test. It does not claim guaranteed future connectivity or general policy coverage for a replacement instance.

### 5.3 Cost documentation

Older runbook and readiness statements describe credit application and expiry as unresolved. The newer cost evidence reconciles launch, EBS, public IPv4, December usage, and account-credit behavior. It still does not establish final December billing, future credit continuation, or long-term monthly affordability. These qualifications should remain in force.

### 5.4 Serial Console

The implementation verification record reports that the account-level EC2 Serial Console setting was disabled. Serial Console was not enabled as part of this close-out and is not an approved SSH or Session Manager replacement.

## 6. Remaining limitations and operational considerations

1. Web ingress exists on HTTP and HTTPS, but application deployment and HTTPS/TLS validation are incomplete.
2. SSH remains available from `105.4.6.84/32`; Session Manager remains the intended permanent method.
3. The default NACL is permissive; security groups provide the documented service-specific restrictions.
4. Route configuration does not by itself prove every future application network path.
5. BranchRoute application deployment is incomplete.
6. Docker, PostgreSQL, Redis, Nginx, Gunicorn, TLS certificates and application-level health checks are outside Stage 1 verification.
7. Systems Manager status was verified at verification time; no future registration guarantee is implied.
8. Ongoing AWS cost monitoring and review remain necessary.
9. Backup destination, scheduler, retention, restore testing and alerting are outside this infrastructure close-out unless separately implemented.
10. G0 remains not established; this close-out does not pass G0 or create application/production authorization. G0 waiver status and billing/cost monitoring remain independent governance controls; neither is a hard spending cap or a G0 pass.

## 7. Scope exclusions

The following remain outside this close-out:

- application deployment;
- Docker/Compose startup;
- PostgreSQL, Redis, Celery or Nginx deployment;
- DNS/TLS application configuration;
- application health validation;
- production launch readiness;
- SSH removal or SSH policy redesign;
- extra IAM policy attachment or policy changes;
- NAT, VPC endpoints, Elastic IP or paid infrastructure;
- CloudWatch/S3/KMS session logging changes;
- EC2, EBS or security-group modification;
- cost-plan upgrade or continued paid-use authorization.

## 8. Verification conclusion

BranchRoute Stage 1 infrastructure verification completed on 13 December 2026. The approved infrastructure foundation and recorded administrative access controls were verified against the available evidence. Resource-level EC2, EBS and public IPv4 usage was reconciled with launch and volume creation timestamps. For the recorded budget-performance period, the December actual of approximately USD 0.167 was below the USD 5 threshold; this performance-history amount excludes credits/refunds and is subject to estimated and final billing. It does not establish future-period affordability or guaranteed credit coverage. Application deployment and production readiness are outside this verification.

## 9. Outstanding follow-up items

1. If SSH fallback remains, reconcile it explicitly with the historical no-SSH G1 guidance through an architecture or governance update.
2. Preserve and review the successful Session Manager test evidence, but re-test after major instance/network/IAM changes.
3. Review the December billing estimate and credits when final billing data is available; do not treat estimated or credit-offset figures as permanent coverage.
4. Establish backup and restore controls separately before application data becomes operationally meaningful.
5. Obtain a separate application-deployment and initial-test authorization before Docker, database, Nginx/TLS or application configuration work.
