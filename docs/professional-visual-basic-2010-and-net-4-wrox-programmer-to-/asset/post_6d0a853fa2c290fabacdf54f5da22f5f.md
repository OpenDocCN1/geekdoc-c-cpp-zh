
```
FileIOPermissionAccess.AllAccess,
    "C:\Test")
    Try
        Dim strmWrite As New IO.StreamWriter(
            File.Open("C:\Test\Permission.txt",
            IO.FileMode.Open))
        strmWrite.WriteLine("Hi there!")
        strmWrite.Flush()
        strmWrite.Close()
        Dim objWrite As New IO.StreamWriter(
            File.Open("C:\Test\NoPermission.txt",
            IO.FileMode.Open))
        objWrite.WriteLine("Hi there!")
        objWrite.Flush()
        objWrite.Close()
    'Uncomment the lines below (comment those above) to reverse the test.
    'Dim objP = New FileIOPermission(FileIOPermissionAccess.Read, "C:\")
    'objP.PermitOnly()
    'Dim temp = objP.AllFilesToString()
    'Dim strmWrite As New IO.StreamWriter(
    '    File.Open("C:\Test\Permission.txt",
    '    IO.FileMode.Open)
    'strmWrite.WriteLine("Hi there!")
    'strmWrite.Flush()
    'strmWrite.Close()
    'Dim objWrite As New IO.StreamWriter(
    '    File.Open("C:\Test\NoPermission.txt",
    '    IO.FileMode.Open)
    'objWrite.WriteLine("Hi there!")
    'objWrite.Flush()
    'objWrite.Close()
    'Catch objja As System.Exception
    '    MessageBox.Show(objja.Message)
End Try
End Sub
```

*Code snippet from Form1.vb*

The first example attempts to access a file in the file system. This illustrates the use of the FileIOPermission class. Create a new folder on your C:\ drive called Test. Within this folder create two new files, the first file C:\Test\Permission.txt will use the default permissions assigned when you create the account. The second file C:\Test\NoPermission.txt (these files are not part of the download) has its permissions modified.

To do this, access the file's properties by right-clicking on the file and choosing Properties. On the Properties dialog select the Security tab and then use the Advanced button. Within the Advanced Security Settings dialog use the Change Permission button to open the Advanced Security Settings dialog. Next go to the bottom of this dialog and uncheck the check box “Include inheritable permissions from this object’s parent” check box. You will need to verify that you want to add the security settings for this file to the file itself. After returning to the original Properties dialog by clicking the OK buttons you will want to remove the settings for Authorized Users. To do this you will need to use the Edit button to access the Permission dialog where you can use the Remove button. After having done this you will have removed the default modify permission for authenticated users to this file. The result should be the permission level that is depicted in Figure 32-3. Note that there are only three Group or usernames assigned permissions.

![](img/855329d412afe94041d9d66af91073f1_1074_0.png)

## FIGURE 32-3

Looking at the previous code snippet notice that the Sub TestFileIOPermission first grants FileIO write permissions to the current user and attempts to access both files. This will fail for the NoPermission.txt file because code access security can't grant additional access to a user at runtime. You can see this result in the error shown in Figure 32-4.

![](img/855329d412afe94041d9d66af91073f1_1074_1.png)

## FIGURE 32-4

Now to test the reverse, comment out the top half of the preceding method and uncomment the bottom half. Now the method uses the PermitOnly assignment to limit the user to ReadOnly permissions for the FileIO permission set. In this case the code will fail when attempting to write to the Permission.txt file because of the stricter limits of this setting as opposed to what the operating system would allow. You can see this result in the error shown in Figure 32-5.

![](img/855329d412afe94041d9d66af91073f1_1075_0.png)

## FIGURE 32-5

## USER ACCESS CONTROL

