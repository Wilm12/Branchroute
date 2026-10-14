# BranchRoute Production IAM Policy Design

**Status:** Draft — Security Review Required  
**Scope:** G0 Step 6E — Operator Identity and Role Trust  
**Governing ADR:** [ADR-branchroute-production-iam-access-strategy.md](ADR-branchroute-production-iam-access-strategy.md)  
**Date:** 2026-10-13

## Purpose and status

This document translates the accepted functional direction in the governing IAM access-strategy ADR into a draft operator identity policy and role trust policy. The functional boundaries below are approved direction; the JSON is proposed, unvalidated policy text. It is not authorization to create or change IAM resources.

`ACCOUNT_ID` is an unresolved placeholder. Replace it with the verified AWS account ID only during authorized implementation, then validate the rendered policy. The user and role names and ARNs must also be checked against the actual IAM paths and account configuration. No IAM user, policy, role, MFA device, or audit control is asserted to exist or to have passed validation.

## Approved functional decisions

### Account and administrator boundary

- BranchRoute and the Platform Engineering Laboratory initially share the Platform Engineering AWS account. This arrangement is phase-limited and does not provide account-level isolation.
- The existing IAM administrator has `AdministratorAccess` and MFA enabled. The administrator remains responsible for controlled account-level administration, initial IAM setup, operator password lifecycle, and MFA enrollment, replacement, and recovery.
- Administrator permissions are broader than the proposed operator policy and are not constrained by it. The administrator can bypass the proposed BranchRoute-specific controls; this remains a residual shared-account risk.
- The Laboratory Terraform state backend and all other laboratory-owned resources remain outside BranchRoute access scope. BranchRoute permissions must not manage, modify, or delete the state backend.

### Operator identity

The designated human operator is the IAM user `branchroute-prod-operator`:

- AWS Management Console access only; no programmatic access keys.
- MFA is required. MFA for initial Console sign-in and MFA for role assumption are separate enforcement concerns and both must be implemented and validated.
- No administrator permissions and no direct EC2, VPC, EBS, S3, or other infrastructure provisioning permissions.
- May assume only `branchroute-prod-provisioner`; no unrelated role assumption is authorized.
- May change its own Console password after MFA authentication. Initial password setup, password resets, recovery, MFA enrollment, MFA replacement, and MFA recovery are administrator-managed.
- No operator self-service MFA-device administration, including creating, enabling, deactivating, or deleting MFA devices.

A trust-policy MFA condition applies to role assumption, not initial Console authentication. Do not treat it as enforcement of MFA for all Console operations. Do not add a broad explicit deny for requests without MFA until its interaction with Console sign-in, administrator-managed enrollment, password changes, initial password setup, and recovery has been reviewed.

## Proposed operator identity policy — UNVALIDATED

