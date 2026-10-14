# ADR: BranchRoute Production IAM Access Strategy
**Status:** Accepted  
**Date:** 2026-10-12  
**Decision Type:** Infrastructure / Identity and Access Management

## Context
BranchRoute production infrastructure is being reconstructed in the existing Platform Engineering AWS account. The account is shared initially with the Platform Engineering Laboratory; this phase-limited arrangement does not provide account-level isolation. The accepted [shared-account ADR](ADR-use-platform-engineering-aws-account-for-branchroute.md) remains authoritative for the account strategy and its review triggers.

The existing IAM administrator has `AdministratorAccess` and MFA enabled. It remains responsible for controlled account-level administration and initial IAM setup. Its broad privileges can bypass the proposed BranchRoute-specific controls and remain a residual shared-account risk.

MFA on the IAM user's AWS Management Console sign-in and MFA enforcement when assuming `branchroute-prod-provisioner` are separate enforcement concerns. Both must be evaluated and validated independently. An MFA condition in the role trust policy does not, by itself, enforce MFA at initial Console sign-in.

The Platform Engineering Laboratory's existing Terraform state backend is laboratory-owned infrastructure. BranchRoute provisioning permissions must not manage, alter, or delete that backend or other laboratory-owned infrastructure. This ADR does not select or authorize an IaC tool for BranchRoute.

The Phase 1 infrastructure architecture and Console-first provisioning sequence are defined by the accepted [Phase 1 provisioning strategy ADR](ADR-provisioning-strategy-branchroute-phase-1-aws-foundation.md). This ADR defines a proposed human access and provisioning-role boundary only; it does not expand that architecture or include application deployment.

## Decision
Propose a dedicated BranchRoute human operator identity and an assumable BranchRoute infrastructure provisioning role, with separate responsibilities and narrowly scoped permissions.

### Shared account and administrator

- BranchRoute and the Platform Engineering Laboratory initially operate in the same AWS account. The arrangement is phase-limited and does not provide account-level isolation.
- The existing IAM administrator, with `AdministratorAccess` and MFA enabled, retains controlled account-level administration and is responsible for initial IAM setup.
- Administrator actions remain capable of bypassing BranchRoute role restrictions. This residual privilege risk must be managed through administrative discipline, review, and available audit controls; the proposed role is not a technical barrier against the account administrator.
- Laboratory-owned resources, including the existing Terraform state backend, remain outside BranchRoute provisioning scope.

### BranchRoute human operator

The proposed IAM user is `branchroute-prod-operator`, with these intended controls:

- AWS Management Console access only;
- MFA required for Console sign-in and, separately, for role assumption; both enforcement points must be evaluated and validated;
- no programmatic access keys;
- no `AdministratorAccess` and no direct infrastructure-provisioning permissions;
- only narrowly scoped authentication/self-service permissions and permission to assume the approved BranchRoute provisioning role; and
- no permission to modify or delete laboratory-owned infrastructure.

The exact authentication/self-service actions and applicable IAM policy conditions remain to be designed and reviewed before creation.

### BranchRoute provisioning role

The proposed IAM role is `branchroute-prod-provisioner`. Its intended controls are:

- an explicit trust relationship limited to the approved BranchRoute operator identity;
- MFA required when the operator assumes the role;
- maximum role session duration of one hour;
- permissions limited to approved Phase 1 infrastructure provisioning, maintenance, read-only validation, and operational inspection;
- no broad IAM administration, no unrestricted `iam:*`, and no authority to create or modify arbitrary identities or policies;
- explicit evaluation and restriction of privilege-escalation paths, including `iam:PassRole`, additional `sts:AssumeRole` permissions, privileged EC2 instance profiles, service-linked-role dependencies, and indirect privilege escalation through permitted AWS services;
- no authorization to modify or delete laboratory-owned resources, including the laboratory Terraform state backend; and
- resource-level restrictions, request-tag requirements, resource-tag conditions, and service-specific IAM conditions wherever supported and appropriate.

