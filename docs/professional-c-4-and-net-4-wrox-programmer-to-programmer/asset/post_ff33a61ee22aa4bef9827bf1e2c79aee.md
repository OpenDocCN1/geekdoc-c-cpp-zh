
and references two access control lists: a discretionary access control list (DACL) and a system access control list (SACL). The DACL defines who has access or no access; the SACL defines audit rules for security event logging. An ACL contains a list of access control entries (ACE). The ACE contains a type, a security identifier, and rights. With the DACL, the ACE can be of type access allowed or access denied. Some of the rights that you can set and get with a file are create, read, write, delete, modify, change permissions, and take ownership.

![](img/70ec1e507fa16a933b9a183760a019c9_620_0.png)

### FIGURE 21-3

The classes to read and modify access control are located in the namespace System.Security.AccessControl. The following program demonstrates reading the access control list from a file.

The FileStream class defines the GetAccessControl() method, which returns a FileSecurity object. FileSecurity is the .NET class that represents a security descriptor for files. FileSecurity derives from the base classes ObjectSecurity, CommonObjectSecurity, NativeObjectSecurity, and FileSystemSecurity. Other classes that represent a security descriptor are CryptoKeySecurity, EventWaitHandleSecurity, MutexSecurity, RegistrySecurity, SemaphoreSecurity, PipeSecurity, and ActiveDirectorySecurity. All of these objects can be secured using an access control list. In general, the corresponding .NET class defines the method GetAccessControl() to return the corresponding security class; for example, the Mutex.GetAccessControl() method returns a MutexSecurity, and the PipeStream.GetAccessControl() method returns a PipeSecurity.

The File class defines methods to read and change the DACL and SACL. The method GetAccessRules() returns the DACL in the form of the class AuthorizationRuleCollection. To access the SACL, you can use the method GetAuditRules().

With the method GetAccessRules(), you can define inherited access rules, and not only access rules directly defined with the object, should be used. The last parameter defines the type of the security identifier that should be returned. This type must derive from the base class IdentityReference. Possible types are NTAccount and SecurityIdentifier. Both of these classes represent users or groups. The NTAccount class finds the security object by its name and the SecurityIdentifier class finds the security object by a unique security identifier.

The returned AuthorizationRuleCollection contains AuthorizationRule objects. The AuthorizationRule is the .NET representation of an ACE. With the sample here, a file is accessed, so the AuthorizationRule can be cast to a FileSystemAccessRule. With ACEs of other resources, different .NET representations exist, such as MutexAccessRule and PipeAccessRule. With the FileSystemAccessRule class, the properties AccessControlType, FileSystemRights, and IdentityReference return information about the ACE.

```
using System;
using System.IO;
using System.Security.AccessControl;
using System.Security.Principal;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static void Main(string[] args)
        {
            string filename = null;
            if (args.Length == 0)
            {
                return;
            }
            filename = args[0];
            FileStream security = File.Open(filename, FileMode.Open);
            FileSystemSecurity securityDescriptor = security.GetAccessControl();
            AuthorizationRuleCollection rules =
                securityDescriptor.GetAccessRules(true, true,
                typeof(NTAccount));
            foreach (AuthorizationRule rule in rules)
            {
                var fileRule = rule as FileSystemAccessRule;
                Console.WriteLine("Access type: {0}", fileRule.AccessControlType);
                Console.WriteLine("Rights: {0}", fileRule.FileSystemRights);
                Console.WriteLine("Identity: {0}",
                fileRule.IdentityReference.Value);
                Console.WriteLine();
            }
        }
    }
}
```

code snippet FileAccessControl/Program.cs

By running the application and passing a filename, you can see the access control list for the file. The output shown here lists full control to Administrators and System, modification rights to authenticated users, and read and execute rights to all users belonging to the group Users:

- Access type: Allow
- Rights: FullControl
- Identity: BUILTIN\Administrators

- Access type: Allow
- Rights: FullControl
- Identity: NT AUTHORITY\SYSTEM

- Access type: Allow
- Rights: Modify, Synchronize
- Identity: NT AUTHORITY\Authenticated Users

- Access type: Allow
- Rights: ReadAndExecute, Synchronize
- Identity: BUILTIN\Users

Setting access rights is very similar to reading access rights. To set access rights, several resource classes that can be secured offer the SetAccessControl() and ModifyAccessControl() methods. The sample code here modifies the access control list of a file by invoking the SetAccessControl() method from the File class. To this method a FileSystemSecurity object is passed. The FileSecurity object is filled with FileSystemAccessRule objects. The access rules listed here deny write access to the Sales group, give read access to the Everyone group, and give full control to the Developers group.

> This program runs on your system only if the Windows groups Sales and Developers are defined. You can change the program to use groups that are available in your environment.

```
private static void WriteAcl(string filename)
{
    var salesIdentity = new NTAccount("Sales");
    var developersIdentity = new NTAccount("Developers");
    var everyoneIdentity = new NTAccount("Everyone");

    var salesAce = new FileSystemAccessRule(salesIdentity,
        FileSystemRights.Write,
        AccessControlType.Deny);

    var everyoneAce = new FileSystemAccessRule(everyoneIdentity,
        FileSystemRights.Read,
        AccessControlType.Allow);

    var developersAce = new FileSystemAccessRule(developersIdentity,
        FileSystemRights.FullControl,
        AccessControlType.Allow);

    var securityDescriptor = new FileSystemAccessRule();
    securityDescriptor.SetAccessRule(everyoneAce);
    securityDescriptor.SetAccessRule(developersAce);
    securityDescriptor.SetAccessRule(salesAce);

    File.SetAccessControl(filename, securityDescriptor);
}
```

> You can verify the access rules by opening the Properties window and selecting a file in the Windows Explorer. Selecting the Security tab lists the access control list.

## CODE ACCESS SECURITY

What is the importance of code access security? With role-based security, you can define what the user is allowed to do. Code access security defines what the code is allowed to do. .NET 4 simplifies this model by removing the complex policy configuration that existed up to .NET 3.5 and adding the security transparency level 2. Security transparency level existed before, but Level 2 is new with .NET 4. Security transparency makes a distinction between code that is allowed to do privileged calls (such as calling native code) and code that is not allowed to do so. The code is grouped into three categories:

- Security-critical code can run any code. This code can be called by transparent code.
- Safe-critical code can be called by transparent code. Security verifications are done with this code.
- Transparent code is very limited in what it can do. This code is allowed to run in a specified permission set and it runs in a sandbox. It cannot contain unsafe or unverifiable code, and cannot call security critical code.

If you write Windows applications, the restricted code permissions do not apply. Applications running on the desktop have full trust privileges and can contain any code. Sandboxing is used with Silverlight applications as well as ASP.NET applications that are hosted from a web provider, or with custom functionality, such as running add-ins with the Managed Add-In Framework.

> The Managed Add-In Framework is explained in Chapter 50, available on the book's web site.
