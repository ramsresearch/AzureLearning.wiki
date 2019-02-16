### Create a Windows VM
- Create Resource Group

```
New-AzResourceGroup -ResourceGroupName "" -Location ""
```

- Create a VM

```
// this will prompt you to enter credentials
$cred = Get-Credential

New-AzVm` 
-ResourceGroupName ""`
-Name ""`
-Location ""`
-VirtualNetworkName ""`
-SubnetName ""`
-SecurityGroupName ""`
-PublicIpAddressName ""`
-Credential $cred

additional parameter(this creates the VM as background task so the powershel prompt returns to you)
-AsJob 
```

### Get Public IP of a VM

```
Get-AzPublicIpAddress `
-ResourceGroupName "" | Select IpAddress
```

### Market Images

- Get Publishiers in a Location

```
Get-AzImagePublisher -Location ""
```

### List offers from a publisher

```
Get-AzVMImageOffer -Location "" -Publisher ""
```

### List offer by name/Skus

```
Get-AzVMImagSku -Location "" -PublisherName "" -Offer "WindowsServer"
// -Offer can have any image name
```

### Find available VM Sizes

```
Get-AzVmSize -Location ""
```

### Resize a VM

- **before a vm can be resized, make sure the new size is available on the current VM cluster.

```
Get-AzVmSize -ResourceGroupName "" -VMName ""
```

- if the size is available, VM can be resized from **powered-on-state but it will be restarted**

```
$vm = Get-AzVm -ResourceGroupName "" -VMName ""
$vm.HardwareProfile.VmSize = "" // "Standard_DS3_v2"
Update-AzVm -ResourceGroupName "" -VM $vm
```

- if the new size is **NOT** available, then the VM needs to be deallocated before the resize happens.

```
Stop-AzVm -ResourceGroupName -Name "" -Force
$vm = Get-AzVM -ResourceGroupName "" -VMName ""
$vm.HardwareProfile.VmSize = ""
Update-AzVm -ResourceGroupName "" -VM $vm
Start-AzVm -ResoureceGroupName "" -VM $vm.Name
```

- Be careful **if you are deallocating** the VM as you will loose the Temp Data and your public ip will change if it is NOT static IP

### VM Power States
- Starting, Running, Stopping, Stopped, Deallocating and Deallocated

### Get VM Status

```
Get-AzVM -ResourceGroup "" -Name "" -Status 
```


### Stop a VM

```
Stop-AzVM -ResourceGroupName "" -Name "" -Force
```

### Start a VM

```
Start-AzVM -ResourceGroupName "" -Name ""
```

### Delette a Resource Group

```
Remove-AzResourceGroup -Name "" -Force
```





