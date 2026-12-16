# Azure Cloud Admin + Engineer Portfolio Projects

Five independent, practical Azure projects designed to demonstrate infrastructure deployment and operational administration. Each folder is structured to be copied into its own GitHub repository.

| Project | Engineering focus | Administration focus | Main tools |
| --- | --- | --- | --- |
| [01 Secure Linux VM](01-secure-linux-vm.md) | Repeatable compute/network deployment with Bicep | VM access and security configuration | Azure CLI, Bicep |
| [02 Network Segmentation](02-Network-Segmentation-with-Bicep.md) | VNet/subnet/NSG design as code | Effective rules and connectivity troubleshooting | Azure CLI, Bicep, Network Watcher |
| [03 VM Monitoring and Alerts](03-VM-Monitoring-and-Alerting.md) | Log Analytics, DCR, AMA, alert rule deployment | Alert response and telemetry validation | Azure CLI, Bicep, KQL |
| [04 VM Backup and Recovery](P04-Azure-VM-Backup-and-Recovery.md) | Vault deployment and protection workflow | Backup job verification and restore drill | Azure CLI, Bicep |
| [05 Patch Operations](P05-Patch-Operations-for-Azure-VMs.md) | Repeatable patch assessment/install workflow | Change control, rollout, validation | Azure CLI, PowerShell, Update Manager |

## Use these safely

- These are portfolio lab implementations, not a claim that they are deployed in production.
- Review each project's prerequisites and estimated resource costs before deploying. VM, disk, public IP, Log Analytics ingestion/retention, and backup storage can incur charges.
- Use a non-production subscription, least-privilege access, and your own parameter values. Never commit secrets, private keys, tenant data, or subscription-specific identifiers.
- Deploy and clean up each project independently. Project 03 and 04 operate on a VM you provide or create with Project 01.

## Suggested GitHub presentation

Create one repository per folder, copy that folder's contents to the repository root, and use its `README.md` as the landing page. Replace placeholder author details and add sanitized screenshots or deployment evidence only after you run the project yourself.
