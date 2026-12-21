---
name: "agent-identity-lifecycle-policy"
description: "Create Microsoft Entra agent identity lifecycle policies via Microsoft Graph (attestation, sponsor, inactivity rules). Use for any agent identity governance, lifecyclePolicies, or sponsor/attestation policy request."
---

# Agent identity lifecycle policies (Microsoft Graph)

This skill creates `agentIdentityLifecyclePolicy` objects in Entra ID Governance through Microsoft Graph. A policy evaluates compliance rules against agent identities and, when an agent stays noncompliant past its grace period, runs an enforcement action (for example disable, then delete). Use it whenever the user wants to govern agent identities: require periodic attestation, require sponsors, expire inactive agents, or notify admins about noncompliant agents. Trigger even if the user never says "lifecycle policy" (for example "make sure every agent has an owner" or "clean up stale agents").

## Endpoint

```
POST https://graph.microsoft.com/v1.0/identityGovernance/lifecycleWorkflows/lifecyclePolicies
Content-Type: application/json
```

The API was promoted from beta to v1.0 in November 2026. Default to v1.0. Use `/beta` only if the user needs a preview-only feature, and say so.

**Permission:** `LifecyclePolicies-AgentId.ReadWrite.All` (delegated or application). Reading policies needs only `LifecyclePolicies-AgentId.Read.All`. Guest policies use a different permission family (`LifecyclePolicies-Guests.*`); do not mix them up, because each permission applies only to its own subject type.

## Reference payload

This is the known-good shape. Start from it and change only what the user asked for.

```json
{
  "@odata.type": "#microsoft.graph.identityGovernance.agentIdentityLifecyclePolicy",
  "displayName": "Agent attestation with sponsor requirement",
  "description": "Requires attestation every 90 days and at least 1 sponsor",
  "isEnabled": true,
  "enforcementAction": {
    "@odata.type": "#microsoft.graph.identityGovernance.disableThenDeleteEnforcementAction",
    "deletionGracePeriodInDays": 30
  },
  "scope": null,
  "rules": [
    {
      "@odata.type": "#microsoft.graph.identityGovernance.periodicAttestationRule",
      "isEnabled": true,
      "attestationIntervalInDays": 30
    },
    {
      "@odata.type": "#microsoft.graph.identityGovernance.sponsorPresenceRule",
      "isEnabled": false,
      "minimumSponsorCount": 1
    }
  ],
  "notificationSchedule": {
    "@odata.type": "#microsoft.graph.identityGovernance.lifecyclePolicyNotificationSettings",
    "additionalFallbackRecipients": ["admins@org.com"],
    "offsetsAfterNonComplianceInDays": [14, 7, 1]
  }
}
```

## Why the payload looks this way

- **Every nested object carries its own `@odata.type`.** `lifecyclePolicy`, `lifecyclePolicyRule` and the enforcement action are abstract types, so Graph cannot guess the derived type. A missing type is the most common cause of a 400 error.
- **`rules`** are evaluated independently. Any single violation makes the policy noncompliant for that agent. A policy allows at most 10 rules.
- **Rule types:**
  - `periodicAttestationRule`: `attestationIntervalInDays`
  - `sponsorPresenceRule`: `minimumSponsorCount`
  - `inactivityRule`: flags agents with no sign-in activity (confirm the threshold property name in the current docs before using it)
  - `accessPackageAssignmentRequiredRule` and `invitationRedemptionRule` exist in v1.0 but mainly serve guest policies; do not put them on an agent policy unless the docs say they apply.
- **Per-rule `gracePeriodInDays`** (0 to 30) is optional. If omitted, the policy-level grace period applies. If several rules are violated, the earliest grace-period expiry starts the enforcement sequence; grace periods are not added together.
- **`scope: null`** means the policy applies to all agent identities. Narrow it with a subject set when the user wants a subset: `selectedObjectsSubjectSet`, `allExcludingSpecificObjectsSubjectSet`, `allExcludingGroupsSubjectSet`, `selectedAgentBuilderPlatformsSubjectSet`, or `allExcludingAgentBuilderPlatformsSubjectSet`. Look up the exact property names in the docs before writing one, since they are not shown in the reference payload.
- **`enforcementAction`** `disableThenDeleteEnforcementAction` disables a noncompliant agent first, then deletes it after `deletionGracePeriodInDays`. Deletion is destructive, so confirm the value with the user.
- **`notificationSchedule.offsetsAfterNonComplianceInDays`** are days after an agent becomes noncompliant when notifications go out. `additionalFallbackRecipients` receive them in addition to sponsors, and act as the fallback when an agent has no sponsor.

## Workflow

1. **Gather intent.** Ask only for what is missing: which rules (and thresholds), which agents are in scope, what enforcement should happen, who gets notifications. Reuse values from the reference payload as defaults and say which defaults you used.
2. **Warn before enabling enforcement.** A policy with `isEnabled: true` and a delete action can disable and remove real agents. Unless the user clearly wants it live, suggest creating it with `"isEnabled": false` first, reviewing the policy report for who would be affected, then enabling it.
3. **Build the request.** Produce the JSON body and, depending on what the user uses, one of:
   - a raw HTTP request (as above)
   - Microsoft Graph PowerShell: `New-MgBetaIdentityGovernanceLifecycleWorkflowLifecyclePolicy` (confirm the v1.0 cmdlet name; module naming has shifted between beta and v1.0)
   - `curl` with a bearer token
4. **Do not send it yourself.** This workspace has no access to the user's tenant. Give them a ready-to-run request and the permission they must consent to.
5. **Validate before handing over.** Check that every object has `@odata.type`, rule count is 10 or fewer, grace periods are 0 to 30, and `minimumSponsorCount` and the attestation interval are positive integers.

## After creation

- A successful POST returns `201 Created` with the policy, including its generated `id` and `policySource` (administrator-created, as opposed to the built-in system default).
- Evaluation order across multiple policies is controlled by `lifecyclePolicyPriorityConfigurations` on `lifecycleWorkflows`. If the user has several policies, mention this.
- Soft-deleted policies can be listed under the deleted items container and restored with `lifecyclePolicy: restore`.
- Individual rules cannot be updated directly in v1.0. To change a rule, update the policy as a whole.

## Common errors

| Symptom | Likely cause |
|---|---|
| 400 about an abstract or unknown type | Missing or misspelled `@odata.type` on the policy, rule, or enforcement action |
| 403 Forbidden | Token lacks `LifecyclePolicies-AgentId.ReadWrite.All`, or admin consent not granted |
| 400 on rules | More than 10 rules, or a rule type that does not apply to agent policies |
| 400 on grace period | `gracePeriodInDays` outside 0 to 30 |

## Keeping this skill honest

This API is new and still evolving. If the user asks for a property or rule type not listed here, check the current docs at learn.microsoft.com (search `agentIdentityLifecyclePolicy` and `lifecyclePolicyRule`) instead of guessing, and tell the user which parts you verified.