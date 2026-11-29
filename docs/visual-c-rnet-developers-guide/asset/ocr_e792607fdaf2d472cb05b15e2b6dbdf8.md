add more than one password filter to the Notification Package key. Windows calls each filter in turn to verify the password added by the user.

Creating a password filter is easy. Start by creating a standard DLL project. The DLL you create has to export three functions. The following list provides a description of each function.

+   - **InitializeChangeNotify()** This function returns TRUE if the password filter DLL is loaded, FALSE if it isn't.
+   - **PasswordChangeNotify()** This function is called by the LSA after a password change is made. The password filter will receive, as input, the username, RID, and new password. The default return value is STATUS_SUCCESS.
+   - **PasswordFilter()** This function is called by the LSA prior to a password change so the filter can verify the new password. The LSA provides the account name, username, new password, and operation type as input. The operation type is set to TRUE if the password is being set (normal for a new user) rather than changed. A return value of TRUE indicates that the password is good.

# WinLogon User Interface

The Windows logon dialog we're all used to seeing is the one that appears when Windows first starts. Windows registers the CTRL-ALT-DELETE key sequence as the one that will initialize Winlogon, which means that Windows uses Winlogon in more than one place. In fact, these places are defined through the desktops that Winlogon creates as part of Windows initialization process: Winlogon, application, and screen saver. Windows protects all three desktops by any access except for Winlogon and protected system processes. When the user presses CTRL-ALT-DELETE and sees the Windows Security dialog, what they're seeing is the Winlogon desktop.

The DLL associated with Winlogon is GINA.DLL (MSGINA.DLL is the default GINA.DLL in Windows 2000). GINA stands for graphical identification and authentication. This application performs the logon process, and you can replace it with your own version of the DLL. For example, you might want to create a version of GINA that polled a smart card reader or a retinal scanner instead of presenting the usual logon dialog.

Adding your custom GINA.DLL to Windows is easy. All you need to do is add a value named GinaDLL to the HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon key. This value should contain the name of your GinaDLL (normally GINA.DLL).

Since the Winlogon.EXE and GINA.DLL are called before there's a session you can use for debugging purposes, Microsoft provides a special way for you to enter debug mode when working with this kind of DLL. All you need to do is add a heading to WIN.INI named [WinlogonDebug]. Windows includes many switches you can use to debug your GINA.DLL, including one that allows you to bypass the normal Winlogon process. (You need this back door in case the DLL fails to function in order to change the registry settings.)

When creating a GINA.DLL, you use a standard DLL project. A GINA.DLL must export specific functions because Winlogon.EXE will call those functions during the logon process (and at other times when the system needs to verify the identity of the user). Table 15-1 provides a brief overview of the various functions that a GINA.DLL must export.

| Function Name | Description |
| :--- | :--- |
| WlxActivateUserShell | Starts the user shell program, which is normally Explorer.EXE. |