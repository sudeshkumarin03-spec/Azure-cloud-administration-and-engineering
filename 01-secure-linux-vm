# Project 01 — Secure Linux VM Baseline

Deploy a small Ubuntu Linux VM with Bicep, a virtual network, subnet, network security group, and a static public IP. SSH is restricted to a caller-supplied administrator CIDR and uses a public key. This is a learning baseline; production workloads should prefer private access through VPN, ExpressRoute, or Azure Bastion.

## Architecture

```mermaid
flowchart LR
    Admin[Admin public IP CIDR] -->|TCP 22 allowed| NSG[NSG: SSH source restricted]
    Internet[Internet] --> PIP[Static public IP]
    PIP --> NIC[VM network interface]
    NSG --> NIC
    NIC --> VM[Ubuntu Linux VM]
    NIC --> VNET[VNet 10.20.0.0/16]
    VNET --> SUB[Workload subnet 10.20.1.0/24]
```

## Prerequisites

- Azure subscription with permission to create resource groups and compute/network resources.
- Azure CLI and Bicep support (`az bicep install` if needed).
- SSH public key (for example, `~/.ssh/id_ed25519.pub`). Never use or upload the private key.
- An administrator public IP in CIDR notation, such as `203.0.113.10/32` (replace this documentation-only example with your actual trusted IP).

## Step-by-step deployment

1. Sign in and select the intended subscription:

   ```bash
   az login
   az account set --subscription <subscription-id>
   az account show --output table
   ```

2. Create a dedicated lab resource group:

   ```bash
   az group create --name rg-az-secure-vm-lab --location eastus
   ```

3. From this project folder, validate the template:

   ```bash
   az deployment group what-if --resource-group rg-az-secure-vm-lab --template-file infra/main.bicep --parameters adminUsername=azureadmin adminSshPublicKey="<paste-public-key>" adminSourceCidr="<your-ip>/32"
   ```

4. Review the planned public IP, VM size, NSG rule, and region. Deploy only after confirming the source CIDR is correct:

   ```bash
   az deployment group create --name secure-vm --resource-group rg-az-secure-vm-lab --template-file infra/main.bicep --parameters adminUsername=azureadmin adminSshPublicKey="<paste-public-key>" adminSourceCidr="<your-ip>/32"
   ```

5. Read the outputs and connect:

   ```bash
   az deployment group show --resource-group rg-az-secure-vm-lab --name secure-vm --query properties.outputs --output json
   ssh azureadmin@<vmPublicIp>
   ```

6. Confirm the effective NSG rules and VM health in Azure Portal. From another network not in the allowed CIDR, SSH should not be reachable.

## Files

- `infra/main.bicep` — VNet, subnet, NSG, public IP, NIC, and Linux VM.

## Security notes

- SSH password authentication is disabled; the template requires an SSH public key.
- Inbound SSH is source-restricted. Avoid `0.0.0.0/0`.
- The public IP is for a short-lived lab and can incur charges. Production systems should use private access and centralized ingress.
- Pin image versions and add update, monitoring, backup, identity, and policy controls before adapting this baseline for production.

## Cleanup

```bash
az group delete --name rg-az-secure-vm-lab --yes --no-wait
```

This removes all resources in the dedicated lab group. Confirm it contains no unrelated resources first.