The following is a proposed identity policy, not a validated or deployable policy. It grants only the listed operator functions; effective permissions must also be assessed across every policy and authorization mechanism that applies to the user.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AssumeOnlyBranchRouteProvisionerWithMFA",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ACCOUNT_ID:role/branchroute-prod-provisioner",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    },
    {
      "Sid": "ReadOwnIdentityAndMFADeviceList",
      "Effect": "Allow",
      "Action": [
        "iam:GetUser",
        "iam:ListMFADevices"
      ],
      "Resource": "arn:aws:iam::ACCOUNT_ID:user/branchroute-prod-operator"
    },
    {
      "Sid": "ChangeOwnConsolePasswordWithMFA",
      "Effect": "Allow",
      "Action": "iam:ChangePassword",
      "Resource": "arn:aws:iam::ACCOUNT_ID:user/branchroute-prod-operator",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

`iam:GetLoginProfile` is omitted from the initial policy. It may be reconsidered only if an approved Console workflow demonstrates a requirement and its action/resource support is reviewed. Verify resource-level authorization, IAM path/ARN, and condition-key behavior for every included action before attachment. In particular, validate `iam:ChangePassword` with the MFA condition against the AWS-enforced initial Console password-change flow; do not assume that this flow behaves like a normal authenticated password change. If an action requires a different resource scope or condition, document and review that adjustment before implementation.

The policy intentionally contains no `iam:CreateAccessKey`, `iam:CreateVirtualMFADevice`, `iam:EnableMFADevice`, `iam:DeactivateMFADevice`, `iam:DeleteVirtualMFADevice`, infrastructure provisioning actions, broad IAM administration, or permissions for S3 or laboratory resources. Confirm through effective-permissions analysis and testing that no other attached identity policy, group policy, resource policy, boundary, or other authorization mechanism grants those capabilities.

### Proposed role trust policy — UNVALIDATED

The following trust policy is proposed for `branchroute-prod-provisioner`. It trusts only the designated same-account operator IAM user; it does not trust the account root principal or an account indiscriminately, and it does not authorize cross-account principals.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustBranchRouteOperatorWithMFA",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT_ID:user/branchroute-prod-operator"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

Set the role's maximum session duration separately to **3,600 seconds**; that setting is not expressed by this trust policy. Test the actual issued session duration and MFA behavior during authorized IAM validation.

The operator identity policy's `sts:AssumeRole` allow is the caller-side permission to request assumption of the named role. The role trust policy is the target-side authorization identifying who may assume it and under which conditions. Both sides must allow the request; neither policy substitutes for the other.

The trust policy directly names the IAM user ARN. If that user is deleted and recreated, the recreated identity has a different principal ID even if it uses the same account and user name. The existing direct trust may therefore stop working and must be reviewed and deliberately updated to the newly created identity; do not assume a same-name replacement inherits trust.

## MFA and credential lifecycle design

MFA enforcement has two distinct points:

1. **Initial Console authentication:** The administrator must enroll and verify the operator's MFA device before issuing/activating Console credentials for routine use. Validate the real sign-in flow to confirm MFA is prompted and required. The role trust condition does not enforce this step.
2. **Provisioning-role assumption:** The operator identity policy and role trust policy both require `aws:MultiFactorAuthPresent` for `sts:AssumeRole`. Test that assumption succeeds with MFA and is denied without MFA.

The initial Console authentication design, including whether account sign-in configuration or other controls enforce MFA for each Console sign-in, must be reviewed independently. Do not add an account-wide or broad identity-policy explicit deny as a shortcut without reviewing its effects on initial password change, administrator-managed MFA enrollment/replacement/recovery, and emergency recovery.

The administrator manages the operator's initial Console password, password reset/recovery, MFA enrollment, MFA replacement, and MFA recovery. Administrator-managed credential preparation does not automatically bypass or resolve AWS-enforced first-login password-change restrictions. Before relying on `iam:ChangePassword` with an MFA condition, review and test the AWS first-login password-change behavior and confirm the intended flow can complete without weakening MFA or recovery controls. The operator receives no MFA-device creation, activation, deactivation, or deletion permissions. Confirm that the operator cannot create access keys and has no indirect way to manage MFA devices.

## Security boundaries and privilege escalation

- The operator receives no direct infrastructure provisioning permissions and is authorized to assume only the BranchRoute provisioning role.
- The provisioning role must eventually be designed for the approved Phase 1 foundation only, without application deployment or CI/CD permissions.
- The Laboratory Terraform state backend and other laboratory-owned resources remain prohibited targets. Names and tags assist identification but do not alone enforce isolation.
- Evaluate effective permissions across applicable identity-based policies, resource policies, permission boundaries, session policies, service control policies where applicable, and other relevant authorization mechanisms.
- The eventual provisioning-role design must identify and restrict privilege-escalation paths, including `iam:PassRole`, additional `sts:AssumeRole`, privileged EC2 instance profiles, service-linked-role dependencies, and indirect escalation through allowed AWS services.
- The shared account retains common billing, quota, and account-wide operational boundaries. The administrator's `AdministratorAccess` remains broader and can bypass the operator/role controls.

## Validation plan

All proposed JSON and permission scopes remain unvalidated. Separate pre-implementation review from authorized implementation and testing.

### Stage 1 — Pre-implementation security review gate

Perform and record this security review before creating, attaching, or changing IAM users, roles, trust policies, or permission policies. IAM objects and policies may be created or attached only after the required authorization is confirmed, applicable G0/G1 readiness gates pass, and identified review issues are resolved or have documented, approved exceptions. Live IAM validation follows authorized IAM implementation; it is not a prerequisite that authorizes implementation by itself.

- Review IAM JSON syntax and AWS action/resource and condition-key compatibility, including IAM paths and exact account/user/role ARNs.
- Review the trust principal and MFA condition, confirming only the designated same-account operator is trusted.
- Review Console sign-in MFA enforcement separately from role-assumption MFA enforcement; ensure no claim depends solely on the role trust condition.
- Review Console sign-in, initial password setup, AWS first-login password-change behavior, regular password change, reset, MFA enrollment/replacement/recovery, and administrator recovery flows.
- Reconsider `iam:GetLoginProfile` only if an approved Console workflow demonstrates a requirement; if proposed, review its necessity and resource scope before adding it.
- Perform effective-permissions and privilege-escalation analysis, including identity policies, resource policies, boundaries, session policies, applicable organization policies, role trust relationships, `iam:PassRole`, additional role assumption, privileged instance profiles, service-linked roles, indirect escalation paths, and cross-project access.
- Resolve identified issues or obtain and record explicitly approved exceptions before IAM implementation.
- Use IAM policy simulation where supported. Treat simulation as evidence with service/condition limitations, not as proof of runtime behavior.
- Identify which requirements can be checked from policies and configuration before provisioning and which require controlled live tests after authorized IAM implementation.

### Stage 2 — Authorized IAM implementation and validation

Only after required reviews and applicable G0/G1 readiness gates pass, the authorized account administrator may create the approved IAM objects for the operator/role design. Do not create production infrastructure solely to test this document.

Perform non-mutating checks first, then controlled live tests with explicit authorization and evidence capture:

- Verify administrator-managed MFA enrollment for the operator.
- Verify Console sign-in requires MFA and test the approved password-change flow, including first-login behavior if applicable.
- Verify role assumption succeeds with MFA and fails without MFA; verify the maximum session duration is 3,600 seconds.
- Verify no access keys exist for the operator and that the operator cannot create them.
- Verify operator self-service cannot create, enable, deactivate, or delete MFA devices.
- Verify the operator cannot directly provision EC2, VPC, EBS, S3, or other infrastructure and cannot assume unrelated roles.
- Verify intended role access and denials for laboratory-owned resources, including the Terraform state backend. Use non-mutating tests first; any live test that could mutate resources requires a specifically authorized, safe implementation-stage procedure.
- Confirm audit visibility for Console authentication, role assumption, and relevant allow/deny events after audit coverage is reviewed.

Record test method, evidence, limitations, failures, and remediation. Do not infer a control is effective from policy text or simulation alone.

## G0 Step 6F — VPC and Subnet Permission Matrix (Candidate Design)

**Status:** Candidate policy design — Security Review Required. This section is analysis only; it does not grant permissions or authorize IAM changes or infrastructure creation.

### Approved network scope

The candidate access design is limited to the accepted Phase 1 network foundation:

- Region: `us-east-1`;
- one dedicated BranchRoute VPC: `10.20.0.0/16`;
- one public subnet: `10.20.1.0/24`;
- one selected Availability Zone in `us-east-1`;
- no modification of the existing default VPC;
- no modification of Laboratory-owned infrastructure, including the Laboratory Terraform state backend; and
- Console-first implementation. AWS CLI reproduction remains a later Stage 2 activity.

Do not add NAT gateways, additional subnets, multiple Availability Zones, or other infrastructure through this matrix.

### Research basis and interpretation

The references below are AWS primary documentation, reviewed for this candidate design on 2026-10-14. The Amazon EC2 Service Authorization Reference is the authoritative action-by-action source for resource types, condition keys, and dependent actions. Its action table could not be independently extracted in this review; therefore, any exact action-specific resource/condition/dependency mapping not corroborated by the other AWS references is explicitly **Unverified — Security Review Required** and must be checked against the current reference before policy approval.

In IAM condition syntax, `aws:RequestTag/Project` is the condition-key name and `BranchRoute` is its required value. Express key/value requirements separately through a condition operator, such as `StringEquals` with the key `aws:RequestTag/Project` mapped to value `BranchRoute`. Do not write `aws:RequestTag/Project=BranchRoute` as though it were a literal condition key. The tag convention requires exact case-sensitive resource tag keys and values; policy review must verify how `aws:TagKeys` and request-tag conditions enforce the intended key casing.

AWS-documented behavior used here:

- Amazon EC2 `Describe*` API actions do not support resource-level permissions; use `Resource: "*"`. They expose account-wide discovery within the allowed Region, even if the request uses filters.
- Amazon EC2 supports both `aws:RequestedRegion` and `ec2:Region` for all EC2 API actions. These can restrict the requested EC2 Region to `us-east-1`, but do not scope which resources in that Region can be discovered.
- `CreateVpc` and `CreateSubnet` accept `TagSpecification` in their API requests. When create requests include tags, EC2 performs authorization for `ec2:CreateTags`; the `ec2:CreateAction` condition can limit that tag permission to the relevant create call. However, `ec2:CreateTags` authorization alone does not prevent an untagged resource from being created: AWS documents that this tagging authorization is not evaluated when a create request contains no tags. Require the five canonical tag pairs using supported `aws:RequestTag` and/or `aws:TagKeys` conditions on `CreateVpc` or `CreateSubnet` itself; add the separate `ec2:CreateTags` allow only to authorize applying those tags during creation. Verify the action-specific condition support before relying on enforcement.
- The Phase 1 Console plan also requires VPC DNS resolution and DNS hostnames enabled, plus public IPv4 auto-assignment enabled on the subnet. EC2 exposes these as VPC/subnet attributes through `ModifyVpcAttribute` and `ModifySubnetAttribute`, with corresponding read-back operations. Their exact action-specific IAM resource and attribute-condition support still requires Service Authorization Reference review.
- EC2 documents `ec2:VpcID` for `CreateVpc` and `ec2:SubnetID` for `CreateSubnet` as conditions on the resulting resource ID. For these output-ID conditions, the policy must use `"*"`; they cannot constrain the create request to a pre-known resulting ID.
- `CreateSubnet` takes an existing `VpcId` as an input. An exact VPC ARN and `ec2:Vpc` condition are candidate controls for binding subnet creation to the already-created BranchRoute VPC; action-specific support must be confirmed against the current Service Authorization Reference before use.

These references do not establish that IAM can compare the requested IPv4 CIDR values `10.20.0.0/16` or `10.20.1.0/24` against supported condition keys for these create actions. Do not rely on IAM to enforce those CIDRs unless the current action-specific reference documents such support. Likewise, use an Availability Zone restriction only if the current reference confirms the relevant condition key for `CreateSubnet`.

#### Tag convention alignment with the Phase 1 runbook

The canonical candidate tag convention is:

| Tag key | Required value |
|---|---|
| `Project` | `BranchRoute` |
| `Environment` | `production` |
| `ManagedBy` | `aws-console` |
| `Owner` | `BranchRoute` |
| `CostCenter` | `branchroute-production` |

For `CreateVpc` and `CreateSubnet`, the candidate creation-action condition must require all five canonical key/value pairs using separate IAM condition-key names and values, such as a `StringEquals` map. Where supported, use `aws:TagKeys` to restrict the permitted tag-key set as a separate condition. Verify support for each condition on each create action before relying on enforcement. The separate `ec2:CreateTags` allow authorizes applying supplied tags; it does not itself prevent an untagged create.

These five pairs match the explicit mandatory resource-tag section in the [Phase 1 Console implementation plan](phase-1-aws-foundation-console-implementation-plan.md). This refines the runbook's earlier general references to management and cost-center ownership. Preserve each key and value exactly, including case. Existing resource-specific `Name` tags remain separate and unchanged. The canonical tag convention supports identification and cost allocation but does not by itself enforce access isolation.

For clarity, the candidate `StringEquals` mappings are `aws:RequestTag/Project` → `BranchRoute`, `aws:RequestTag/Environment` → `production`, `aws:RequestTag/Owner` → `BranchRoute`, `aws:RequestTag/ManagedBy` → `aws-console`, and `aws:RequestTag/CostCenter` → `branchroute-production`. These are separate condition-key/value entries; verify each key and case-sensitive value is supported by the specific create action before relying on it.

### Candidate action matrix

The following tables distinguish provisioning APIs, optional Console discovery, and the attribute operations required by the approved network settings. Resource types, conditions, dependencies, and tag behavior marked as unverified must be checked directly against [Actions, resources, and condition keys for Amazon EC2](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html) before policy approval.

#### Provisioning and validation API actions

| IAM action | AWS API / Console operation and purpose | Supported IAM resource types | `Resource: "*"` required? | Applicable condition keys | Tag-on-create / dependent actions | Candidate least-privilege restriction | Residual shared-account risk | Documentation / validation status |
|---|---|---|---|---|---|---|---|---|
| `ec2:CreateVpc` | `CreateVpc`; VPC console **Create VPC** operation. Creates the dedicated BranchRoute VPC. | VPC resource ARN is the candidate resource type; confirm exact action row and whether any additional resource types are required. | **No, candidate.** Scope to `arn:aws:ec2:us-east-1:ACCOUNT_ID:vpc/*` if confirmed by the action row. The new ID is not known before creation. | `aws:RequestedRegion` or `ec2:Region` = `us-east-1` (EC2-wide support documented). Candidate mandatory pairs: condition keys `aws:RequestTag/Project`, `/Environment`, `/Owner`, `/ManagedBy`, and `/CostCenter`; require values separately with a supported operator such as `StringEquals`. Use `aws:TagKeys` to constrain permitted/present keys only if action support and condition semantics are verified. `ec2:VpcID` represents the output ID and must be `*`, so it does not select an ID. | API accepts tag specifications. `ec2:CreateTags` is additionally checked if create-time tags are supplied, and `ec2:CreateAction=CreateVpc` can scope that tagging allow. This does not block untagged creation; the required request-tag/tag-key conditions must be on `CreateVpc` itself and confirmed supported. | Limit Region; require the five canonical tag key/value pairs on the creation action itself, and allow only reviewed keys. Keep the existing `Name=branchroute-prod-vpc` separately. Do not claim IAM enforces CIDR unless confirmed. | Bootstrap may create more than one VPC in the account/Region if policy only uses a VPC wildcard and tags; tags do not prevent multiple correctly tagged VPCs. | [CreateVpc API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVpc.html), [EC2 tagging permissions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/supported-iam-actions-tagging.html), [EC2 authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html). Output-ID behavior documented; exact action-row resources, tag-condition support, and dependent actions: **Unverified — Security Review Required**. |
| `ec2:CreateSubnet` | `CreateSubnet`; VPC console **Create subnet** operation. Creates the single subnet in the BranchRoute VPC. | **Resource-level authorization:** independently verify whether the action evaluates the new subnet resource ARN, the parent VPC ARN, or both; exact resource types/required set: **Unverified — Security Review Required**. The API's `VpcId` input alone does not prove that the VPC must be included as a separate IAM resource. | **No, candidate** if all required resource types are specified; verify in the action row. Scope to the subnet ARN and, if the reference requires it, the exact VPC ARN after the VPC ID exists. Bootstrap cannot name a VPC ID before VPC creation. | **Condition-key authorization is separate:** `ec2:Vpc` may constrain the VPC identified in the request, but it does not determine the action's resource ARN set. Verify `ec2:Vpc` support for `CreateSubnet` independently from resource-level authorization. Verify support for request-tag keys, `aws:TagKeys`, and `ec2:AvailabilityZone` in the action row. `ec2:SubnetID` is an output-ID condition and cannot select the input VPC. | API accepts subnet `TagSpecification`. `ec2:CreateTags` is additionally checked when create tags are supplied, but its authorization does not prevent an untagged subnet. Require the five canonical key/value pairs through supported conditions on `CreateSubnet` itself. Verify `ec2:CreateAction=CreateSubnet` support separately for create-time tag authorization. | Do not allow subnet creation until the VPC ID is known. Then use the independently verified resource ARN set and, separately, the `ec2:Vpc` condition if supported; require all five canonical tag pairs on creation; restrict Region. CIDR/AZ values remain Console specification and validation gates unless supported IAM condition keys are confirmed. | A bootstrap grant without a verified VPC resource or condition restriction could create subnets in the default or Laboratory VPC. After scoping, broad describe permissions still expose metadata account-wide in the Region. | [CreateSubnet API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateSubnet.html), [EC2 tagging permissions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/supported-iam-actions-tagging.html), [EC2 authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html). API input/tag support documented; resource-level VPC/subnet requirements and action-specific conditions: **Unverified — Security Review Required**. |
| `ec2:CreateTags` | `CreateTags`; authorizes applying tags during VPC/subnet creation. No general post-create retagging is intended by this bootstrap matrix. | VPC and subnet resource ARNs are candidate types; verify exact supported resource types in the action row. | **No, candidate** when properly scoped; exact resource support is unverified. | Condition-key names include `aws:RequestTag/Project`, `/Environment`, `/ManagedBy`, `/Owner`, `/CostCenter`, and `aws:TagKeys`; values are separate condition values, not part of the key name. Restrict `ec2:CreateAction` to the relevant create operation. | This permission authorizes tag application when tags are included; it does not guarantee tags are supplied. Mandatory tags must be required on `CreateVpc`/`CreateSubnet` themselves. | Separate statements by create action; scope resource types/ARNs and allowed tag keys/values. Do not grant unrestricted `CreateTags` or `Resource: "*"`. Preserve exact canonical casing and the existing resource-specific Name tags. | Broad permission can alter ownership/cost/ABAC tags on existing resources. Create-action-only context must be verified and tested; tags do not create account-level isolation. | [EC2 tagging permissions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/supported-iam-actions-tagging.html), [IAM tag conditions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html), [EC2 authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html). General behavior documented; exact action/resource combination: **Unverified — Security Review Required**. |

For `CreateVpc` and `CreateSubnet`, the candidate creation-action condition must require the five canonical key/value pairs from the table above using separate IAM condition keys and values (for example, a `StringEquals` map). Where supported, constrain `aws:TagKeys` to the allowed tag-key set as a separate condition. Verify support for each condition on each create action before relying on enforcement. Do not infer that `ec2:CreateTags` alone blocks untagged creation.

The candidate resource tag convention is `Project=BranchRoute`, `Environment=production`, `ManagedBy=aws-console`, `Owner=BranchRoute`, and `CostCenter=branchroute-production`; resource `Name` values remain `branchroute-prod-vpc` and the G1-selected AZ-specific subnet name. These five pairs now match the canonical mandatory tagging section in the Phase 1 Console implementation plan. The subnet name suffix must match the AZ choice recorded at G1.

#### Console discovery and inspection actions

These are read-only discovery actions, not provisioning permissions. AWS documents EC2 `Describe*` actions as not supporting resource-level permissions, so each requires `Resource: "*"`. If granted, these actions permit account-wide discovery for the permitted Region and cannot be narrowed to BranchRoute resources through the action's Resource element. Console/API filtering is not an authorization boundary.

| IAM action | AWS API / Console operation and purpose | Supported IAM resource types | `Resource: "*"` required? | Applicable condition keys | Tag-on-create / dependent actions | Candidate least-privilege restriction | Residual shared-account risk | Documentation / validation status |
|---|---|---|---|---|---|---|---|---|
| `ec2:DescribeVpcs` | `DescribeVpcs`; lets the VPC console show/select VPCs and verify the new VPC while avoiding accidental selection of the default VPC. | No resource-level permission for EC2 `Describe*`. | **Yes.** | Region restriction (`aws:RequestedRegion` or `ec2:Region`). Tags and VPC filters affect returned data only, not authorization. | Not applicable; no dependent action documented. | Grant only this describe action, not `ec2:Describe*`; restrict Region. | Reveals VPC IDs, CIDRs, default-VPC status, and tags in the account/Region, including Lab and default VPC information. | [EC2 IAM policy guidance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-for-amazon-ec2.html), [DescribeVpcs API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeVpcs.html). `Resource:"*"` and regional condition support documented. |
| `ec2:DescribeSubnets` | `DescribeSubnets`; lets the subnet console list available subnets and validate CIDR, VPC, and AZ. | No resource-level permission for EC2 `Describe*`. | **Yes.** | Region restriction. Request filters do not limit which subnet information IAM authorizes. | Not applicable; no dependent action documented. | Grant only this action, Region-scoped. | Reveals subnet IDs, CIDRs, AZs, VPC relationships, public-IP settings, and tags for all subnets in that Region. | [EC2 IAM policy guidance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-for-amazon-ec2.html), [DescribeSubnets API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeSubnets.html). `Resource:"*"` and filter behavior documented. |
| `ec2:DescribeAvailabilityZones` | `DescribeAvailabilityZones`; supports the runbook's G4 Console step to inspect and select one available AZ in `us-east-1`. | No resource-level permission for EC2 `Describe*`. | **Yes.** | Region restriction; request filters are discovery filters, not an IAM boundary. Action-specific condition availability beyond Region: **Unverified — Security Review Required**. | Not applicable; no dependent action documented. | Needed if the operator must perform G4's live AZ inspection/selection; if G1 records the AZ in advance and Console behavior does not need discovery, reconsider omission. Restrict Region. | Reveals availability/constrained/opt-in zone metadata for the account/Region. | [EC2 IAM policy guidance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-for-amazon-ec2.html), [DescribeAvailabilityZones API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeAvailabilityZones.html). Discovery purpose and Resource wildcard documented. |

#### Optional Console support actions — validate necessity

Do not include these by default. Add only after a specific Console step demonstrates the action is called and required:

- `ec2:DescribeTags` may be needed by a Console page to render tag details. It is also a broad discovery permission; confirm actual use and keep it separate from create permissions.
- Further discovery calls are not presumed necessary. Identify any additional call from AWS Console behavior/audit evidence and assess it individually rather than granting `ec2:Describe*`.

#### Additional API actions required by approved network attributes

These actions are included because the accepted Console plan specifies the corresponding attributes. The exact IAM action/resource/condition rows still require validation against the current EC2 Service Authorization Reference before any permission is designed.

| IAM action | AWS API / Console operation and purpose | Supported IAM resource types | `Resource: "*"` required? | Applicable condition keys | Tag-on-create / dependent actions | Candidate least-privilege restriction | Residual shared-account risk | Documentation / validation status |
|---|---|---|---|---|---|---|---|---|
| `ec2:ModifyVpcAttribute` | `ModifyVpcAttribute`; set VPC `enableDnsSupport` and `enableDnsHostnames` as required by G2 if the creation flow has not already set them. EC2 requires separate requests for these two attributes. | VPC ARN is the candidate resource; exact action resource type: **Unverified — Security Review Required**. | **Unverified.** Candidate is a VPC ARN pattern at bootstrap, then the exact VPC ARN after creation. | Region conditions are supported for EC2. `ec2:Attribute` or attribute-specific key applicability to this action must be confirmed before use. | Not tag-on-create; no dependency documented. Whether the chosen Console flow invokes it: confirm before granting. | Permit only after VPC ID is known; scope to the exact BranchRoute VPC ARN. If supported, constrain to only DNS support/hostname attributes. Do not allow modification of a default or Lab VPC. | If attribute-level conditions are unsupported, permission scoped only to the VPC ARN may allow changing other attributes of that BranchRoute VPC. Other policy grants can widen this further. | [ModifyVpcAttribute API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifyVpcAttribute.html), [EC2 authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html). API parameters documented; action resource/attribute conditions and Console necessity: **Unverified — Security Review Required**. |
| `ec2:DescribeVpcAttribute` | `DescribeVpcAttribute`; inspect and evidence the VPC's DNS resolution and hostname settings for G2. | EC2 `Describe*` actions do not support resource-level permissions. | **Yes.** | Region restriction; exact extra condition keys not required for this inspection and remain unverified. | Not applicable; no dependent action documented. | Grant only this read action and restrict Region; do not grant broad `ec2:Describe*`. | `Resource:"*"` means the IAM permission is not limited to the BranchRoute VPC; request `VpcId` identifies what is inspected, not the authorization boundary. | [DescribeVpcAttribute API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeVpcAttribute.html), [EC2 IAM policy guidance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-for-amazon-ec2.html). API purpose/attributes and Describe wildcard limitation documented. |
| `ec2:ModifySubnetAttribute` | `ModifySubnetAttribute`; set `MapPublicIpOnLaunch=true` as required at G4 if not already set through the Console create flow. | Subnet ARN is the candidate resource; exact action resource type: **Unverified — Security Review Required**. | **Unverified.** Candidate is a subnet ARN pattern at bootstrap, then the exact BranchRoute subnet ARN after creation. | Region conditions are supported for EC2. Attribute condition support for limiting this action specifically to `MapPublicIpOnLaunch` must be verified; do not assume it. | Not tag-on-create; no dependency documented. | Permit only after subnet ID is known and scope to its exact ARN. If supported, constrain the modified attribute/value to MapPublicIpOnLaunch=true. Do not permit other subnet modifications without separate review. | Without a supported attribute condition, this may allow changes to other properties of the targeted subnet, although exact ARN scope excludes other subnets. | [ModifySubnetAttribute API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifySubnetAttribute.html), [EC2 authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html). API parameter documented; exact resource/attribute condition support and Console necessity: **Unverified — Security Review Required**. |

### Stage A — Bootstrap permission lifecycle

Use a deliberately short-lived, phased bootstrap rather than a standing wildcard create grant:

1. **A1 — Create the VPC:** Permit `ec2:CreateVpc` only in `us-east-1`; require all five canonical key/value pairs on the `CreateVpc` request using supported tag conditions; and constrain the separate `ec2:CreateTags` allow to VPC create-time tagging (`ec2:CreateAction=CreateVpc`) and the allowed tag keys. Keep the existing `Name=branchroute-prod-vpc` separately. Use an account/Region VPC ARN pattern if confirmed supported. Because AWS returns the new VPC ID only after creation and the `ec2:VpcID` output condition must be `*`, this cannot ensure only one VPC is created or enforce the exact VPC CIDR through that output-ID key.
2. **A1b — Configure and verify VPC DNS attributes:** Once the VPC ID is returned, enable DNS resolution and DNS hostnames using the corresponding VPC attribute operation if the approved Console flow did not set them during creation. These are separate attribute requests. Restrict any `ec2:ModifyVpcAttribute` grant to the exact new VPC and only to these attributes if action-specific conditions support that. Read back both values using `ec2:DescribeVpcAttribute`. If exact attribute restriction is unsupported, record the residual permission scope and require approval before granting.
3. **A2 — Record and bind the VPC:** Record the actual VPC ID/ARN from the Console and verify it is the BranchRoute VPC with CIDR `10.20.0.0/16`, DNS settings, and correct tags. Before subnet creation, revise the temporary permissions so `ec2:CreateSubnet` applies only to the recorded VPC ARN and uses the `ec2:Vpc` condition only if the current action row confirms support. This prevents a subnet create grant from targeting the default VPC or Laboratory VPC once that resource ID is known.
4. **A3 — Create and configure the subnet:** Permit the intended subnet-create operation in the exact VPC, Region, and all five canonical tag key/value pairs through supported conditions on `CreateSubnet`. The desired `10.20.1.0/24` CIDR and selected AZ must be specified in the reviewed Console configuration and checked at G1/G4. Do not claim IAM enforces either value until exact `CreateSubnet` condition-key support is confirmed. IAM authorization by itself may allow multiple subnets in the permitted VPC unless a documented supported restriction can prevent repeated creates. Set `MapPublicIpOnLaunch=true` using `ec2:ModifySubnetAttribute` if the Console create flow does not set it, then inspect the resulting subnet. Scope any modify grant to the recorded subnet and restrict it to this attribute only if supported; otherwise record its broader attribute-modification reach and obtain approval first.
5. **Remove bootstrap authority:** Once the VPC and subnet IDs and attributes are recorded and verified, remove `CreateVpc` and `CreateSubnet` from the bootstrap permission set unless ongoing recreation is separately approved. Remove temporary attribute-write permissions if not required for maintenance. Any continuing operation permissions should use exact resource ARNs and resource/tag conditions where the actions support them.

`aws:RequestedRegion` and `ec2:Region` are documented for all EC2 actions and can restrict the action's requested Region to `us-east-1`. They do not limit the account-wide effects of discovery within that Region. `aws:RequestTag` and `aws:TagKeys` are documented IAM tag controls, and the VPC/subnet APIs accept tag specifications; however, mandatory tag enforcement and `ec2:CreateTags` dependent authorization must be verified against the current action-specific reference and simulated for both create requests.

### Stage B — Post-creation scope and checks

After authorized Console creation and validation:

1. Record the VPC ID and ARN, subnet ID and ARN, selected AZ name and ID, CIDRs, tags, and evidence of the Console settings in the approved configuration record. Do not infer an ID or mark a resource as existing before read-back.
2. Re-run the effective-permissions analysis over applicable identity policies, permissions boundaries, session policies, resource policies, organization policies, and any other authorization mechanisms. Check both direct grants and indirect escalation paths.
3. Remove temporary `ec2:CreateVpc` and `ec2:CreateSubnet` bootstrap allows and any temporary attribute-write permissions, or obtain a separately reviewed exception if ongoing recreation/maintenance is necessary. Narrow subsequent network operations to these recorded resource ARNs and required tag conditions wherever the actions support resource scoping.
4. Keep `DescribeVpcs`, `DescribeSubnets`, `DescribeAvailabilityZones`, and `DescribeVpcAttribute` separate because they require `Resource: "*"`; restrict them to `us-east-1`, grant only actions proven necessary, and record the accepted discovery exposure.
5. Verify the default VPC is unchanged and that no subnet was created in it. Verify Laboratory-owned VPCs, subnets, and the Terraform state backend were not modified. These are validation requirements, not claims that validation has occurred.

### Shared-account security analysis and negative tests

| Threat / scenario | Candidate control or test | Limitation / expected result |
|---|---|---|
| Account-wide discovery exposes Laboratory/default VPC topology | Simulate each describe permission; review that only named describe calls are allowed and test in the Console before provisioning. | `Describe*` requires `Resource:"*"`; filters cannot prevent discovery of other resources. This residual read exposure must be accepted or the Console workflow redesigned. |
| Unauthorized additional VPCs | Simulate `CreateVpc` with wrong Region; each of the five required tag keys omitted or given a wrong value/case; and disallowed tag keys. Review whether creation can be reduced after bootstrap. | Conditions on the create action can require tags only if the action supports those keys. A `CreateTags` grant by itself does not block an untagged create. Without a known output ID, IAM cannot use the result-ID condition to limit the create to one preselected VPC. No supported CIDR condition has been established here. |
| Unauthorized subnet in default or Lab VPC | Before A2, do not allow subnet creation with unbound VPC scope. After recording VPC ID, simulate `CreateSubnet` using the exact VPC resource and verified `ec2:Vpc` condition; test denial for default- and Lab-VPC ARNs. | Exact `CreateSubnet` resource and `ec2:Vpc` support must be verified. If no supported VPC binding is available, mark **Unverified — Security Review Required** and do not issue the subnet-create grant. |
| Unauthorized subnet count, CIDR, or AZ | Simulate missing/incorrect request values if supported condition keys are found; compare actual requested values against G1 specification before Console submit and validate result afterward. | This research did not establish supported IAM condition keys to enforce the required IPv4 CIDRs or AZ for `CreateVpc`/`CreateSubnet`. Console review is not equivalent to IAM enforcement; repeated creates may remain possible. |
| Modification of default VPC or Lab network | Simulate requests for `ec2:ModifyVpcAttribute`, `ec2:DeleteVpc`, `ec2:ModifySubnetAttribute`, subnet modify/delete, and other write actions against default/Lab resource ARNs; verify denial by the complete effective policy set. | If approved, attribute modifications are limited to recorded BranchRoute VPC/subnet ARNs and the documented DNS/public-IP-on-launch settings only. Other attached policies or account administrator privileges can change the outcome. No destructive test is permitted. |
| Lab Terraform backend access or modification | Simulate the provisioning principal against relevant S3/backend actions and inspect effective permissions/resource policies; use non-mutating denied-access checks. | No S3 action is proposed. The IAM role cannot contain an assumed promise about controls in other policies; account admin remains able to bypass. Do not perform write/delete tests. |
| Broad `ec2:CreateTags` used to alter ownership tags | Simulate direct tag calls on existing VPCs/subnets and on unrelated Lab resources; require denial outside create-time `ec2:CreateAction` contexts and constrain tag keys/values/resources. | `CreateTags` may undermine tag-based access controls if broadly granted. Exact EC2 action-specific condition support and Console behavior require policy simulation and authorized tests. |
| IAM condition or dependency gap | Simulate create calls with all five canonical pairs, with each pair omitted or altered in turn, with incorrect key/value casing, and with an unapproved extra key. Verify creation-action conditions and `ec2:CreateTags` dependencies separately. | EC2 action dependencies and conditions vary; the action-level Service Authorization Reference must be checked at implementation time. `ec2:CreateTags` authorization alone does not require that create tags be present. |

For the attribute actions, include negative simulations for attempts to change the default VPC, a Laboratory VPC/subnet, or any attribute other than the approved DNS settings or `MapPublicIpOnLaunch`. If the exact attribute cannot be constrained by a documented IAM condition, treat the broader permission as unresolved and do not grant it without explicit review and approval.

Policy simulation and non-mutating authorization tests should precede implementation-stage live tests. For supported EC2 actions, `DryRun` may test authorization without performing the action; do not invoke destructive or mutating tests. Simulation/DryRun does not establish the behavior of every Console path, applicable resource policy, or organization control and is not proof of full isolation.

### AWS documentation references

- [Amazon EC2 Actions, resources, and condition keys](https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html) — authoritative per-action resource, condition, dependent-action, and tagging reference; recheck at implementation.
- [Identity-based policies for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-for-amazon-ec2.html) — EC2 `Describe*` resource-scope limitations, Region conditions, resource-ID condition limitations, and authorization guidance.
- [EC2 Console IAM policy examples](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-ec2-console.html) — Console discovery permissions and `Resource:"*"` limitations.
- [Grant permission to tag EC2 resources during creation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/supported-iam-actions-tagging.html) — create-time `ec2:CreateTags` authorization, `ec2:CreateAction`, `aws:RequestTag`, and `aws:TagKeys` behavior.
- [CreateVpc API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVpc.html) and [CreateSubnet API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateSubnet.html) — API inputs, VPC/subnet ID timing, and tag specifications.
- [ModifyVpcAttribute API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifyVpcAttribute.html), [DescribeVpcAttribute API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeVpcAttribute.html), and [ModifySubnetAttribute API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_ModifySubnetAttribute.html) — DNS and public-IP-on-launch configuration/inspection operations required by the approved network settings.
- [IAM tag-based access controls](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html) — request/resource tag conditions and limitations of tag-based controls.

## Phase 1 Infrastructure Permission Matrix — Pending

This document does not define or grant the provisioning role's infrastructure permissions. The following service categories are the intended design scope for a separate least-privilege policy review; no broad EC2 allow policy is proposed here:

| Service category | Intended scope | Status |
|---|---|---|
| VPC and subnet | Approved Phase 1 VPC and single public subnet | Candidate analysis in G0 Step 6F; action-level validation and approval pending |
| Internet Gateway and routing | Required attachment, route table, routes, and association | Pending detailed action/resource design |
| Security groups | Approved Phase 1 security group only | Pending detailed action/resource design |
| EC2 instance | One approved Phase 1 instance; pass-role and instance-profile controls required | Pending detailed action/resource design |
| EBS | Approved encrypted instance storage | Pending detailed action/resource design |
| Elastic IP | Allocation/association only if separately approved | Pending approval and detailed action/resource design |
| Read-only inspection and validation | Necessary inspection of approved BranchRoute foundation | Pending detailed action/resource design |

## Related documentation

- [Governing IAM access-strategy ADR](ADR-branchroute-production-iam-access-strategy.md)
- [Shared-account strategy ADR](ADR-use-platform-engineering-aws-account-for-branchroute.md)
- [Phase 1 provisioning strategy ADR](ADR-provisioning-strategy-branchroute-phase-1-aws-foundation.md)
- [Phase 1 AWS Foundation Console Implementation Plan](phase-1-aws-foundation-console-implementation-plan.md)
