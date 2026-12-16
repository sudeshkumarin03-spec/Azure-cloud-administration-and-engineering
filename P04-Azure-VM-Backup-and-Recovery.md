# Project 04 — Azure VM Backup and Recovery

Deploy a Recovery Services vault with Bicep, protect an existing Azure VM using Azure CLI, verify the backup job, and perform a restore drill into an isolated target. The implementation defaults to the vault's built-in backup policy so you can complete the lab without encoding organization-specific retention requirements.

## Architecture

```mermaid
flowchart LR
  VM[Protected Azure VM] -->|Scheduled backup| Vault[Recovery Services vault]
  Vault --> RP[Recovery points and retention]
  RP --> Restore[Restore as new VM or disks]
  Restore --> Isolated[Isolated test resource group/VNet]
  Isolated --> Check[Owner validates boot, data, service]
```

## Prerequisites

- Existing supported Azure VM, resource group, and subscription. Project 01 can create a lab VM.
- Azure CLI and Bicep; permissions for vault creation and VM backup protection.
- Decide RPO/RTO, retention, recovery region, test target, and application validation before enabling protection.
- Backup storage and protected instances incur charges. Review pricing and vault redundancy for your region before deployment.

## Step-by-step implementation

1. Sign in and choose the subscription containing the source VM:

   ```bash
   az login
   az account set --subscription <subscription-id>
   ```

2. Create a dedicated vault resource group in the VM's region (or approved backup region):

   ```bash
   az group create -n rg-az-backup-lab -l eastus
   ```

3. Preview and deploy the vault:

   ```bash
   az deployment group what-if -g rg-az-backup-lab -f infra/vault.bicep
   az deployment group create -n backup-vault -g rg-az-backup-lab -f infra/vault.bicep
   vaultName=$(az deployment group show -g rg-az-backup-lab -n backup-vault --query properties.outputs.vaultName.value -o tsv)
   echo "$vaultName"
   ```

4. Protect the VM with the vault default policy using the included PowerShell helper:

   ```powershell
   .\scripts\Protect-AzureVm.ps1 -VaultResourceGroup rg-az-backup-lab -VaultName '<vault-name-from-output>' -VmResourceGroup <vm-resource-group> -VmName <vm-name>
   ```

   The helper resolves the VM resource ID and calls `az backup protection enable-for-vm`.

5. Trigger an on-demand backup (after protection is enabled) and inspect jobs:

   ```bash
   az backup item list --resource-group rg-az-backup-lab --vault-name "$vaultName" --backup-management-type AzureIaasVM --workload-type VM --output table
   az backup protection backup-now --resource-group rg-az-backup-lab --vault-name "$vaultName" --container-name <protected-item-container> --item-name <protected-item-name> --backup-management-type AzureIaasVM --retain-until <DD-MM-YYYY>
   az backup job list --resource-group rg-az-backup-lab --vault-name "$vaultName" --output table
   ```

   Use the protected item/container names shown by `az backup item list`; verify the command syntax with `az backup protection backup-now -h` for the installed CLI version.

6. After a successful recovery point exists, open the vault in Azure Portal, select the protected VM, choose a recovery point, then choose **Create new** or **Restore disks**. Target an isolated resource group and VNet; do not replace production disks in a routine drill.

7. Monitor the restore job. Validate OS boot, expected data, application dependencies, and access controls. Record restore duration and recovered point against the RTO/RPO.

8. Have the workload owner approve cleanup, then remove only temporary restore resources. Keep the vault/protection while the workload still requires backups.

## Files

- `infra/vault.bicep` — Recovery Services vault with soft delete enabled.
- `scripts/Protect-AzureVm.ps1` — enables VM protection using the vault default policy.

## Cleanup

Do not delete a vault that protects real workloads. For a disposable lab, first stop protection and retain/delete backup data only according to your retention policy, then remove the vault resource group. Confirm no protected items remain.

## References

- [Back up a VM with Azure CLI](https://learn.microsoft.com/en-us/azure/backup/quick-backup-vm-cli)
- [Restore Azure VMs using Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)






