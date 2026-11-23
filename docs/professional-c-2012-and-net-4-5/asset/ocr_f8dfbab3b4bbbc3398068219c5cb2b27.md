The SetPrincipalPolicy method specifies that the principal in the current thread should hold a WindowsIdentity object. Other options that can be specified with SetPrincipalPolicy are NoPrincipal and UnauthenticatedPrincipal. All identity classes, such as WindowsIdentity, implement the IIdentity interface, which contains three properties—AuthenticationType, IsAuthenticated, and Name—for all derived identity classes to implement.

Add the following code to access the principal's properties:

```
ver principal = WindowsPrincipal.Current as WindowsPrincipal;
var identity = principal.Identity as WindowsIdentity;
Console.WriteLine("Identity: {0}", identity.Name.ToString());
Console.WriteLine("Name: {0}", identity.Name);
Console.WriteLine("Users: {0}", "");
principal.IsInRole(WindowsBuiltInRole.Administrator);
Console.WriteLine("Administrator: {0}", "");
principal.IsInRole(WindowsBuiltInRole.User);
Console.WriteLine("Authenticated: {0}", identity.IsAuthenticated);
Console.WriteLine("AuthType: {0}", identity.AuthenticationType);
Console.WriteLine("Anonymous: {0}", identity.IsAnonymous);
Console.WriteLine("Token: {0}", identity.Token);
```

The output from this console application looks similar to the following; it varies according to your machine's configuration and the roles associated with the account under which you are signed in. Here, the account is a Windows Live account mapped to the Windows 8 account, and thus the AuthType is LiveSSP:

```
IdentityType: System.Security.Principal.WindowsIdentity
Name: THEROOPSIDE\Christian
'Users': True
'Administrators': False
Authenticated: True
AuthType: LiveSSP
Anonymous: False
Token: 486
```

It is often beneficial to be able to easily access details about the current users and their roles. With this information, you can make decisions about what actions should be permitted or denied. The ability to make use of roles and Windows user groups provides the added benefit that administration can be handled using standard user administration tools, and you can usually avoid altering the code when user roles change. The following section looks at roles in more detail.

# Roles

Role-based security is especially useful when access to resources is an issue. A primary example is the finance industry, in which employees' roles define what information they can access and what actions they can perform.

Role-based security is also ideal for use in conjunction with Windows accounts, or a custom user directory to manage access to web-based resources. For example, a web site could restrict access to its content until a user registers with the site, and then additionally provide access to special content only if the user is a paying subscriber. In many ways, ASP.NET makes role-based security easier because much of the code is based on the server.

For example, to implement a Web service that requires authentication, you could use the account subsystem of Windows and write the web method in such a way that it ensures that the user is a member of a specific Windows user group before allowing access to the method's functionality.

Imagine a scenario with an intranet application that relies on Windows accounts. The system has a group called Manager and a group called Assistant; users are assigned to these groups according to their