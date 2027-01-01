---
reviewed: 2026-12-26
severity: Awareness
pillar: Cost Optimization
category: CO:07 Component costs
resource: Virtual Machine
resourceType: Microsoft.Compute/snapshots
online version: https://azure.github.io/PSRule.Rules.Azure/en/rules/Azure.VM.IncrementalSnapshot/
---

# Use incremental snapshots for managed disks

## SYNOPSIS

Use incremental snapshots for managed disks to reduce storage costs.

## DESCRIPTION

Azure managed disk snapshots default to full snapshots when `properties.incremental` is omitted or set to `false`.
Full snapshots store the full disk snapshot each time they are created,
and can be billed on higher-cost tiers such as Premium SSD.

Incremental snapshots store only the delta changes since the previous snapshot after the initial snapshot.
They are billed only for the used data on the first snapshot and changed blocks on subsequent snapshots.
Incremental snapshots are always stored on Standard HDD storage regardless of the source disk tier.
Incremental snapshots also support cross-region copying,
whereas full snapshots cannot be copied directly across regions.

## RECOMMENDATION

Consider configuring managed disk snapshots with `properties.incremental` set to `true` to reduce storage costs.

## EXAMPLES

### Configure with Bicep

To deploy managed disk snapshots that pass this rule:

- Set the `properties.incremental` property to `true`.

For example:

```bicep
resource snapshot 'Microsoft.Compute/snapshots@2025-01-02' = {
  name: name
  location: location
  sku: {
    name: 'Standard_ZRS'
  }
  properties: {
    creationData: {
      createOption: 'Copy'
      sourceResourceId: sourceDiskResourceId
    }
    incremental: true
  }
}
```

### Configure with Azure template

To deploy managed disk snapshots that pass this rule:

- Set the `properties.incremental` property to `true`.

For example:

```json
{
  "type": "Microsoft.Compute/snapshots",
  "apiVersion": "2025-01-02",
  "name": "[parameters('name')]",
  "location": "[parameters('location')]",
  "sku": {
    "name": "Standard_ZRS"
  },
  "properties": {
    "creationData": {
      "createOption": "Copy",
      "sourceResourceId": "[parameters('sourceDiskResourceId')]"
    },
    "incremental": true
  }
}
```

## NOTES

This rule applies to snapshots created with `properties.creationData.createOption` set to `Copy` or `CopyStart`.
Snapshots created with other options such as `Import` or `Upload` are ignored.

Incremental snapshots require `Microsoft.Compute/snapshots` API version `2019-07-01` or later
(`2020-12-01` or later for cross-region copy).

Consider keeping a full snapshot when you explicitly require:

- A standalone point-in-time snapshot that does not depend on an incremental snapshot family.
- Premium SSD storage for the snapshot.

## LINKS

- [CO:07 Component costs](https://learn.microsoft.com/azure/well-architected/cost-optimization/optimize-component-costs)
- [Create an incremental snapshot](https://learn.microsoft.com/azure/virtual-machines/disks-incremental-snapshots)
- [Managed Disks pricing](https://azure.microsoft.com/pricing/details/managed-disks/)
- [Azure template reference](https://learn.microsoft.com/azure/templates/microsoft.compute/snapshots#snapshotproperties)
