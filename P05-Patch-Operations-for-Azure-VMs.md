# Project 05 — Patch Operations for Azure VMs

Use a PowerShell wrapper around Azure CLI to assess patch availability for a CSV inventory and, only when explicitly requested, install Critical and Security patches. Pair one-off operations with Azure Update Manager maintenance configurations for controlled recurring schedules.

## Architecture

```mermaid
flowchart LR
  Inventory[Approved VM CSV] --> Script[Invoke-VmPatchWorkflow.ps1]
  Script --> Assess[Azure CLI patch assessment]
  Assess --> Review[Operator reviews scope and change]
  Review -->|Explicit -Install switch| Install[Install Critical/Security patches]
  Install --> Reboot[Reboot only if required]
  Reboot --> Validate[Validate VM and application health]
  Validate --> Record[Record status and exceptions]
  Script --> UAM[Azure Update Manager schedules]
```

## Prerequisites

- Windows PowerShell 5.1+ or PowerShell 7+, Azure CLI, and an authenticated Azure session.
- Permissions to read the VM and perform patch assessment; installation requires appropriate VM operation permissions.
- Approved maintenance window, tested backup/recovery point, app-owner contact, and rollback/escalation plan.
- The script is assessment-only unless `-Install` is supplied. Patch installation can reboot a VM.

## Step-by-step implementation

1. Sign in and choose the subscription:

   ```powershell
   az login
   az account set --subscription <subscription-id>
   ```

2. Copy `scripts/vms.csv.template` to `scripts/vms.csv` and fill in one row per VM. Supported OS values are `Linux` and `Windows`.

3. Run assessment only and review each result:

   ```powershell
   .\scripts\Invoke-VmPatchWorkflow.ps1 -InventoryPath .\scripts\vms.csv
   ```

   The script writes JSON result files under `reports/`. Review results and reconcile the planned scope with the change record.

4. For an approved change window, request installation explicitly:

   ```powershell
   .\scripts\Invoke-VmPatchWorkflow.ps1 -InventoryPath .\scripts\vms.csv -Install -ChangeReference CHG-12345
   ```

   The workflow processes rows sequentially and requests reboot only if required. Start with a canary VM; use separate CSVs/change windows for production rings.

5. Validate VM reachability, patch state, service health, monitoring alerts, and application transactions. Record failed updates and follow-up owners.

6. For recurring updates, use Azure Portal > Azure Update Manager > Schedule updates. Create a guest maintenance configuration, choose schedule/window, target, classifications, and reboot behavior, then review and attach it. Ensure the VM patch orchestration is set to **Customer Managed Schedules**. Consult the current [scheduled patching documentation](https://learn.microsoft.com/en-us/azure/update-manager/scheduled-patching).

## Files

- `scripts/Invoke-VmPatchWorkflow.ps1` — sequential assessment/install helper.
- `scripts/vms.csv.template` — safe inventory format; copy to `vms.csv` and keep environment data out of public GitHub.

## Cleanup

The script creates only local report files and does not create Azure resources. Remove the local reports and inventory file if they contain sensitive infrastructure details. Detach or delete a maintenance configuration only after checking for other VM assignments.

## References

- [Azure CLI VM patch commands](https://learn.microsoft.com/en-us/cli/azure/vm)
- [Azure Update Manager scheduled patching](https://learn.microsoft.com/en-us/azure/update-manager/scheduled-patching)
