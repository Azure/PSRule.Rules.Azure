---
severity: Awareness
pillar: Operational Excellence
category: OE:04 Tools and processes
resource: Policy
resourceType: Microsoft.Authorization/policyAssignments
online version: https://azure.github.io/PSRule.Rules.Azure/en/rules/Azure.Policy.AssignmentMessage/
---

# Set a non-compliance message for policy assignments

## SYNOPSIS

Policy assignments should set a default non-compliance message.

## DESCRIPTION

Policy assignments can configure non-compliance messages.
A non-compliance message that does not set `policyDefinitionReferenceId` is the default message for the assignment.
When a resource is denied, the message is shown to the user in the portal and in deployment errors.

Set a default non-compliance message to give a human readable reason for any denied deployments or changes.

## RECOMMENDATION

Consider setting a default non-compliance message for each policy assignment.

## EXAMPLES

### Azure templates

To deploy policy assignments that pass this rule:

- Set the `properties.nonComplianceMessages` property with at least one message.
- Do not set `policyDefinitionReferenceId` on the default message.

For example:

```json
{
    "comments": "Initiative assignment",
    "name": "assignment-001",
    "type": "Microsoft.Authorization/policyAssignments",
    "apiVersion": "2022-06-01",
    "properties": {
        "displayName": "Assignment 001",
        "description": "An example policy assignment.",
        "policyDefinitionId": "[subscriptionResourceId('Microsoft.Authorization/policySetDefinitions', 'initiative-001')]",
        "enforcementMode": "Default",
        "nonComplianceMessages": [
            {
                "message": "Resources must follow the organization tagging standard."
            }
        ]
    }
}
```

## LINKS

- [OE:04 Tools and processes](https://learn.microsoft.com/azure/well-architected/operational-excellence/tools-processes)
- [Azure Policy assignment structure](https://learn.microsoft.com/azure/governance/policy/concepts/assignment-structure#non-compliance-messages)
- [Azure deployment reference](https://learn.microsoft.com/azure/templates/microsoft.authorization/policyassignments)
