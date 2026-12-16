# Project 03 — VM Monitoring and Alerting

Onboard an existing Linux VM to Azure Monitor using Azure Monitor Agent (AMA), a Data Collection Rule (DCR), and a Log Analytics workspace. Add a CPU metric alert routed to an email Action Group.

## Architecture

```mermaid
flowchart LR
  VM[Existing Linux VM] --> AMA[Azure Monitor Agent]
  DCR[DCR: Linux Syslog] --> AMA
  AMA --> LAW[Log Analytics workspace]
  VM -->|Platform CPU metric| Rule[Metric alert: average CPU > 80%]
  Rule --> AG[Action Group]
  AG --> Email[Operations email]
```

## Prerequisites

- Existing Linux VM and its resource group. Project 01 can create one.
- Azure CLI with Bicep; permissions to create Monitor resources and update the VM identity/extension.
- Email address for alert testing. Log ingestion and retention may incur charges.

## Step-by-step implementation

1. Sign in and select the subscription containing the VM:

   ```bash
   az login
   az account set --subscription <subscription-id>
   ```

2. Enable the VM's system-assigned identity (required for AMA):

   ```bash
   az vm identity assign -g <vm-resource-group> -n <vm-name>
   ```

3. Create a separate monitoring resource group:

   ```bash
   az group create -n rg-az-monitor-lab -l eastus
   ```

4. Run what-if, supplying the VM's resource group, name, and an alert recipient:

   ```bash
   az deployment group what-if -g rg-az-monitor-lab -f infra/monitor.bicep -p vmResourceGroup=<vm-resource-group> vmName=<vm-name> alertEmail=<your-email>
   ```

5. Deploy:

   ```bash
   az deployment group create -n vm-monitoring -g rg-az-monitor-lab -f infra/monitor.bicep -p vmResourceGroup=<vm-resource-group> vmName=<vm-name> alertEmail=<your-email>
   ```

6. In Azure Portal, inspect the VM's Extensions and DCR association. Allow time for AMA to install and for logs to arrive.

7. In the Log Analytics workspace, query Linux Syslog data (table availability depends on configured streams):

   ```kusto
   Syslog
   | where TimeGenerated > ago(1h)
   | summarize Events=count() by Computer, Facility, SeverityLevel
   ```

8. Verify the Action Group recipient and alert rule scope/threshold. For a safe test, temporarily lower the alert threshold in a lab deployment or use the portal's alert test capability, then restore the intended threshold.

## Cleanup

Delete the monitoring resource group to remove its workspace, DCR, alert, and Action Group. To remove the identity added to a VM, assess dependencies first; the VM identity may be used by other services.

```bash
az group delete -n rg-az-monitor-lab --yes --no-wait
```

## References

- [Enable VM monitoring in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-enable)
- [Associate DCRs with Azure resources](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-associations)
