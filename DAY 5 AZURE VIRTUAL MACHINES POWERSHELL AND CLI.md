# DAY 5 – AZURE VIRTUAL MACHINES: POWERSHELL AND AZURE CLI

## 1. Create Resource Group – PowerShell

```powershell
New-AzResourceGroup -Name "myrg" -Location "CentralIndia"
```

## 2. Create Credentials – PowerShell

```powershell
$cred = Get-Credential
```

Enter the Linux VM username and password when prompted.

## 3. Create Ubuntu VM with Public IP – PowerShell

```powershell
New-AzVM -ResourceGroupName "myrg" -Name "myvm-public" -Location "CentralIndia" -Image "Ubuntu2204" -Size "Standard_B2ats_v2" -Credential $cred -OpenPorts 22,80,443 -PublicIpAddressName "myvm-public-ip"
```

- Port 22: SSH access
- Port 80: HTTP web traffic
- Port 443: HTTPS web traffic
- Public IP: Allows access to the VM over the internet.

**Note:** Opening port 443 does not automatically configure HTTPS. A TLS certificate and web-server HTTPS configuration are also required.

## 4. Install and Start Nginx Using VM Extension – PowerShell

Create the settings JSON:

```powershell
$settings = '{"commandToExecute":"sudo apt-get update && sudo apt-get install -y nginx && sudo systemctl enable --now nginx"}'
```

Run the Custom Script extension:

```powershell
Set-AzVMExtension -ResourceGroupName "myrg" -VMName "myvm-public" -Name "nginx" -Publisher "Microsoft.Azure.Extensions" -ExtensionType "CustomScript" -TypeHandlerVersion "2.1" -SettingString $settings
```

This runs the Linux commands inside the VM:
1. Updates Ubuntu package information.
2. Installs Nginx.
3. Enables Nginx to start automatically at boot.
4. Starts Nginx immediately.

## 5. Get Public IP – PowerShell

```powershell
Get-AzPublicIpAddress -ResourceGroupName "myrg" | Select-Object Name, IpAddress
```

Open `http://YOUR-PUBLIC-IP` in a browser to view the Nginx welcome page. Make sure the VM is running and port 80 is allowed.

## 6. VM Lifecycle Commands – PowerShell

### Stop VM

```powershell
Stop-AzVM -ResourceGroupName "myrg" -Name "myvm-public" -Force
```

### Restart VM

```powershell
Restart-AzVM -ResourceGroupName "myrg" -Name "myvm-public"
```

### Delete VM

```powershell
Remove-AzVM -ResourceGroupName "myrg" -Name "myvm-public" -Force
```

**Important:** Deleting the VM does not necessarily delete its disks, network interface, or Public IP. Check and remove unused resources separately to avoid charges.

---

# AZURE CLI

Run these commands in the VS Code terminal using PowerShell.

## 1. Login to Azure

```powershell
az login
```

## 2. Create Resource Group

```powershell
az group create --name myrg --location centralindia
```

## 3. Create Ubuntu VM with Public IP

```powershell
az vm create --resource-group myrg --name my-public2 --location centralindia --image Ubuntu2204 --size Standard_B2ats_v2 --admin-username azureuser --generate-ssh-keys --public-ip-address my-public2-ip --public-ip-sku Standard --nsg-rule SSH
```

This creates the VM and allows SSH (port 22).

## 4. Allow HTTP and HTTPS Ports

Allow HTTP:

```powershell
az vm open-port --resource-group myrg --name my-public2 --port 80
```

Allow HTTPS:

```powershell
az vm open-port --resource-group myrg --name my-public2 --port 443
```

**Note:** Opening a port only permits network traffic. It does not configure the application or HTTPS certificate.

## 5. Execute Linux Commands Inside the VM

Update Ubuntu:

```powershell
az vm run-command invoke --resource-group myrg --name my-public2 --command-id RunShellScript --scripts "sudo apt-get update"
```

Install Nginx:

```powershell
az vm run-command invoke --resource-group myrg --name my-public2 --command-id RunShellScript --scripts "sudo apt-get install -y nginx"
```

