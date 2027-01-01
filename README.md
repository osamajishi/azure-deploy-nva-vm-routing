# Deploying a Network Virtual Appliance with IP Forwarding

## Objective

Deploy an Ubuntu virtual machine as a Network Virtual Appliance (NVA) in a DMZ subnet using Azure CLI and enable IP forwarding so it can route traffic between virtual network subnets.

## Resources Created

- Virtual machine `nva`, Ubuntu Server 22.04 LTS Gen 2, Standard B2s, East US
- Virtual network `vnet` (`10.0.0.0/16`) with subnet `dmzsubnet` (`10.0.0.0/24`)
- Private IP address `10.0.0.4` and public IP address `172.191.145.62`
- Network interface `nvaVMNic` with IP forwarding enabled
- Network security group `nvaNSG` allowing inbound SSH on TCP 22
- Public IP resource `nvaPublicIP` and OS disk `nva_disk1`

## Implementation

### 1. Deploy the NVA virtual machine

Created `nva` with `az vm create` in the `dmzsubnet` subnet of `vnet`, using the Ubuntu2204 image and Standard B2s size.

![Deploy NVA virtual machine](images/01-deploy-nva-virtual-machine.png)

### 2. Query the network interface

Retrieved the network interface ID of `nva` with `az vm nic list` to configure IP forwarding on the Azure network interface.

![Query network interface ID](images/02-query-network-interface-id.png)

### 3. Query the public IP address

Retrieved the public IP address assigned to `nva` with `az vm list-ip-addresses`.

![Query NVA public IP](images/03-query-nva-public-ip.png)

### 4. Enable IP forwarding in the appliance

Connected to the NVA over SSH from Azure Cloud Shell and enabled kernel packet forwarding with `sudo sysctl -w net.ipv4.ip_forward=1`.

![Enable IP forwarding over SSH](images/04-enable-ip-forwarding-ssh.png)

### 5. Review the deployed resources

Reviewed the resource group to confirm the virtual machine, disk, network security group, public IP address, network interface, and virtual network were created in East US.

![Resource group resources](images/05-resource-group-resources.png)

## Validation

The SSH session returned `net.ipv4.ip_forward = 1` and the connection to `172.191.145.62` closed cleanly, confirming IP forwarding was enabled inside the appliance.

![Validate IP forwarding](images/06-validate-ip-forwarding.png)

## Key Learnings

- Deploying a Linux virtual machine with Azure CLI
- Placing a Network Virtual Appliance in a DMZ subnet
- Querying network interface and public IP details with Azure CLI
- Enabling IP forwarding on an Azure network interface
- Enabling kernel IP forwarding with `sysctl`