With the introduction of Windows Vista and continuing with Windows 7, developers became aware of a new security model: User Access Control (UAC). The core premise of UAC is that even a user with administrative rights should normally run in the context of a reduced privilege user account. The concept is quite simply a best practice. Unfortunately, as with any situation where rights are reduced, application developers and users have spent so much time running with elevated permissions that any time the system interrupts what they want to become upset. But for security to work, sometimes its best to keep access limited and force you to recognize when you are granting access. This is what the UAC system does: it forces the access to still have to be granted by a user that access, but the system makes you pause, and evaluate if the action you are about to take is worth granting UAC access. If you are installing software, you probably won’t mind being asked if you want to install software you don’t fully trust is attempting privileged access that you may not expect or want it to have, if you are far better off than had the system not prompted you to grant that access. All for the price of a click of your mouse.

UAC gets a bit of a bad rap in part because it was introduced to end users as part of Vista before custom application developers, or even Microsoft developers, could get out in front of the required code changes. Thus, user’s were asking, “Why am I getting this prompt?” Developers, having no real good answers then, had to answer, “Because Vista changed things.” The unfortunate result is that many people and organizations have turned off UAC. However, as a developer you should now have it reenabled on your desktop and should begin to understand how to work both within its default constraints and beyond them.

## DEFINING YOUR APPLICATION UAC SETTINGS

By default in Visual Studio 2010, your application settings include information related to UAC. It is possible to create your application so that it ships with certain permissions. Within your application manifest you'll find the section `requestedPrivileges`. This section is where the requested UAC execution level for your application is defined.

To get to your application manifest, right-click on your project in Solution Explorer and select Properties. In the Properties pane, select the Application tab and there you'll find a button labeled View Windows Settings. Selecting this button will open your application manifest (`app.manifest`) XML file in the editor window. Within XML, you'll find the `requestedPrivileges` node, a copy of which is shown in the following code block:

```
<?xml version="1.0" encoding="utf-8"?>
<asmv1:application xmlns:asmv1="urn:schemas-microsoft-com:asm.v1">
  <asmv1:trustInfo>
    <security>
      <requestedPrivileges>
        <!-- UAC Manifest Options
             If you want to change the Windows User Account Control level replace the
             requestedExecutionLevel node with one of the following. -->
        <requestedExecutionLevel level="asInvoker" uiAccess="false" />
        <requestedExecutionLevel level="requireAdministrator" uiAccess="false" />
        <requestedExecutionLevel level="highestAvailable" uiAccess="false" />
        Specifying requestedExecutionLevel node will disable file and registry virtualization.
        If you want to utilize File and Registry Virtualization for backward
        compatibility then delete the requestedExecutionLevel node.-->
      </requestedPrivileges>
    </security>
  </asmv1:trustInfo>
</asmv1:application>
```

Code snippet from app.manifest

The beauty of this XML is that Microsoft took the time to include meaningful XML comments about the `requestedExecutionLevel` setting. By default, as shown in the preceding snippet, your application requests to run `asInvoker`. Thus, as discussed earlier when looking at which group you are running as, this means you are running as a user, not an administrator.

As the comments make clear, it is possible to change this to `requireAdministrator`, so make this change. Next ensure that you have both the `Sub DisplayPrincipalIdentity()` and the `Sub TestFileIOPermission()` uncommented in the `ButtonTest` click event handler within the `ProVb_Security` project. Finally, within the `Sub TestFileIOPermission()`, ensure that you have restored which block is commented out; the code should look like the previous listing where the bottom half of the method is commented and the top half is uncommented. Now that you have indicated that this application requires administrator privileges, you can repeat the first test where the user account didn't have permission to write to `NoPermission.txt`, but where the code attempted to grant permission. Note, this test depends on the Administrator having permission to access the file `C:\Test\NoPermission.txt`. Save your change to the app-manifest and attempt to run the application. If you are running Windows 7 and didn't start Visual Studio 2010 using Run as Administrator you should get the error shown in Figure 32-6.

![](img/855329d412afe94041d9d66af91073f1_1076_0.png)

## FIGURE 32-6
