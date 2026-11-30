---
title: Add External Library 
page_title: Add an Assembly Reference
description: "Add an external Assembly Reference in Test Studio project. How to use an external dll in Test Studio project"
position: 1
---
# Reference External Code Library File

Extending your test project with any custom code may require the usage of external libraries like various .NET assemblies, or your own specific assembly file. External assemblies are added as reference on project level in Test Studio and can be used from all tests in this project.

To add an external assembly in the project open the <a href="/features/project-settings/script-options" target="_blank">Project Settings -> Script tab</a>. The Test Studio related dlls are referenced by default and you can see these listed in this window. Click the __Add Reference__ button to browse for the external dll file.

![Add Reference](/img/advanced-topics/coded-steps/add-assembly-reference/fig2.png)

Locate the assembly on your computer and click **Open**. For this example I added the _System.Windows.Forms.dll_, which can be found in the <a href="https://docs.microsoft.com/en-us/dotnet/framework/app-domains/gac" target="_blank">Windows GAC folder</a>. The new dll will appear in the **Project References** list.

![Added assembly](/img/advanced-topics/coded-steps/add-assembly-reference/fig3.png)

> __Tip__
><br>
><br>
> We recommend to add reference to .NET assemblies from the Global Assembly Cache. This way the references should be matched out-of-the-box, if you move the project on another machine.
><br>
><br>
> If you need to add reference to a custom dll file, which is not installed in the GAC, we recommend to keep the library class file in a dedicated folder within the project root folder. That way the dll will be always deployed with the project and referenced from that location.

Once the external class library is referenced in the project you need to add `using` (or `Import`) statement in the coded file, where it will be used.

![List the dll in Code behind](/img/advanced-topics/coded-steps/add-assembly-reference/fig5.png)

## Add Assembly References from Network Locations

Test Studio blocks assembly references from untrusted network locations by default. Loading an assembly from an untrusted source could expose your Windows credentials to a remote server. Blocked references are not loaded, compiled, or available for IntelliSense, and Test Studio displays a warning when the project opens.

![Warning for an untrusted network reference](/img/advanced-topics/coded-steps/add-assembly-reference/network-reference-warning.png)

To trust an assembly on a network location, open **Project Settings > Script**, click **Add Reference**, and browse to the assembly. Test Studio automatically adds its folder to the trusted locations list. To allow a reference that is already listed but blocked, add the same reference again. Test Studio must be able to write to the configuration file for this change to take effect.

> **Important:** Adding a network reference also trusts its folder on this computer. Removing the reference from the project does **not** remove the folder from the trusted locations list. To stop trusting it, remove the folder manually from the configuration file.

The trusted locations are stored in this machine-wide file:

```
%ProgramData%\Telerik\Test Studio\Configs\Telerik.TestStudio.NetworkReferencesList.config
```

Add or remove folders in the `TrustedLocations` list. For example:

```json
{
  "TrustedLocations": [
    "\\\\server\\share\\libs"
  ]
}
```

A trusted folder also allows references in its subfolders, so add only the folders you need. References on local drives (including mapped network drives) and on the same network share as the project do not need to be added. The list applies to all users on the computer. After editing it, reopen the project or restart Test Studio. Editing the file may require administrator permissions.

