# Project 02 — Network Segmentation with Bicep

Create an isolated workload VNet with separate application and data subnets. The data subnet NSG allows TCP 1433 from the application subnet and denies other VNet-sourced inbound traffic. This demonstrates subnet-level controls as code; adapt ports and dependencies before using the pattern in a real environment.

## Architecture

```mermaid
flowchart LR
    subgraph VNET[workload VNet 10.30.0.0/16]
      subgraph APP[Application subnet 10.30.1.0/24]
        App[Application tier]
      end
      subgraph DATA[Data subnet 10.30.2.0/24]
        DB[Database tier]
        DataNSG[Data NSG]
      end
    end
    App -->|TCP 1433 allowed| DataNSG
    DataNSG --> DB
    Other[Other VNet sources] -. other inbound denied .-> DataNSG
```

## Prerequisites

- Azure CLI with Bicep support and permissions to deploy network resources.
- A non-production subscription. This project creates no VMs, so network resources have low direct cost; data transfer or attached services may incur charges.

## Step-by-step implementation

1. Sign in and select a subscription:

   ```bash
   az login
   az account set --subscription <subscription-id>
   ```

2. Create the lab group:

   ```bash
   az group create -n rg-az-network-lab -l eastus
   ```

3. Review the template deployment:

   ```bash
   az deployment group what-if -g rg-az-network-lab -f infra/main.bicep
   ```

4. Deploy the VNet and subnet security rules:

   ```bash
   az deployment group create -n network-segmentation -g rg-az-network-lab -f infra/main.bicep
   ```

5. Inspect subnets and effective security rules after attaching a NIC/VM to the relevant subnet:

   ```bash
   az network vnet subnet list -g rg-az-network-lab --vnet-name vnet-workload-lab -o table
   az network nsg rule list -g rg-az-network-lab --nsg-name nsg-data-lab -o table
   ```

6. For an end-to-end lab, attach an application test VM to `snet-app` and a database test VM to `snet-data`. Start a listener on TCP 1433 on the database test host, then test from the app host. Confirm TCP 1433 succeeds and an unapproved port is denied. Do not expose the test database publicly.

7. If connectivity fails, verify the listener and guest firewall, then use Network Watcher Connection Troubleshoot and inspect effective NSG rules and routes. See [Azure connectivity troubleshooting](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-troubleshoot-connectivity-problem-between-vms).

## Cleanup

```bash
az group delete -n rg-az-network-lab --yes --no-wait
```

Only delete a dedicated lab group.
