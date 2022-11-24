## Purpose

This script allows to add a device to an AAD group via PowerShell


### Script breakdown

```powershell
if($AADConnection.Account -eq $null){
    $AADConnection = Connect-AzureAD
}
```

It checks if you already have an active session with Azure, if not it will prompt to authenticate

```powershell
$hostname = Read-Host "Please enter the hostname:"
$device_id = Get-AzureADDevice -SearchString "$hostname" | Select-Object -Property DeviceId
$group_name =  Read-Host "Please enter the group name:"
$group_id = Get-AzureADGroup -SearchString $group_name | Select-Object -Property RefObjectId
```

As we need the GUID for both objects, this part finds that information for us.

```powershell
Write-Host "$hostname will be added to $group_name"
```

This confirms which device will be added to which group


```powershell
$choice = Read-Host -Prompt "[y/n]"
```

This prompts to confirm if we want to proceed

```powershell
$nopenopenope = Write-Host "Operation canceled"
$done = Write-Host "Done!"
$ohnoes = Write-Host "something went wrong"   
```

These variable simply the display of information messages and are used in the script block below

```powershell
if ($choice -match "[yY]"){
Add-AzureADGroupMember -ObjectId $device_id -RefObjectId $group_id
    if(Get-AzureADGroupMember -ObjectId $group_id | Where-Object {$_.DisplayName -eq $hostname}){
                      $done
                   }else 
                        { $ohnoes          
    }else { $nopenopenope
              }
} 
```

This part works as follows: 
- if we typed anything other than y or Y at the prompt, it will just skip to display "Operation canceled"

- otherwise, it will 

  - add the hostname to the group
  - check if the hostname is actually now part of that group and display "Done!" if it was successful or "Something went wrong" if it cannot find it