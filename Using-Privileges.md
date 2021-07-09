![PrivilegesBanner](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_banner.gif)

# Using Privileges

If you are a standard user and want admin rights, verify that **Privileges** is installed then use the following
procedure:

1. Launch **Privileges**.
2. Click the `Request Privileges` button.
3. The **Privileges** dock icon should change to look like a yellow unlocked padlock.
4. A **Privileges have been changed successfully** message should appear.![privileges_dock](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_admin_rights.gif)

5. The logged-in account should now have admin rights. ![privileges_dock](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_admin_user.jpg)

If you are a admin user and want to remove admin rights, verify that **Privileges** is installed then use the following procedure:

1. Launch Privileges.
2. Click the `Remove Privileges` button.
3. The **Privileges** dock icon should change to look like a green locked padlock.
4. A **Privileges have been changed successfully** message should appear.  
	![privileges_dock](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_remove_admin_rights.gif)
5. The logged-in account should now be a standard user account. 	
![privileges_dock](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_standard_user.jpg)

# Helper Tools

The following helper tools are installed to allow **Privileges** the necessary access rights to grant or
remove admin rights:

`*/Library/PrivilegedHelperTools/corp.sap.privileges.helper*`

![privileges_dock](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privilegeshelpertools.jpg)

`*/Library/LaunchDaemons/corp.sap.privileges.helper.plist*`

![privileges_dock](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/privileges_launch_daemons_helper_plist.jpg)

For more information on privilege elevation using a privileged helper app and LaunchDaemon, please see
the link below: 

[https://developer.apple.com/library/archive/documentation/Security/Conceptual/SecureCodingGuide/Articles/AccessControl.html](https://developer.apple.com/library/archive/documentation/Security/Conceptual/SecureCodingGuide/Articles/AccessControl.html/)