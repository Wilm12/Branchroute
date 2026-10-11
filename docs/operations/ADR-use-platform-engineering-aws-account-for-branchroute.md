# ADR: Use the Platform Engineering AWS Account for BranchRoute
**Status:** Accepted  
**Date:** 2026-10-10  
**Decision Type:** Infrastructure / Account Strategy

**Approval note:** The project owner approved this decision on 2026-10-10 for the initial BranchRoute production reconstruction. This approval applies to the current reconstruction phase only and remains subject to the documented review triggers and approval gates.

## Context
BranchRoute production infrastructure must be reconstructed because the previous AWS account expired and the former production environment is no longer available.

A separate Platform Engineering Laboratory exists for learning and evaluating infrastructure technologies. No AWS resources have been created in that account at the time of this decision.

BranchRoute will initially use the existing Platform Engineering AWS account for the production infrastructure reconstruction. This choice simplifies the initial setup by avoiding a separate account creation step while keeping the scope limited to the current reconstruction phase.

This decision intentionally does not create a permanent commitment to shared-account production hosting. Both projects will share an account-level security, billing, quota, and operational boundary, which creates operational and risk trade-offs that must be managed deliberately.

This decision is limited to the current reconstruction phase. It does not change the approved BranchRoute Phase 1 architecture or waive the need to document the actual operational configuration.

## Decision
Reuse the existing Platform Engineering AWS account for BranchRoute, subject to the following controls:

1. **Separate resource identity:** Use clear BranchRoute production resource names and consistent project/environment tags so production resources remain distinguishable from Platform Engineering Lab resources.
2. **IAM and access control:** Apply least-privilege IAM and restrict production administration to explicitly authorized identities. Do not assume that lab identities or permissions are appropriate for production administration.
3. **Resource tagging:** Apply consistent project, environment, owner, and cost-allocation tags to BranchRoute resources.
4. **Network isolation:** Build BranchRoute's own VPC and networking resources. Do not reuse lab networking resources, account settings, or automation without explicit review and approval.
5. **Cost visibility:** Track costs by project using resource tags where supported, supplemented by billing tools and cost alerts where necessary. AWS Budgets and billing alerts are monitoring and notification controls, not guaranteed hard spending caps.
6. **Operational protection:** Never run lab cleanup, teardown, experiments, or destructive operations against BranchRoute production resources.
7. **Pre-provisioning review:** Review account-level IAM, policies, networking, cost visibility, quotas, and other relevant restrictions before provisioning.
8. **Future review:** Reassess account separation if production security, compliance, operational risk, or scale requirements justify a dedicated BranchRoute account.

Resource names, tags, or separate VPCs do not provide complete account-level security isolation. Shared-account operation requires deliberate IAM, networking, tagging, and operational discipline.

## Consequences

### Positive

- Avoids creating another AWS account immediately.
- Keeps the initial reconstruction manageable.
- Provides a practical environment for learning AWS Console operations.
- Establishes project-level resource and cost identification.
- Keeps the BranchRoute reconstruction focused on the approved single-EC2 Phase 1 design.
- Keeps the current reconstruction effort moving without waiting for a separate account to be created and approved.

### Risks

- Both projects share account-level permissions, quotas, and billing visibility.
- Mistakes involving IAM, policy, or account-wide configuration changes could affect both projects.
- Resource tags and naming conventions do not provide complete security isolation by themselves.
- Lab experiments or destructive operations may create cost or operational risk for BranchRoute.
- Operational discipline becomes more important because the account is shared rather than dedicated.
- Production-safe procedures and careful resource targeting are required to avoid accidental impact on BranchRoute resources.

The shared-account model requires explicit cost visibility and billing review before resource creation. AWS Budgets and billing alerts are useful monitoring and notification controls but should not be treated as guaranteed hard spending caps.

## Constraints

- BranchRoute production resources must remain distinguishable from lab resources.
- Do not assume that existing lab resources, account settings, network configurations, or automation are available for reuse.
- Do not introduce Terraform or other IaC tooling solely because the projects share an account.
- Keep the approved BranchRoute Phase 1 architecture unchanged unless a separate ADR approves a change.
- Do not use the Platform Engineering account to bypass security review or infrastructure validation.
- Do not place production secrets or credentials in shared lab documentation or scripts.
- Do not allow lab cleanup, teardown, or experimental operations to affect BranchRoute production.
- Do not treat resource names or tags as a substitute for account-level isolation or governance.

## Rationale
The current reconstruction needs a practical operating environment without waiting for a newly provisioned AWS account. Reusing the Platform Engineering AWS account is therefore the lowest-friction option for the immediate phase of work.

This decision does not treat the shared account as equivalent to a dedicated production account. It relies on strong resource identity, naming, tagging, least-privilege access, and operational controls to maintain a safe boundary between BranchRoute production and the lab environment.

The BranchRoute architecture remains intentionally simple during Phase 1. That reduces the immediate operational footprint and makes it easier to enforce the shared-account controls required for a safe, reviewable rebuild.

## Validation
This decision is valid only when BranchRoute resources are clearly separated from Platform Engineering lab resources, access is controlled, and the BranchRoute Phase 1 architecture remains the approved baseline.

The shared-account model should be re-reviewed if any of the following occur:

- production security or compliance obligations increase;
- account-wide operational changes affect BranchRoute unexpectedly;
- cost or quota pressure makes shared tenancy riskier;
- BranchRoute grows beyond the simple single-instance foundation; or
- the account boundary no longer supports safe operational separation.

A dedicated BranchRoute production account must be reconsidered if stronger separation becomes necessary for security, compliance, operational risk, or scale. This decision remains reviewable and can be revisited through a future ADR.

## Historical context and governance
The earlier ADR, “ADR: Reconstruct BranchRoute Production in a New AWS Account,” recorded the assumption that BranchRoute production would be reconstructed in a new AWS account. That decision reflects the original reconstruction baseline and the earlier account situation. The current account strategy chooses the existing Platform Engineering AWS account for the initial BranchRoute reconstruction instead.

This document is the current account-strategy authority for the initial BranchRoute reconstruction. It does not silently supersede the earlier ADR; rather, it represents the accepted current decision for the reconstruction phase. The older ADR remains preserved as a historical record and should be marked as superseded for current account-strategy purposes through the repository's normal ADR governance process.

## Related Documentation

- [ADR: Provisioning Strategy for BranchRoute Phase 1 AWS Foundation](ADR-provisioning-strategy-branchroute-phase-1-aws-foundation.md)
- [BranchRoute Production Infrastructure Reconstruction Plan](production-migration-plan.md)
- [Phase 0 Production Inventory and Readiness](phase-0-production-inventory-and-readiness.md)
- [Phase 1 AWS Foundation Console Implementation Plan](phase-1-aws-foundation-console-implementation-plan.md)
- [ADR: Reconstruct BranchRoute Production in a New AWS Account](ADR-migrate-branchroute-production-to-new-aws-account.md)
