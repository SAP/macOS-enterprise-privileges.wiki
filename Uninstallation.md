![PrivilegesBanner](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/github%20banner%20new.png)


# Uninstallation

1. To uninstall _Privileges_, open **Finder**.
2. Go to **Applications** > **Privileges.app**.
3. Right-click _Privileges_ and select **Move to Trash**.


<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/UninstallationWindow.png" width="750">



**The following files must be deleted to completely uninstall _Privileges_**:

* /Applications/Privileges.app
* /Library/LaunchAgents/corp.sap.privileges.agent.plist
* /Library/LaunchDaemons/corp.sap.privileges.daemon.plist
* /Library/Preferences/corp.sap.PrivilegesDaemon.plist
* /Library/Scripts/VoiceOver/Privileges\ Time\ Left.scpt
* /private/etc/paths.d/PrivilegesCLI
* ~/Library/Containers/corp.sap.privileges.*
* ~/Library/Application\ Scripts/corp.sap.privileges*
* ~/Library/Group\ Containers/7R5ZEU67FQ.corp.sap.privileges
* ~/Library/Preferences/corp.sap.privileges*
