# Create a VM using CLI

## Create VM

```
az vm create 
--name <name> 
--resource-group <group name> 
--image <image-name> 
--size <size> 
--location <location> 
--admin-username <username>
--admin-password <password>
```

## Get Instance details

```
az vm get-instance-view
--name <instance-name>
--resource-group <resource-group-name>
```
