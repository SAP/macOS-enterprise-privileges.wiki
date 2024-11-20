![Privileges Banner](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/github%20banner%20new.png)


# Frequently Asked Questions
### Why does the icon for Privileges.app change colors in the Dock?

This is by design. The icon is green and displays a locked padlock when you are a standard user. It looks like this:


<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/locked.png" width="300">

<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/locked_managed.png" width="300">



The icon is orange and displays an unlocked padlock icon when you are an administrator. It looks like this:


<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/unlocked.png" width="300">
<img src="https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/unlocked_managed.png" width="300">





### By default, is there a time limit on the admin rights granted by Privileges?
Yes. By default, administrator privileges are granted for 20 minutes (if not configured otherwise). However, if necessary, you can configure Privileges not to remove administrator privileges by setting the expiration interval to “Never”.

### Can I set Privileges to give me administrator rights for a defined amount of time?
Yes. You can set a time after which the administrator rights will expire in the settings.

### How do the app components communicate with each other?

In this illustration you can get an overview of how the different app components communicate with each other:


![IllustrationAppComponents](https://github.com/SAP/macOS-enterprise-privileges/blob/main/readme_images/IllustrationAppComponents.png)

