
![Privileges Banner](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/github%20banner%20new.png)

<br/>

# Using Privileges

### How to request admin rights

If you are a standard user and want admin rights, verify that _Privileges_ is installed. Then follow the steps below:

1. Launch _Privileges_.
2. You should see the following window:

![RequestPrivilegesWindow](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/RequestPrivilegesWindow.png)

3. Click on **Request Privileges**.
4. The _Privileges_ Dock icon should change to look like an orange padlock. A notification should appear, saying that "Administrator privileges were successfully granted". The looged-in user should now have admin rights.

>[!NOTE]
>You can also request privileges via the app icon in the Dock. Simply right-click the icon and select **Request Privileges**.


![](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/DemoGIFviaDock.gif)


### How to revert admin rights

1. Launch _Privileges_.
2. You should see the following window:


![Revert Privileges](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/RevertPrivilegesWindow.png)


3. Click on **Revert Privileges**.
4. The _Privileges_ Dock icon should change to look like a green locked padlock. A notification should appear, saying that "administrator privileges were successfully revoked". The logged-in account should have standard rights.

>[!NOTE]
>You can revert privileges via the app icon in the Dock. Simply right-click the icon and select **Revert Privileges**.

<br/>

## Privileges settings

### General settings

![RequestPrivilegesWindow](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/settings_general.png)
### Choose time after which privileges expire

Administrator rights can expire after a certain time. You can choose between the following times after which the rights should expire:

* 5 minutes
* 10 minutes
* 20 minutes
* 30 minutes
* 1 hour
* Never

If you have selected a time, a countdown will start once administrator rights have been granted. The countdown is displayed on the icon in the dock. It should look like this:


![](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/DockIconCountDown%201.png)


### Revoke administrator rights at login

To ensure that you are always a standard user after a restart, _Privileges_ can automatically revoke administrator rights privileges after a restart.

### Hide windows of other applications

By default, _Privileges_ hides the windows of other applications to display the desktop and ensure that only the _Privileges_ window is visible on the screen. You can disable this option in the settings.

### Run an action after privilege change

You can select an application or script that runs after privileges have changed. Alternatively, you can specify that the application or script should only run after privileges have been granted. See a quick demo below:


![](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/RunAppWhenPrivilegeChange.gif)

<br/>

## Command line

_Privileges_ supports command line use. To use the _PrivilegesCLI_ command line tool, run **PrivilegesCLI**. The following window should appear:


![](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/CommandLine.png)







