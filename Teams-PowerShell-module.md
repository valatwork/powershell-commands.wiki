Source: [Understand Teams management tools (MS Learn)](https://learn.microsoft.com/en-us/training/modules/plan-deploy-microsoft-teams/3-understand-teams-management-tools)

To use Windows PowerShell to run Teams-related commands, you must first install the Teams PowerShell module by running the following command in an elevated PowerShell session:

```powershell
Install-Module -Name MicrosoftTeams
```

After installing the module, it is loaded into all new PowerShell sessions and the cmdlets are available for configuring policies and settings, such as creating and managing teams.

Before you can work with the Teams PowerShell module, you must establish a connection to a tenant by running the following cmdlet:

```powershell
Connect-MicrosoftTeams
````

If you want to see a list of all the cmdlets that are included in the Microsoft Teams PowerShell module, you should run the following command:

```powershell
Get-Command -Module MicrosoftTeams
```

To update any PowerShell module, you should use the same method used to install the module. For example, if you originally used Install-Module, then you should use [Update-Module](https://learn.microsoft.com/en-us/powershell/module/powershellget/update-module) to get the latest version.

```powershell
Update-Module MicrosoftTeams
```

To uninstall Microsoft Teams PowerShell, open a new PowerShell command prompt and run the following:

```powershell
Uninstall-Module MicrosoftTeams

# Uninstall all versions of the module
Uninstall-Module MicrosoftTeams -Allversions
```