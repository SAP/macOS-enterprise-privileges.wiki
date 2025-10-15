![PrivilegesBanner](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/github%20banner%20new.png)

<br/>

You can uninstall _Privileges_ either by using our [uninstall script for _Privileges 2_](https://github.com/SAP/macOS-enterprise-privileges/blob/main/application_management/Privileges2_Uninstall.sh) or by following these steps:

1. Go to **Finder**.
2. Open the **Applications** folder.
3. Right-click _Privileges_ and select **Move to Trash**.


<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/UninstallationWindow.png" width="1032">



**The following files and folders must be deleted to completely uninstall _Privileges_**:

```
/Applications/Privileges.app
/Library/LaunchAgents/corp.sap.privileges.*
/Library/LaunchDaemons/corp.sap.privileges.*
/Library/Scripts/VoiceOver/Privileges\ Time\ Left.scpt
/Library/Application\ Support/Privileges
/private/etc/paths.d/PrivilegesCLI
~/Library/Containers/corp.sap.privileges.*
~/Library/Application\ Scripts/corp.sap.privileges*
~/Library/Group\ Containers/7R5ZEU67FQ.corp.sap.privileges
~/Library/Preferences/corp.sap.privileges*
```