Azure CLI

Log in to Azure:
Run the command below to authenticate your Azure account:
az login

Create a resource group
az group create --name myResourceGroup --location eastus

Create a Linux VM 
az vm create --resource-group myResourceGroup --name myVM --image LinuxImageName

Create a Windows VM
az vm create --resource-group myResourceGroup --name myVM --image win2016datacenter


Azure powershell

1. Login to Azure
Connect-AzAccount

2. Create a Resource Group
New-AzResourceGroup -Name "MyResourceGroup" -Location "EastUS"

3. Create a Virtual Machine
New-AzVM -ResourceGroupName "MyResourceGroup" -Name "MyVM" -Location "EastUS" -Image "UbuntuLTS" -Size "Standard_DS1_v2"

4. List All Resource Groups
Get-AzResourceGroup

5. Delete a Resource Group
Remove-AzResourceGroup -Name "MyResourceGroup"

6. Start a Virtual Machine
Start-AzVM -ResourceGroupName "MyResourceGroup" -Name "MyVM"

7. Stop a Virtual Machine
Stop-AzVM -ResourceGroupName "MyResourceGroup" -Name "MyVM"

8. Get Information About a Virtual Machine
Get-AzVM -ResourceGroupName "MyResourceGroup" -Name "MyVM"

9. Create a Storage Account
New-AzStorageAccount -ResourceGroupName "MyResourceGroup" -Name "mystorageaccount" -Location "EastUS" -SkuName "Standard_LRS"

10. List All Virtual Machines
Get-AzVM

