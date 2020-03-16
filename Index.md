# How to replace syskey

<img align="right" src="https://github.com/Strappazzon/SCAM-Lock-Tool/blob/master/.github/images/file_permissions.png?raw=true" alt="syskey permissions"></img>

Replacing a system file is not as easy as a copy and paste, you need to take ownership over the file. To do so:

* Go to `C:\Windows\System32` and right click on `syskey.exe`
* Click **Properties**, open the **Security** tab, click the **Advanced** button, then open the **Owner** tab
  * As you can see the owner of the file is **TrustedInstaller** and not your current account
* Click the **Edit** button (in Windows 10, it’s **Change**) and select the *Administrators* group
* Click the **OK** button
  * The current owner is now the **Administrators** group (which includes your account assuming you are an administrator)
* Click **OK** until you have closed all properties windows and are back to the Explorer screen
* Right-click on **syskey.exe** and click **Properties > Security tab > Advanced button** again
* Click the **Change permissions...** button, select **Administrators** from the list and then click the **Edit...** button
* Tick the box next to **Full Control** and click **OK** until you close all the dialogs
  * Windows will ask you: "*You are about to change the permission settings on system folders* [...] *Do you want to continue?*", confirm with **Yes**

Now make a backup of `syskey.exe` and then paste my version of syskey inside `C:\Windows\System32`.