Some AWS resource creation, tagging, and discovery operations cannot be fully constrained by resource ARN or tags. The final policy must identify those actions and their residual reach explicitly. Analyze effective permissions across applicable identity-based policies, resource-based policies, permission boundaries, session policies, service control policies where applicable, and other relevant authorization mechanisms. In particular, evaluate whether role assumption or service actions could create an indirect path to laboratory resources or elevated permissions. Naming conventions and tags aid attribution but are not a substitute for account-level isolation or effective IAM boundaries. This role must not be represented as providing stronger isolation than its evaluated policies actually deliver.

### Provisioning scope

The role is intended only for approved Phase 1 foundation resources and their validation/maintenance:

- one VPC and one public subnet;
- Internet Gateway and routing;
- security groups;
- one EC2 instance;
- EBS storage;
- Elastic IP allocation/association only if separately approved; and
- necessary read-only infrastructure validation and operational inspection.

The approved architecture remains one AWS Region (`us-east-1`), one VPC, one public subnet, one Availability Zone, and one EC2 instance. Docker Compose remains the intended later application deployment approach; this IAM role does not deploy or administer the application runtime.

### Application deployment excluded

Application deployment permissions are explicitly outside `branchroute-prod-provisioner`. Future application deployment identities, CI/CD permissions, and operational roles require separate design and approval. No permissions for GitHub Actions, SSH deployment, application secrets, or application runtime operations are granted by this decision.

## Rationale
A dedicated human operator identity with no direct provisioning rights, paired with a bounded assumable provisioning role, separates Console authentication from infrastructure permissions. MFA, short role sessions, least privilege, resource/tag conditions, and explicit exclusion of laboratory resources reduce avoidable risk while supporting the agreed Console-first learning workflow.

Because the account is shared, these controls cannot create account-level isolation. The existing administrator's broad privileges, service actions that cannot be fully resource-scoped, and shared billing, quotas, and account-wide operational boundaries remain material risks. The controls must be validated in the actual account before the role is used.

## Consequences

### Positive

- Separates the BranchRoute human operator from the permissions used to provision infrastructure.
- Avoids giving the operator direct infrastructure permissions or persistent programmatic credentials.
- Establishes an explicit and reviewable boundary between BranchRoute provisioning and application deployment.
- Provides a policy-design target for protecting laboratory-owned resources, including the Terraform state backend.
- Supports short-lived, MFA-protected provisioning sessions and periodic access review.

### Risks and limitations

- The shared AWS account does not provide account-level isolation between BranchRoute and the Laboratory.
- The existing administrator can bypass role boundaries and has broad account-wide authority.
- Some AWS creation, tagging, and discovery actions cannot be fully restricted by resource ARN or tags; residual permissions may expose or affect resources beyond BranchRoute unless evaluated carefully.
- IAM conditions, tag-on-create behavior, dependent actions, service-linked roles, and resource-level authorization differ among AWS services and must be reviewed action by action.
- Shared billing, quotas, and account-level operational changes can affect both workloads.
- A trust-policy, policy, or MFA configuration error could grant excess access or prevent legitimate administration.
- Names and tags do not independently enforce isolation.

## Constraints

- Keep the shared-account arrangement limited to the initial reconstruction and subject to the accepted shared-account ADR's review triggers.
- Do not treat this proposed ADR as evidence that any IAM identity, role, policy, MFA device, or audit control exists or has been validated.
- Do not grant the operator direct infrastructure provisioning permissions or programmatic access keys.
- Do not grant broad IAM administration, unrestricted `iam:*`, or application deployment permissions to the provisioning role.
- Do not authorize the role to modify or delete laboratory-owned infrastructure, especially the laboratory Terraform state backend.
- Do not assume resource tags, naming, or a separate VPC provide account-level isolation.
- Do not expand the approved Phase 1 architecture or select an IaC tool through this decision.
- Do not weaken the existing requirements for account identity, IAM authorization, account restrictions, billing visibility, cost controls, and shared-account network/operational readiness review before provisioning.

## Security, audit, and lifecycle requirements

The following are required controls to implement and verify if this ADR is approved; they are not assertions about current configuration:

