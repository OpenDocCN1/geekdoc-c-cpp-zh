
You can apply a very fine-grained list of permissions to an assembly or a request from code. The following list describes a few of the code access permissions provided by the CLR; as you can see, you have a lot of control over what code is or is not permitted to do:

| PERMISSION | DESCRIPTION |
|---|---|
| DirectoryServicesPermission | Controls access to Active Directory through the System.DirectoryServices classes |
| DnsPermission | Controls use of the TCP/IP Domain Name System (DNS) |
| EnvironmentPermission | Controls the use of read and write environment variables |
| EventLogPermission | Controls the ability to read and write to the event log |
| FileDialogPermission | Controls access to files that have been selected by the user in the Open dialog. This permission is commonly used when FileIOPermission is not granted in order to maintain limited access to files. |
| FileIOPermission | Controls the ability to work with files (reading, writing, and appending to files, as well as creating, altering, and accessing folders) |
| IsolatedStorageFilePermission | Controls access to private virtual file systems |
| IsolatedStoragePermission | Controls access to isolated storage—storage associated with an individual user and with some aspect of the code's identity. Isolated storage is discussed in Chapter 24. |
| MessageQueuePermission | Controls the use of message queues through the Microsoft Message Queue |
| PerformanceCounterPermission | Controls the use of performance counters |
| PrintingPermission | Controls the ability to print |
| ReflectionPermission | Controls the ability to discover information about a type at runtime by using System.Reflection |
| RegistryPermission | Controls the ability to read, write, create, or delete registry keys and values |
| SecurityPermission | Controls the ability to execute, assert permissions, call into unmanaged code, skip verification, and other rights |
| ServiceControllerPermission | Controls the ability to control Windows Services |
| SqlClientPermission | Controls access to SQL Server databases with the .NET data provider for SQL Server |
| UIPermission | Controls access to the user interface |
| WebPermission | Controls the ability to make or accept connections to or from the Web |

With each of these permission classes, it is often possible to specify an even deeper level of granularity; for example, the DirectoryServicesPermission enables you to differentiate between read and write access, and to define which entries in the directory services are allowed or denied access.

## Permission Sets

A permission set is a collection of permissions. Using a permission set, it is not necessary to apply every single permission to code; permissions are grouped into a permission set. For example, an assembly that has the FullTrust permission set has full access to all resources. With the LocalIntranet permission set, the assembly is restricted; that is, it is not allowed to write to the file system other than using the isolated storage. You can create a custom permission set that includes required permissions.

By assigning the permission to code groups, there is no need to deal with every single permission. Instead, the permissions are applied in blocks, which is why .NET has the concept of permission sets, lists of code access permissions grouped into a named set. The following list explains the seven named permission sets included out of the box:

- FullTrust—No permission restrictions.
- SkipVerification—Verification is not performed.
- Execution—Grants the ability to run, but not access, any protected resources.
- Nothing—Grants no permissions and prevents the code from executing.
- LocalIntranet—Specifies a subset of the full set of permissions. For example, file I/O is restricted to read access on the share where the assembly originates. With .NET 3.5 and earlier editions (before .NET 3.5 SP1), this permission set was used when an application was running from a network share.
- Internet—Specifies the default policy for code of unknown origin. This is the most restrictive policy. For example, code executing in this permission set has no file I/O capability, cannot read or write event logs, and cannot read or write environment variables.
- Everything—Grants all the permissions listed under this set, except the permission to skip code verification. The administrator can alter any of the permissions in this permission set. This is useful when the default policy needs to be tighter.

> NOTE You can change the definitions of only the Everything permission set; the other sets are fixed and cannot be changed. Of course, you can also create your own permissions set.

## Demanding Permissions Programmatically

An assembly can demand permissions declaratively or programmatically. The following code snippet demonstrates how permissions can be demanded with the method DemandFileIOPermissions. If you import the namespace System.Security.Permissions, you can check for permissions by creating a FileIOPermission object, and calling its Demand method. This verifies whether the caller of the method hereof has the required FileIOPermission; that is, it has the required permissions. In case the Demand method fails, an exception of type SecurityException is thrown. It’s OK not to catch the exception and let it be handled by the caller (code file DemandPermissionDemo/DemandPermissions.cs).

```
using System;
using System.Security;
using System.Security.Permissions;

[assembly: AllowPartiallyTrustedCallers()]

namespace Wrox.ProCSharp.Security
{
    [SecuritySafeCritical]
    public class DemandPermissions
    {
        public void DemandFileIOPermissions(string path)
        {
            var fileIOPermission = new
                FileIOPermission(PermissionState.Unrestricted);
            fileIOPermission.Demand();
            //...
        }
    }
}
```

FileIOPermission is contained within the System.Security.Permissions namespace, which is home to the full set of permissions and also provides classes for declarative permission attributes for the parameters that are used to create permissions objects (for example, creating a FileIOPermission specifying whether read-only or full access is needed).

To catch exceptions thrown by the CLR when code attempts to act contrary to its granted permissions, you can catch the exception of the type SecurityException, which provides access to a number of useful pieces of information, including a human-readable stack trace (SecurityException.StackTrace) and a reference to the method that threw the exception (SecurityException.TargetSite). SecurityException even provides you with the SecurityException.PermissionType property, which returns the type of Permission object that caused the security exception to occur.

If you just use the .NET classes for file I/O, you don't have to demand the FileIOPermission yourself, as it is required by the .NET classes doing file I/O. However, you need to make the demand yourself if you wrap native API calls such as CreateFileTransacted. In addition, you can use this mechanism to demand custom permissions from the caller.

## Using the Sandbox API to Host Unprivileged Code

By default, with a desktop application, the application has full trust. Using the Sandbox API, you can create an app-domain that doesn't have full trust.

To see the Sandbox API in action, first create a C# library project named RequireFileIOPermissionsDemo. This library contains the class RequirePermissionsDemo with the method RequireFilePermissions. This method returns true or false, depending on whether the code has file permissions. With the implementation of this code, the File class creates a file wherever the path is passed with the argument variable path. In case writing the file fails, an exception of type SecurityException is thrown. The File class checks for the FileIOSecurity as described earlier with the DemandPermissionDemo sample. If the security check fails, a SecurityException is thrown by the Demand method of the FileIOSecurity class. Here, the SecurityException is caught to return false from the RequireFilePermissions method (code file RequireFileIOPermissionsDemo/RequirePermissionsDemo.cs):

```
using System;
using System.IO;
using System.Security;

[assembly: AllowPartiallyTrustedCallers()]

namespace Wrox.ProCSharp.Security
{
    [SecuritySafeCritical]
    public class RequirePermissionsDemo : MarshalByRefObject
    {
        public bool RequireFilePermissions(string path)
        {
            bool accessAllowed = true;

            try
            {
                StreamWriter writer = File.CreateText(path);
                writer.WriteLine("written successfully");
