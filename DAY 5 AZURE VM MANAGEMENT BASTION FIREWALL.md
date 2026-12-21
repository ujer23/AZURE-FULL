# DAY 5 – AZURE VIRTUAL MACHINES, AVAILABILITY, EXTENSIONS, BASTION & FIREWALL

## Topics Covered
1. Deploying VMs from Azure Portal, PowerShell and Azure CLI
2. VM Availability Sets and Virtual Machine Scale Sets (VMSS)
3. Adding and managing VM Extensions
4. Managing VM lifecycle
5. Azure Bastion
6. Azure Firewall

> **Lab names used:** Resource Group = `myrg-day5`, Region = `CentralIndia`, VM = `myvm-day5`, VNet = `myvnet-day5`.
>
> **Important:** These are example names. Check your Azure subscription, region quota and pricing before deploying. VM sizes and service SKUs may not be available in every region.

---

# 1. Deploying a Virtual Machine

A Virtual Machine (VM) is a computer running in Azure. We can create it using the Portal (GUI), PowerShell or Azure CLI.

## A. Create VM from Azure Portal

1. Open https://portal.azure.com
2. Search **Virtual machines**.
3. Select **Create → Azure virtual machine**.
4. Select your Subscription and create/select a Resource Group.
5. Enter VM name: `myvm-day5`.
6. Select Region: `Central India`.
7. Select Image: Ubuntu Server 22.04 LTS.
8. Select a VM size available in your subscription.
9. Set username and SSH key/password authentication as required.
10. Configure networking and review inbound ports. Do not open SSH/RDP to everyone.
11. Select **Review + create → Create**.

## B. Create VM using PowerShell

### Install and connect (first-time setup)

Run PowerShell as Administrator:

```powershell
Install-Module -Name Az -Repository PSGallery -Force -AllowClobber
Import-Module Az
Connect-AzAccount
Get-AzSubscription
Set-AzContext -Subscription "YOUR-SUBSCRIPTION-ID"
```

### Create Resource Group

```powershell
New-AzResourceGroup -Name "myrg-day5" -Location "CentralIndia"
```

### Create Ubuntu VM

```powershell
$cred = Get-Credential
New-AzVM -ResourceGroupName "myrg-day5" -Name "myvm-day5" -Location "CentralIndia" -Image "Ubuntu2204" -Size "Standard_B2s" -Credential $cred
```

This simple command creates the VM and the required basic networking resources. The selected size must be available in your subscription and region.

### Check VM

```powershell
Get-AzVM -ResourceGroupName "myrg-day5"
Get-AzVM -ResourceGroupName "myrg-day5" -Name "myvm-day5" -Status
```

## C. Create VM using Azure CLI

### Login and select subscription

```bash
az login
az account list -o table
az account set --subscription "YOUR-SUBSCRIPTION-ID"
az account show
```

### Create Resource Group

```bash
az group create --name myrg-day5 --location centralindia
```

### Create Ubuntu VM

```bash
az vm create --resource-group myrg-day5 --name myvm-day5 --image Ubuntu2204 --size Standard_B2s --admin-username azureuser --generate-ssh-keys
```

### Check VM and public IP

```bash
az vm list --resource-group myrg-day5 -o table
az vm show --resource-group myrg-day5 --name myvm-day5 -d --query publicIps -o tsv
```

**Remember:**
- Portal = GUI (click and configure).
- PowerShell = Azure commands start mostly with `New-Az`, `Get-Az`, `Start-Az`.
- CLI = Azure commands start with `az`.

---

# 2. VM Availability Sets and Scale Sets

## A. Availability Set

**Easy meaning:** An Availability Set helps keep multiple VMs available by placing them across separate fault domains and update domains.

- **Fault domain:** Separate physical infrastructure, such as power and network components.
- **Update domain:** A group of VMs that can be restarted together during planned maintenance.
- It does not automatically create extra VMs or guarantee protection from every outage.

### PowerShell – create Availability Set

```powershell
New-AzAvailabilitySet -ResourceGroupName "myrg-day5" -Name "myAvailabilitySet" -Location "CentralIndia" -Sku "Aligned"
```

### Azure CLI – create Availability Set

```bash
az vm availability-set create --resource-group myrg-day5 --name myAvailabilitySet --location centralindia --sku aligned
```

### Show Availability Set

```powershell
Get-AzAvailabilitySet -ResourceGroupName "myrg-day5"
```

```bash
az vm availability-set list --resource-group myrg-day5 -o table
```

**Important:** An Availability Set is normally selected when creating VMs. Existing VMs generally cannot simply be moved into an Availability Set after deployment.

## B. Virtual Machine Scale Set (VMSS)

**Easy meaning:** VM Scale Sets manage a group of similar VMs. They can scale the number of VM instances up or down based on demand or configured autoscale rules.

Example: An online shopping website has more visitors during a sale. More VM instances can be added to handle the traffic.

### PowerShell – create VM Scale Set

