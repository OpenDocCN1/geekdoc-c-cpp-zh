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

# CODE ACCESS SECURITY

What is the importance of code access security? With role-based security, you can define what the user is allowed to do. Code access security defines what the code is allowed to do. .NET 4 simplifies this model by removing the complex policy configuration that existed up to .NET 3.5 and adding the security transparency level 2. Security transparency level existed before, but Level 2 is new with .NET 4. Security transparency makes a distinction between code that is allowed to do privileged calls (such as calling native code) and code that is not allowed to do so. The code is grouped into three categories:

+   - Security-critical code can run any code. This code can be called by transparent code.
+   - Safe-critical code can be called by transparent code. Security verifications are done with this code.
+   - Transparent code is very limited in what it can do. This code is allowed to run in a specified permission set and it runs in a sandbox. It cannot contain unsafe or unverifiable code, and cannot call security critical code.

If you write Windows applications, the restricted code permissions do not apply. Applications running on the desktop have full trust privileges and can contain any code. Sandboxing is used with Silverlight applications as well as ASP.NET applications that are hosted from a web provider, or with custom functionality, such as running add-ins with the Managed Add-In Framework.

> The Managed Add-In Framework is explained in Chapter 50, available on the book's web site.