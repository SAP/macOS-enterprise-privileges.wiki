![PrivilegesBanner](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_banner.gif)

# Frequently Asked Questions
### Why does the icon for Privileges.app change colors in the Dock?

This is by design. **The icon is green and displays a locked padlock icon when you are a standard user.**

The first Dock icon is for macOS Big Sur and the second Dock icon for macOS Catalina and earlier:

![Privileges_icon_locked](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/Privileges_icon_locked.png)
![Privileges_icon_locked_catalina](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/Privileges_icon_locked_catalina.png) 


**The icon is yellow and displays an unlocked padlock icon when you are an administrator.**

The first Dock icon is for macOS Big Sur and the second Dock icon for macOS Catalina and earlier:

![Privileges_icon_unlocked](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/Privileges_icon_unlocked.png)
![Privileges_icon_unlocked_catalina](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/Privileges_icon_unlocked_catalina.png) 


### By default, is there a time limit on the admin rights granted by Privileges?
No. Admin rights are granted until some process (like running **Privileges** again) takes them away.

### Can I set Privileges to give me administrator rights for a defined amount of time?
Yes. You can use the **Toggle Privileges** option on the dock icon to get admin rights for a set amount of time (the default amount is 20 minutes.)

![Privileges_icon_unlocked_catalina](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_dock_toggleon.jpg) 

![Privileges_icon_unlocked_catalina](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_dock_toggleon20.jpg) 

To set the amount of time used by the **Toggle Privileges** option, use the following procedure:

1. Launch **Privileges**.
2. Click on the **Privileges** menu and select **Preferences**.
3. Select the desired amount of time from the available options.

![Privileges_icon_unlocked_catalina](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_time_toggle.gif) 

### What actions do the Lock Screen and Login Window toggle options perform?
The **Lock Screen** toggle option locks your screen.
![Privileges_icon_unlocked_catalina](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_lock_window.gif) 

The **Login Window** toggle option returns you to the Login Window without logging you out.

![Privileges_icon_unlocked_catalina](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_lock_screen.gif) 

### How do I use Privileges.app in a script or from the command line?
**Privileges** supports command line use. To use the **PrivilegesCLI** command line tool, run 
`/Applications-
/Privileges.app/Contents/Resources/PrivilegesCLI` 
followed by the option you want to use.

The **PrivilegesCLI** command line tool currently supports the following options:

• `/Applications/Privileges.app/Contents/Resources/PrivilegesCLI --add` : Adds the logged-in user to the admin group.

![PrivilegesCLI_add](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/PrivilegesCLI_add.png)

• `/Applications/Privileges.app/Contents/Resources/PrivilegesCLI --remove` : Removes the logged-in user from the admin group.

![PrivilegesCLI_remove](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/PrivilegesCLI_remove.png)

• `/Applications/Privileges.app/Contents/Resources/PrivilegesCLI --status` : Displays the current user's privileges.

![PrivilegesCLI_status1](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/PrivilegesCLI_status1.png)

![PrivilegesCLI_status2](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/PrivilegesCLI_status2.png)

For assistance, please run the following command to display all available options:

• `/Applications/Privileges.app/Contents/Resources/PrivilegesCLI`

![PrivilegesCLI_help](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/PrivilegesCLI_help.png)

### How do I access logs for Privileges?

**Privileges** uses the system log for logging. To see all logs for **Privileges** in the **Console** app, you can filter
for the `corp.sap.privileges.helper`process.

![console_show_privileges_process](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/console_show_privileges_process.png)

To see only the logging associated with changing admin rights in the **Console** app, you can filter for log messages
containing `SAPCorp`.

![console_show_privileges_process_filtered_for_admin](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/console_show_privileges_process_filtered_for_admin.png)

To access the same logs from the command line, the `log` command can be used. To see all logs for **Privileges** using the `log` command, the following command can be used:
 
```
log show --style syslog --predicate 'process == "corp.sap.privileges.helper"'
```

![log_show_privileges_process](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/log_show_privileges_process.png)



To see only the logging associated with changing admin rights, the following command can be used:

```
log show --style syslog --predicate 'process == "corp.sap.privileges.helper" && eventMessage CONTAINS
"SAPCorp"'
```
![log_show_privileges_process_filtered_for_admin](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/log_show_privileges_process_filtered_for_admin.png)