```powershell
New-AzVmss -ResourceGroupName "myrg-day5" -VMScaleSetName "myScaleSet" -Location "CentralIndia" -SkuCapacity 2 -SkuName "Standard_B2s" -UpgradePolicyMode "Automatic"
```

### Azure CLI – create VM Scale Set

```bash
az vmss create --resource-group myrg-day5 --name myScaleSet --location centralindia --image Ubuntu2204 --instance-count 2 --vm-sku Standard_B2s --admin-username azureuser --generate-ssh-keys
```

### List VMSS instances

```powershell
Get-AzVmssVM -ResourceGroupName "myrg-day5" -VMScaleSetName "myScaleSet"
```

```bash
az vmss list-instances --resource-group myrg-day5 --name myScaleSet -o table
```

### Increase instance count to 3

```powershell
$vmss = Get-AzVmss -ResourceGroupName "myrg-day5" -VMScaleSetName "myScaleSet"
$vmss.Sku.Capacity = 3
Update-AzVmss -ResourceGroupName "myrg-day5" -Name "myScaleSet" -VirtualMachineScaleSet $vmss
```

```bash
az vmss scale --resource-group myrg-day5 --name myScaleSet --new-capacity 3
```

> **Note:** Changing capacity manually is scaling. Autoscaling needs separate autoscale settings and rules.

---

# 3. Adding and Managing VM Extensions

**Easy meaning:** VM Extensions are small tools that run inside or help configure a VM after it is created.

Example: We create an Ubuntu VM and use the Custom Script extension to install Nginx automatically.

## A. Install Nginx using PowerShell

```powershell
$settings = @{ commandToExecute = "sudo apt-get update && sudo apt-get install -y nginx" } | ConvertTo-Json -Compress
Set-AzVMExtension -ResourceGroupName "myrg-day5" -VMName "myvm-day5" -Name "nginx-extension" -Publisher "Microsoft.Azure.Extensions" -ExtensionType "CustomScript" -TypeHandlerVersion "2.1" -SettingString $settings
```

## B. Install Nginx using Azure CLI

```bash
az vm extension set --resource-group myrg-day5 --vm-name myvm-day5 --name CustomScript --publisher Microsoft.Azure.Extensions --settings '{"commandToExecute":"sudo apt-get update && sudo apt-get install -y nginx"}'
```

## Check extension status

PowerShell:

```powershell
Get-AzVMExtension -ResourceGroupName "myrg-day5" -VMName "myvm-day5"
```

CLI:

```bash
az vm extension list --resource-group myrg-day5 --vm-name myvm-day5 -o table
```

## Remove extension

PowerShell:

```powershell
Remove-AzVMExtension -ResourceGroupName "myrg-day5" -VMName "myvm-day5" -Name "nginx-extension" -Force
```

CLI:

```bash
az vm extension delete --resource-group myrg-day5 --vm-name myvm-day5 --name CustomScript
```

**Check Nginx inside Ubuntu:**

Connect to the VM using an approved connection method, then run:

```bash
sudo systemctl status nginx
sudo systemctl enable --now nginx
```

- `apt-get update` = refreshes the package list.
- `apt-get install -y nginx` = installs Nginx.
- `systemctl status nginx` = checks the Nginx service.

---

# 4. Managing VM Lifecycle

**VM lifecycle** means managing a VM from creation to deletion.

| Action | Easy meaning |
|---|---|
| Start | Turn on the VM |
| Stop | Shut down the guest OS; compute may remain allocated |
| Deallocate | Stop the VM and release compute allocation |
| Restart | Reboot the VM |
| Delete | Remove the VM resource |

## PowerShell commands

```powershell
# Start VM
Start-AzVM -ResourceGroupName "myrg-day5" -Name "myvm-day5"

# Stop and deallocate VM
Stop-AzVM -ResourceGroupName "myrg-day5" -Name "myvm-day5" -Force

# Restart VM
Restart-AzVM -ResourceGroupName "myrg-day5" -Name "myvm-day5"

# Check status
Get-AzVM -ResourceGroupName "myrg-day5" -Name "myvm-day5" -Status

# Delete VM
Remove-AzVM -ResourceGroupName "myrg-day5" -Name "myvm-day5" -Force
```

## Azure CLI commands

```bash
# Start VM
az vm start --resource-group myrg-day5 --name myvm-day5

# Stop VM (guest shutdown; may remain allocated)
az vm stop --resource-group myrg-day5 --name myvm-day5

# Deallocate VM (release compute allocation)
az vm deallocate --resource-group myrg-day5 --name myvm-day5

# Restart VM
az vm restart --resource-group myrg-day5 --name myvm-day5

# Check status
az vm get-instance-view --resource-group myrg-day5 --name myvm-day5 -o table

# Delete VM
az vm delete --resource-group myrg-day5 --name myvm-day5 --yes
```

**Important:** A stopped but still allocated VM can continue to incur compute charges. Deallocation releases compute allocation, but disks and other attached resources can still cost money.

---

# 5. Azure Bastion

