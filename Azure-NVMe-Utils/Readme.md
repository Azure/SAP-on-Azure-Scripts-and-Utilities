# Azure NVMe Utilities

## Overview

This repository contains a PowerShell scripts (`.ps1`) designed to simplify the conversion of Azure Virtual Machines from SCSI to NVMe and back..

## Prerequisites

- Azure Subscription and a Virtual Machine that you need to convert from SCSI to NVMe or from NVMe to SCSI
- PowerShell and Az Module installed and configured
- Appropriate permissions to execute scripts on Azure resources

## Usage

To execute the script, open PowerShell as an administrator and follow the steps:

1. Install PowerShell or run the script on Azure Cloud Shell

You can download and learn more about PowerShell on [https://aka.ms/powershell](https://aka.ms/powershell])

2. allow unsigned powershell script files

```powershell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted
```

3. Connect to your Azure Account using

```powershell
Connect-AzAccount
```

4. Make sure that you are connected to your subscription, you can change the subscription using Select 

```powershell
Select-AzSubscription -Subscription xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

5. Download the script

You can use this PowerShell Command to download the script.

```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/Azure/SAP-on-Azure-Scripts-and-Utilities/refs/heads/main/Azure-NVMe-Utils/Azure-NVMe-Conversion.ps1" -OutFile ".\Azure-NVMe-Conversion.ps1"
```

6. Run the conversion script

```powershell
.\Azure-NVMe-Conversion.ps1
```

## Example

```powershell
# Example usage
.\Azure-NVMe-Conversion.ps1 -ResourceGroupName <your-RG> -VMName <your-VMname> -NewControllerType <NVMe/SCSI> -VMSize <new-VM-SKU> -StartVM
```

## Parameters

| Parameter                      | Description                                                                  | Required |
|--------------------------------|------------------------------------------------------------------------------|----------|
| `-ResourceGroupName`           | The Resource Group Name of your VM                                           | Yes      |
| `-VMName`                      | The name of your Virtual Machine on Azure                                    | Yes      |
| `-NewControllerType`           | The storage controller type the VM should get converted to (NVMe or SCSI)    | Yes      |
| `-VMSize`                      | Azure VM SKU you want to convert the VM to                                   | Yes      |
| `-StartVM`                     | Start the VM after conversion                                                | No       |
| `-IgnoreSKUCheck`              | Ignore the check of the VM SKU                                               | No       |
| `-IgnoreWindowsVersionCheck`   | Ignore the Windows Version check                                             | No       |
| `-FixOperatingSystemSettings`  | Automatically fix the OS settings using Azure RunCommands                    | No       |
| `-WriteLogfile`                | Create a Log File                                                            | No       |
| `-IgnoreAzureModuleCheck`      | Do not run the check for installed Azure modules                             | No       |
| `-IgnoreOSCheck`               | Do not check for OS readiness, expectation is that the OS is ready           | No       |
| `-SleepSeconds`                | Time for Azure to settle changes before starting the VM                      | No       |

## Encryption compatibility and rejected updates

### Standard_D2as_v7 and Azure Disk Encryption

[Azure Disk Encryption (ADE) for Windows](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/disk-encryption-overview) and [Linux](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/disk-encryption-overview) is **not supported on v6, v7, or newer VM series**. This includes `Standard_D2as_v7` and `Standard_D2as_v6`. A successful v6 resize does not establish ADE support or confirm guest boot/application health.

ADE (guest BitLocker/dm-crypt managed by the ADE extension), managed-disk server-side encryption (SSE), and encryption at host are different features. `EncryptionAtRestWithPlatformKey` / portal **SSE with PMK** is normal managed-disk encryption, not evidence of ADE. Trusted Launch is a separate security feature; do not disable it to work around an encryption rejection.

The [Dasv7 series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dasv7-series) includes `Standard_D2as_v7` and supports Premium SSD v2 data disks. Check [Premium SSD v2 limitations and regional/zone availability](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-deploy-premium-v2) for the actual deployment. ADE is also unsupported with Premium SSD v2; SSE with PMK is not that restriction. The reported `NotSupported` encryption error alone does not establish a Premium SSD v2 placement problem.

### Read-only checks before conversion

Run these in the correct subscription. They do not resize the VM or change encryption/security settings. Check the OS disk **and every data disk**, which can belong to different resource groups.

```powershell
$rg = "example-resource-group"
$name = "example-vm"
$targetSize = "Standard_D2as_v7"
$vm = Get-AzVM -ResourceGroupName $rg -Name $name -ErrorAction Stop
$vm | Select-Object HardwareProfile, ProvisioningState
$vm.SecurityProfile | ConvertTo-Json -Depth 5
Get-AzVM -ResourceGroupName $rg -Name $name -Status

Get-AzVMDiskEncryptionStatus -ResourceGroupName $rg -VMName $name |
    Select-Object OsVolumeEncrypted, DataVolumesEncrypted
Get-AzVMExtension -ResourceGroupName $rg -VMName $name |
    Where-Object { $_.ExtensionType -in @("AzureDiskEncryption", "AzureDiskEncryptionForLinux") } |
    Select-Object Name, Publisher, ExtensionType, ProvisioningState

$diskIds = @($vm.StorageProfile.OsDisk.ManagedDisk.Id) +
    @($vm.StorageProfile.DataDisks | ForEach-Object { $_.ManagedDisk.Id })
foreach ($id in $diskIds) {
    if ([string]::IsNullOrWhiteSpace($id)) { continue }
    $parts = $id.Split("/")
    Get-AzDisk -ResourceGroupName $parts[4] -DiskName $parts[8] -ErrorAction Stop |
        Select-Object Name, Location, Zones, Sku,
            @{n="SSEType";e={$_.Encryption.Type}},
            @{n="DiskEncryptionSetId";e={$_.Encryption.DiskEncryptionSetId}},
            @{n="ADESettingsPresent";e={$null -ne $_.EncryptionSettingsCollection}},
            @{n="ADEEnabled";e={$_.EncryptionSettingsCollection.Enabled}},
            @{n="ADESettingsCount";e={@($_.EncryptionSettingsCollection.EncryptionSettings | Where-Object { $null -ne $_ }).Count}}
}

$sku = Get-AzComputeResourceSku -Location $vm.Location |
    Where-Object { $_.ResourceType -eq "virtualMachines" -and $_.Name -eq $targetSize }
$sku | Select-Object Name, LocationInfo, Restrictions | ConvertTo-Json -Depth 10
$sku.Capabilities |
    Where-Object { $_.Name -in @("DiskControllerTypes", "AzureDiskEncryptionEnabled",
        "EncryptionAtHostSupported", "PremiumIO", "PremiumIOV2", "TrustedLaunchDisabled") } |
    Format-Table Name, Value
```

Interpretation:

- `EncryptionSettingsCollection.Enabled = true` on any attached disk indicates enabled ADE metadata and needs investigation before conversion. `Enabled = false` with an empty settings array does **not** prove active ADE. An absent extension alone does not prove that the guest is decrypted or that ADE was never used.
- Corroborate control-plane results with guest checks. On a running Windows VM, use `manage-bde -status` or `Get-BitLockerVolume` inside the guest; BitLocker may also be enabled independently of ADE. For Linux, check the guest's encrypted mappings (`lsblk -f`, `cryptsetup status <mapping>`). If queries fail or status is unknown, do not treat that as "not encrypted."
- `EncryptionAtHost` unset in the model does not indicate ADE. `EncryptionAtHostSupported` describes a different feature from `AzureDiskEncryptionEnabled`. Missing SKU capabilities are unknown, not confirmation of support. Check the series documentation as well as SKU/zone restrictions; NVMe capability alone is insufficient to approve an ADE conversion.

### Recovery and Azure Support

A `409 NotSupported` response about disk encryption is a service-side compatibility rejection, not automatically a capacity/placement failure. The script sends only the target size and disk controller in its VM PATCH; it does not submit encryption or Trusted Launch settings. Azure still validates the existing VM/disks. After any failed or timed-out update, re-query the VM's size, controller, power state, and provisioning state before starting it or retrying; do not assume the original configuration was retained.

The supplied disabled OS-disk encryption-settings object is a **hypothesis**, not a confirmed reason for the v7 rejection. The public response cannot establish which retained VM/disk property triggered validation, why v6 was accepted, or whether regional placement contributed. Likewise, “Basic Family” in the service error does not mean `Standard_D2as_v7` is a Basic SKU.

- If ADE is active or was previously used, do not assume decrypting, deleting the extension, clearing metadata, or copying/snapshotting the disks makes an in-place conversion supported. Follow the [v6/v7 modernization guidance](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/lifecycle/sizes-v6-v7-modernization-faq): encryption at host cannot be enabled on a VM that has ever had ADE. Plan a supported migration to a new VM with fresh disks, retaining Trusted Launch and using encryption at host where supported/required. Back up and migrate the data at the guest/application level, validate boot and application/data integrity, and retain the source until recovery is verified.
- If ADE is disabled/absent but Azure still rejects the minimal update, keep the existing disks and Trusted Launch settings intact and open an **Azure Support** case. A different compatible SKU is an interim option only after checking its documented support and validating guest/application health; v6 success is not a workaround for unsupported ADE.
- Supply full VM/disk configuration and encryption status privately, the target SKU/region/zone, exact UTC time, Activity Log correlation ID and request IDs, and the original error. Ask Compute support to identify the specific property triggering encryption validation, investigate disabled/retained metadata and the v6/v7 difference, confirm Premium SSD v2 placement compatibility, and route the misleading “Basic Family” wording to the Compute service team. Do not publish identifiers or encryption/key details in a public issue.

## Contributing

Contributions are welcome. Please submit pull requests or open issues for improvements or bug reports.

## License

This project is licensed under the MIT License. See the [LICENSE](../LICENSE) file for details.