Enable Nginx at startup:

```powershell
az vm run-command invoke --resource-group myrg --name my-public2 --command-id RunShellScript --scripts "sudo systemctl enable nginx"
```

Check Nginx status:

```powershell
az vm run-command invoke --resource-group myrg --name my-public2 --command-id RunShellScript --scripts "sudo systemctl status nginx"
```

### Run all installation steps in one command

```powershell
az vm run-command invoke --resource-group myrg --name my-public2 --command-id RunShellScript --scripts "sudo apt-get update && sudo apt-get install -y nginx && sudo systemctl enable --now nginx"
```

## 6. Get VM Public IP

```powershell
az vm list-ip-addresses --resource-group myrg --name my-public2 --output table
```

Open `http://YOUR-PUBLIC-IP` in a browser to view the Nginx welcome page.

## 7. VM Lifecycle Commands – Azure CLI

Stop VM:

```powershell
az vm stop --resource-group myrg --name my-public2
```

Deallocate VM (releases compute allocation):

```powershell
az vm deallocate --resource-group myrg --name my-public2
```

Start VM:

```powershell
az vm start --resource-group myrg --name my-public2
```

Restart VM:

```powershell
az vm restart --resource-group myrg --name my-public2
```

Check VM status:

```powershell
az vm get-instance-view --resource-group myrg --name my-public2 --output table
```

Delete VM:

```powershell
az vm delete --resource-group myrg --name my-public2 --yes
```

**Important:** `stop` stops the VM but may leave its compute allocation reserved. `deallocate` releases the compute allocation. Disks and other attached resources can still incur charges after deallocation or VM deletion.

---

# AVAILABILITY SET

## Important Concept

You cannot normally attach an existing VM to an Availability Set afterward. Create the Availability Set first, then create the VM with its Availability Set association.

## 1. Create Availability Set – PowerShell

```powershell
New-AzAvailabilitySet -ResourceGroupName "myrg" -Name "myAvailabilitySet" -Location "CentralIndia" -Sku "Aligned" -PlatformFaultDomainCount 2 -PlatformUpdateDomainCount 5
```

## 2. Create VM Inside Availability Set – PowerShell

Use the same credentials variable created earlier:

```powershell
New-AzVM -ResourceGroupName "myrg" -Name "myvm" -Location "CentralIndia" -Image "Ubuntu2204" -Size "Standard_B2ats_v2" -AvailabilitySetName "myAvailabilitySet" -Credential $cred -OpenPorts 22,80,443
```

**Remember:** Create the Availability Set first, then attach VMs while creating them.

## Key Terms

- **Fault Domain:** Helps protect VMs from hardware or power failures by placing them across separate fault domains.
- **Update Domain:** Controls how Azure groups VMs during planned maintenance.
- **Aligned:** Availability Set configuration that supports managed disks.

**Lab note:** VM sizes and capacity depend on the subscription and region. If a size is unavailable, choose a size supported by your subscription and available in the selected region. Check pricing before deploying resources; VM disks, Public IPs and networking resources may incur charges.

---

# QUICK REVISION

| Task | PowerShell | Azure CLI |
|---|---|---|
| Create resource group | `New-AzResourceGroup` | `az group create` |
| Create VM | `New-AzVM` | `az vm create` |
| Run script in VM | `Set-AzVMExtension` | `az vm run-command invoke` |
| Get Public IP | `Get-AzPublicIpAddress` | `az vm list-ip-addresses` |
| Start | `Start-AzVM` | `az vm start` |
| Stop | `Stop-AzVM` | `az vm stop` |
| Deallocate | `Stop-AzVM -Force` | `az vm deallocate` |
| Restart | `Restart-AzVM` | `az vm restart` |
| Delete VM | `Remove-AzVM` | `az vm delete` |

**PowerShell** uses Azure PowerShell cmdlets such as `New-AzVM`.

**Azure CLI** uses commands beginning with `az`.

Both can manage Azure resources. The Linux commands passed to the VM run inside Ubuntu, not in your local Windows terminal.