**Easy meaning:** Azure Bastion provides secure RDP/SSH access to VMs through the Azure Portal using a browser. The VM does not need its own public IP for Bastion access.

Example: An administrator connects to a private Ubuntu VM through the Portal instead of exposing SSH (port 22) to the internet.

## Azure Portal steps

1. Open the VM's Virtual Network.
2. Create a subnet named exactly `AzureBastionSubnet` with a suitable address range (at least /26).
3. Search for **Bastions** and select Create.
4. Choose the same Resource Group, region and VNet.
5. Create/select a Standard static public IP as required by the selected Bastion SKU.
6. Deploy Bastion.
7. Open the VM → Connect → Bastion → enter VM credentials/key and connect.

## Azure CLI – create Bastion subnet

Use a VNet that already exists. The example below assumes its address space includes 10.0.2.0/26.

```bash
az network vnet subnet create --resource-group myrg-day5 --vnet-name myvnet-day5 --name AzureBastionSubnet --address-prefixes 10.0.2.0/26
```

## Create public IP

```bash
az network public-ip create --resource-group myrg-day5 --name bastionPublicIP --location centralindia --sku Standard --allocation-method Static
```

## Create Bastion

```bash
az network bastion create --resource-group myrg-day5 --name myBastion --location centralindia --vnet-name myvnet-day5 --public-ip-address bastionPublicIP --sku Basic
```

**Note:** Bastion deployment takes time and is a billed service. SKU features and requirements can vary. Make sure the VNet and subnet exist before running these commands.

---

# 6. Azure Firewall

**Easy meaning:** Azure Firewall is a managed network security service. It controls and filters network traffic using rules.

Example:
- Allow traffic to approved destinations.
- Block unwanted connections.
- Control outbound internet traffic from VMs.

## Azure Portal steps

1. Open the Virtual Network.
2. Create a subnet named exactly `AzureFirewallSubnet` (minimum /26 for a standard deployment).
3. Search **Firewalls** and select Create.
4. Choose Resource Group, region and VNet.
5. Create/select a Standard static public IP.
6. Deploy the firewall.
7. Configure firewall rules or a Firewall Policy.
8. Configure route tables (UDRs) where needed so the intended traffic passes through the firewall.

## Azure CLI – create Firewall subnet

The VNet must already exist and have enough unused address space.

```bash
az network vnet subnet create --resource-group myrg-day5 --vnet-name myvnet-day5 --name AzureFirewallSubnet --address-prefixes 10.0.3.0/26
```

## Create public IP

```bash
az network public-ip create --resource-group myrg-day5 --name firewallPublicIP --location centralindia --sku Standard --allocation-method Static
```

## Create Firewall

```bash
az network firewall create --resource-group myrg-day5 --name myFirewall --location centralindia --sku AZFW_VNet
```

## Create Firewall IP configuration

```bash
az network firewall ip-config create --resource-group myrg-day5 --firewall-name myFirewall --name firewallConfig --public-ip-address firewallPublicIP --vnet-name myvnet-day5
```

## Show Firewall

```bash
az network firewall show --resource-group myrg-day5 --name myFirewall
```

> **Important:** Creating the firewall alone does not automatically filter all VNet traffic. You must add firewall rules/policy and configure routing (UDRs) for the traffic you want to inspect. Azure Firewall is a billed service.

---

# 7. Quick Difference – Bastion vs Firewall

| Azure Bastion | Azure Firewall |
|---|---|
| Used to connect to VMs securely | Used to filter network traffic |
| Provides browser-based SSH/RDP access | Controls allowed and blocked traffic |
| Helps avoid public IP on each VM | Protects network traffic |
| Administrator access service | Network security service |

# 8. Quick Revision Commands

## PowerShell

```powershell
Connect-AzAccount
New-AzResourceGroup
New-AzVM
Get-AzVM
Start-AzVM
Stop-AzVM
Restart-AzVM
New-AzAvailabilitySet
New-AzVmss
Set-AzVMExtension
Get-AzVMExtension
Remove-AzVM
```

## Azure CLI

```bash
az login
az group create
az vm create
az vm list
az vm start
az vm stop
az vm deallocate
az vm restart
az vm availability-set create
az vmss create
az vmss scale
az vm extension set
az network bastion create
az network firewall create
```

# 9. Lab Cleanup – Avoid Unwanted Charges

If all Day 5 lab resources were created inside this dedicated Resource Group and you no longer need them, delete the complete Resource Group.

PowerShell:

```powershell
Remove-AzResourceGroup -Name "myrg-day5" -Force
```

Azure CLI:

```bash
az group delete --name myrg-day5 --yes --no-wait
```

This removes the resources inside that Resource Group. Check that it contains only lab resources before deleting.

---

## What I Learned Today

- Deploying VMs using Portal, PowerShell and Azure CLI.
- Understanding Availability Sets and VM Scale Sets.
- Installing Nginx using VM Extensions.
- Managing VM start, stop, deallocate, restart and delete operations.
- Using Azure Bastion for secure VM connectivity.
- Understanding Azure Firewall and traffic filtering.