1. Require and validate MFA for the operator's Console sign-in and, as a separate control, MFA for role assumption. A trust-policy MFA condition alone does not enforce MFA at initial Console sign-in. Maintain a documented MFA recovery and replacement process.
2. Limit the role session to one hour and require re-assumption when further work is needed.
3. Define a process to disable or delete operator access promptly when it is no longer authorized, including removal of role trust and revocation/expiration of active sessions as supported.
4. Review the trust policy and permission policy before creation, and review least privilege after initial tests and whenever the scope changes. Analyze effective permissions across applicable identity policies, resource policies, permission boundaries, session policies, service control policies where applicable, and other relevant authorization mechanisms.
5. Evaluate each permitted action for resource-level authorization, request/resource tag support, service-specific conditions, dependent actions, and unscoped discovery or creation behavior. Explicitly identify and restrict privilege-escalation paths, including `iam:PassRole`, additional `sts:AssumeRole`, privileged instance profiles, service-linked-role dependencies, and indirect escalation via allowed AWS services.
6. Separate BranchRoute operational procedures and resource ownership from Laboratory work; prohibit lab cleanup, teardown, and experiments from targeting BranchRoute resources.
7. Protect the Laboratory Terraform state backend from BranchRoute provisioning actions and explicitly test denied access to it.
8. Use available AWS audit logging to record sign-ins, role assumptions, and provisioning API activity. Confirm CloudTrail coverage, retention, access, and alerting as a prerequisite; this ADR does not claim those settings have been configured or validated.
9. Review operator membership, trust relationships, policies, exceptions, and audit findings periodically and after material changes or incidents.
10. Review shared-account billing visibility, budgets and alerts, quotas, and account/network/operational boundaries before provisioning and periodically thereafter. Budgets and alerts are monitoring/notification controls, not guaranteed spending caps.

## Implementation prerequisites and validation

No IAM configuration is implemented or validated merely because this ADR has been drafted. Before this strategy is relied upon, complete and record the following reviews and tests. Validation must proceed in order: policy and effective-permissions review; policy simulation where supported; non-mutating checks and tests; then authorized implementation-stage live tests. Do not create production infrastructure solely to validate this ADR. Record which controls were assessed before provisioning and which require authorized implementation-stage testing; live provisioning tests are authorized only as part of the approved Phase 1 implementation after applicable readiness gates pass.

- detailed trust-policy review, including the operator principal, separate Console-sign-in MFA and role-assumption MFA enforcement, and any additional role trust paths;
- detailed IAM permission-policy design for the approved Phase 1 service actions, including `iam:PassRole`, `sts:AssumeRole`, EC2 instance profiles, service-linked roles, and indirect privilege-escalation paths;
- effective-permissions analysis across applicable identity policies, resource policies, permission boundaries, session policies, service control policies where applicable, and other relevant authorization mechanisms;
- evaluation of resource-level and tag-condition limitations, dependent actions, and unscoped create/discovery permissions;
- policy simulation where supported and non-mutating tests for intended allows and laboratory-resource denials before any authorized live provisioning test;
- explicit protection and policy testing for the Laboratory Terraform state backend and other laboratory-owned resources, with live tests only through an authorized implementation-stage procedure;
- creation and review of the operator user, provisioning role, trust policy, and permission policies by the authorized account administrator;
- MFA enrollment and verification for the new operator's Console sign-in;
- separate role-assumption tests, including rejection without MFA and confirmation that the maximum session is one hour;
- positive tests for intended provisioning/read-only validation actions, with mutating tests deferred to authorized implementation after readiness gates pass;
- negative permission tests, including attempts to access or modify/delete laboratory-owned resources and the Terraform state backend, using non-mutating methods first and authorized implementation-stage tests where required;
- audit-log review for sign-in, role assumption, allowed actions, and denied actions, after audit coverage is confirmed; and
- review and closure or documented exception of remaining G0/G1 readiness gates in the Phase 1 Console plan.

Provisioning is blocked until the applicable account and IAM readiness checks pass. Failed or inconclusive tests must be corrected and rerun; do not infer success from policy intent alone.

## Related Documentation

- [ADR: Use the Platform Engineering AWS Account for BranchRoute](ADR-use-platform-engineering-aws-account-for-branchroute.md)
- [ADR: Provisioning Strategy for BranchRoute Phase 1 AWS Foundation](ADR-provisioning-strategy-branchroute-phase-1-aws-foundation.md)
- [Phase 1 AWS Foundation Console Implementation Plan](phase-1-aws-foundation-console-implementation-plan.md)
- [Phase 0 Production Inventory and Readiness](phase-0-production-inventory-and-readiness.md)
