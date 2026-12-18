<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/banner.png" width="879"><br/>

<br/>

## How to request admin rights

If you are a standard user and want admin rights, verify that _Privileges_ is installed. Then follow the steps below:

1. Launch _Privileges_.
2. You should see the following window:

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/RequestPrivilegesWindow.png" width="372">

3. Click on **Request Privileges**.
4. The _Privileges_ Dock icon should change to look like an orange padlock. A notification should appear, saying that "Administrator privileges were successfully granted". The looged-in user should now have admin rights.

>[!NOTE]
>You can also request privileges via the app icon in the Dock. Simply right-click the icon and select **Request Privileges**.

https://github.com/user-attachments/assets/56bbdd71-6e83-4aed-ac04-45816578f5d7


<br/>

## How to revert admin rights

1. Launch _Privileges_.
2. You should see the following window:

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/RevertPrivilegesWindow.png" width="372">

3. Click on **Revert Privileges**.
4. The _Privileges_ Dock icon should change to look like a green locked padlock. A notification should appear, saying that "administrator privileges were successfully revoked". The logged-in account should have standard rights.

>[!NOTE]
>You can revert privileges via the app icon in the Dock. Simply right-click the icon and select **Revert Privileges**.

<br/>

## Privileges settings

### General tab

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/settings_general.png" width="612">

**Hide windows of other applications**

By default, _Privileges_ hides the windows of other applications to display the desktop and ensure that only the _Privileges_ window is visible on the screen. You can disable this option in the settings.

<br/>

**Show in menu bar**

If enabled, a _Privileges_ status item is displayed in the Menu Bar.

<br/>

### Privileges tab

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/settings_privileges.png" width="612">

**Choose a time after which privileges expire**

Administrator rights can expire after a certain time. You can choose between the following times after which the rights should expire:

* 5 minutes
* 10 minutes
* 20 minutes
* 30 minutes
* 1 hour
* Never

If you have selected a time, a countdown will start once administrator rights have been granted. The countdown is displayed on the icon in the dock. It should look like this:<br/>
<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/DockIconCountDown.png" width="311">

<br/>

**Allow expiring administrator privileges to be renewed**

Enabling this option allows you to renew administrator privileges before they expire. You can either wait for the notification that appears one minute before administrator privileges expire, or you can renew administrator privileges at any time using the Privileges app, the Dock tile, the status item, or PrivilegesCLI as follows:

_Privileges_ app: Run the app while you have administrator privileges. If the Revoke Privileges dialog appears, simply hold down the Option key and the Revoke Privileges button will change to Renew Privileges. Press the button while still holding the Option key to renew privileges.

_Dock Tile_ and _Status Item_: Right-click the Dock tile while you have administrator privileges. When the menu appears, hold down the Option key and the menu item Revoke Privileges will change to Renew Privileges. To renew privileges, click the menu item while still holding the Option key.

_PrivilegesCLI_: As long as you have administrator privileges, run PrivilegesCLI with the `-a` or `--add` argument, and your privileges will be renewed.

<br/>

**Revoke administrator rights at login**

To ensure that you are always a standard user after a restart, _Privileges_ can automatically revoke administrator rights privileges after a restart.

<br/>

**Run an action after privilege change**

You can select an application or script that runs after privileges have changed. Alternatively, you can specify that the application or script should only run after privileges have been granted.

<br/>

## Command line

_Privileges_ supports command line use. To use the _PrivilegesCLI_ command line tool, run `PrivilegesCLI` from Terminal. The following window appears, explaining the available arguments and their functions:

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/CommandLine.png" width="797">

**Structure of the `--history` argument's JSON output**

The JSON output consists of two sections, `privileges` and `esf`. The `privileges` section contains basic event information such as the event type and subject:
```
"privileges": {
  "subject": "user",
  "event_type": "ADMIN_ADD",
  "event_time": "2026-12-18T10:01:21Z",
  "id": "testuser"
}
```
or
```
"privileges": {
  "subject": "/Applications/Privileges.app",
  "event_type": "DELETE",
  "event_time": "2026-12-18T10:01:21Z"
}
```

<br/>

Possible event types are:

| Event  | Description |
| :--- | :--- |
| ADMIN_ADD | A user or group has been added to the admin group. |
| ADMIN_ADD_REASON | The reason the user entered when requesting admin rights. |
| ADMIN_REMOVE | A user or group has been removed from the admin group. |
| CLONE | The cloning of a protected file or folder has been intercepted. |
| CREATE | The creation of a file or folder in a protected location has been intercepted. |
| DELETE | The deletion of a protected file or folder has been intercepted. |
| EXEC | The unloading of a protected launchd plist has been intercepted. |
| LINK | The creation of a hard link to a protected file or folder has been intercepted. |
| RENAME | The renaming of a protected file or folder has been intercepted. |
| TRUNCATE | The truncation a protected file has been intercepted. |
| WRITE | The modification of a protected file has been intercepted. |

<br/>

The `esf` section contains data from Apple's Endpoint Security Framework. It typically looks like this:

```
"esf": {
  "process": {
    "cdhash": "330081dcbf4f3086cb71af1e1b0152be78fff23a",
    "tty": "",
    "ppid": 1,
    "start_time": "2026-08-03T16:58:17Z",
    "executable": "/Applications/Privileges.app/Contents/MacOS/PrivilegesDaemon",
    "is_platform_binary": false,
    "parent_audit_token": [
      4294967295,
      0,
      0,
      0,
      0,
      1,
      100020,
      615
    ],
    "audit_token": [
      4294967295,
      0,
      0,
      0,
      0,
      30704,
      100020,
      66002
    ],
    "responsible_audit_token": [
      4294967295,
      0,
      0,
      0,
      0,
      30704,
      100020,
      66002
    ],
    "team_id": "7R5ZEU67FQ",
    "is_es_client": false,
    "signing_id": "corp.sap.privileges.daemon",
    "pid": 30704
  }
}
```

<br/>

This is the complete JSON output for an event where a user tried to unload `/Library/LaunchDaemons/corp.sap.privileges.daemon.plist` using `launchctl`:

```
{
  "esf": {
    "process": {
      "cdhash": "b2bd46c8568cd9f41b9b98a058bb38a9528ebd55",
      "tty": "/dev/ttys002",
      "ppid": 54107,
      "start_time": "2026-08-11T10:26:29Z",
      "executable": "/bin/launchctl",
      "is_platform_binary": true,
      "parent_audit_token": [
        501,
        0,
        0,
        501,
        0,
        54107,
        100023,
        119733
      ],
      "audit_token": [
        501,
        0,
        0,
        0,
        0,
        54108,
        100023,
        119735
      ],
      "responsible_audit_token": [
        501,
        501,
        20,
        501,
        20,
        42869,
        100023,
        94067
      ],
      "team_id": "",
      "is_es_client": false,
      "signing_id": "com.apple.xpc.launchctl",
      "pid": 54108
    }
  },
  "privileges": {
    "subject": "/Library/LaunchDaemons/corp.sap.privileges.daemon.plist",
    "event_type": "EXEC",
    "event_time":"2026-12-18T10:01:21Z"
  }
}
```
