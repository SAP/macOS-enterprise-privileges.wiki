![Privileges Banner](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/github%20banner%20new.png)

<br/>

### Why does the icon for _Privileges_ change colors in the Dock?

This is by design. The icon is green and displays a locked padlock when you are a standard user. It looks like this:

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/locked.png" width="300">
<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/locked_managed.png" width="300">

The icon is orange and displays an unlocked padlock icon when you are an administrator. It looks like this:

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/unlocked.png" width="300">
<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/unlocked_managed.png" width="300">

<br/>

### By default, is there a time limit on the admin rights granted by _Privileges_?
Yes. By default, administrator privileges are granted for 20 minutes (if not configured otherwise). However, if necessary, you can configure _Privileges_ not to remove administrator privileges by setting the expiration interval to `Never` in the app's settings.

<br/>

### Can _Privileges_ guarantee that elevated administrator rights will be removed from a user account? 
No. _Privileges_ cannot guarantee that elevated permissions will be removed from the user account at all or on any specific schedule. 

_Privileges_ is an application for macOS which allows users to work as a standard user for day-to-day tasks, by providing a quick and easy way to request administrator rights. Working as standard user instead of an administrator adds another layer of security to your Mac and is considered a security best practice. We believe all users, including all developers, can benefit from using _Privileges_. 

Local administrators on macOS have extensive capabilities to make changes to a Mac. This can include but is not limited to completely removing the _Privileges_ application and its support files. 

Organizations should consider this when designing their client management, device compliance, security hardening, and auditing policies. 

<br/>

### What can local administrator rights on a Mac enable? 
Local administrators on macOS have extensive capabilities to make changes to a Mac. This can include but is not limited to: 

- completely removing the _Privileges_ application and its support files 
- removing other client management software and configurations 
- creating a new administrator account or modifying existing user accounts 
- making changes, such as resetting date/time on the Mac, to try to trick _Privileges_ 
- making changes when started up in the Recovery environment 
- erasing the Mac, reinstalling macOS, installing or upgrading to a different macOS version, or starting up from a different partition or disk 
- an already-resident malicious process detecting the elevated rights and making its own changes

Organizations should consider this when designing client management, device compliance, security hardening, and auditing policies. Controls, mitigations, defense-in-depth, reporting, and auditing suitable to each organization’s environments and threat models are needed. This is true with or without the use of the _Privileges_ application.  

<br/>

### Can _Privileges_ undo undesirable changes made by a user with elevated administrator rights? 
No. _Privileges_ cannot undo other changes made by a user - or processes acting as the user - when that user has elevated rights. _Privileges_ does not track any action done while the user has elevated permissions. 

Organizations should consider this when designing client management, device compliance, security hardening, and auditing policies. 

<br/>

### Can _Privileges_ be installed and/or be run by users themselves? My organization does not deploy or use _Privileges_. 
Yes, if users have administrator-level elevated rights already, they can install _Privileges_ themselves via the installer package. 

Once _Privileges_ is present on a Mac, a local user can try to run it. If this is a concern, consider this when designing client management, device compliance, security hardening, and auditing policies. 

<br/>

### Can _Privileges_ manage local administrator rights or access specifically by AI agents or bots? 
No. _Privileges_ is an application for macOS which allows users to work as a standard user for day-to-day tasks, by providing a quick and easy way to request administrator rights. It is meant for human users logged in to local macOS user accounts.

<br/>

### How do I access logs for _Privileges_?
_Privileges_ uses the system log for logging. To see all logs for _Privileges_ in the _Console_ app, you can filter
for the `Privileges` process.

![console_show_privileges_process](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/console_show_privileges_process.png)

To see only the logging associated with changing admin rights in the _Console_ app, you can filter for log messages
containing `SAPCorp`.

![console_show_privileges_process_filtered_for_admin](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/console_show_privileges_process_filtered_for_admin.png)

To access the same logs from the command line, the `log` command can be used. To see all logs for _Privileges_ using the `log` command, the following command can be used:

```
log show --style syslog --predicate 'process BEGINSWITH "Privileges"'
```

![log_show_privileges_process](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/log_show_privileges_process.png)



To see only the logging associated with changing admin rights, the following command can be used:

```
log show --style syslog --predicate 'process == "PrivilegesDaemon" && eventMessage BEGINSWITH
"SAPCorp: U"'
```
![log_show_privileges_process_filtered_for_admin](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/log_show_privileges_process_filtered_for_admin.png)

### How do the app components communicate with each other?

In this illustration you can get an overview of how the different app components communicate with each other:

![IllustrationAppComponents](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/IllustrationAppComponents.png)

<br/>
