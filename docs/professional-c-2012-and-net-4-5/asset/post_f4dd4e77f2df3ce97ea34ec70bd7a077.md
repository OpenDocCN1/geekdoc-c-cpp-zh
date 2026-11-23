
The SetPrincipalPolicy method specifies that the principal in the current thread should hold a WindowsIdentity object. Other options that can be specified with SetPrincipalPolicy are NoPrincipal and UnauthenticatedPrincipal. All identity classes, such as WindowsIdentity, implement the IIdentity interface, which contains three properties—AuthenticationType, IsAuthenticated, and Name—for all derived identity classes to implement.

Add the following code to access the principal's properties:

```
var principal = WindowsPrincipal.Current as WindowsPrincipal;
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

## Roles

Role-based security is especially useful when access to resources is an issue. A primary example is the finance industry, in which employees' roles define what information they can access and what actions they can perform.

Role-based security is also ideal for use in conjunction with Windows accounts, or a custom user directory to manage access to web-based resources. For example, a web site could restrict access to its content until a user registers with the site, and then additionally provide access to special content only if the user is a paying subscriber. In many ways, ASP.NET makes role-based security easier because much of the code is based on the server.

For example, to implement a Web service that requires authentication, you could use the account subsystem of Windows and write the web method in such a way that it ensures that the user is a member of a specific Windows user group before allowing access to the method's functionality.

Imagine a scenario with an intranet application that relies on Windows accounts. The system has a group called Manager and a group called Assistant; users are assigned to these groups according to their role within the organization. Suppose the application contains a feature that displays information about employees that should be accessed only by users in the Manager group. You can easily use code that checks whether the current user is a member of the Manager group and thereby permitted or denied access.

However, if you decide later to rearrange the account groups and introduce a group called Personnel that also has access to employee details, you will have to go through all the code and update it to include rules for this new group.

A better solution would be to create a permission called something like ReadEmployeeDetails and assign it to groups where necessary. If the code applies a check for the ReadEmployeeDetails permission, updating the application to allow those in the Personnel group access to employee details is simply a matter of creating the group, placing the users in it, and assigning the ReadEmployeeDetails permission.

## Declarative Role-Based Security

Just as with code access security, you can implement role-based security requests (“the user must be in the Administrators group”) using imperative requests by calling the IsInRole() method from the IPrincipal interface, or using attributes. You can state permission requirements declaratively at the class or method level using the PrincipalPermission attribute (code file roleBasedSecurity/Program.cs):

```
using System;
using System.Security;
using System.Security.Principal;
using System.Security.Permissions;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static void Main()
        {
            AppDomain.CurrentDomain.SetPrincipalPolicy(
                PrincipalPolicy.WindowsPrincipal);
            try
            {
                ShowMessage();
            }
            catch (SecurityException exception)
            {
                Console.WriteLine("Security exception caught ({0})",
                    exception.Message);
                Console.WriteLine("The current principal must be in the local " +
                    "Users group");
            }
        }

        [PrincipalPermission(SecurityAction.Demand, Role = "BUILTIN\\Users")]
        static void ShowMessage()
        {
            Console.WriteLine("The current principal is logged in locally ");
            Console.WriteLine("member of the local Users group");
        }
    }
}
```

The ShowMessage method will throw an exception unless you execute the application in the context of a user in the Windows local Users group. For a web application, the account under which the ASP.NET code is running must be in the group, although in a real-world scenario you would certainly avoid adding this account to the administrators group!

If you run the preceding code using an account in the local Users group, the output will look like this:

```
The current principal is logged in locally
(member of the local Users group)
```

## Claims

Instead of using roles, claims can be used to access information about a user. Claims are associated with an entity and describe the capabilities of the entity. An entity is usually a user, but can be an application as well. Capabilities describe what the entity is allowed to do. This way, claims are much more flexible than the role model is.

With .NET 4.5, all the principal classes derive from the base class ClaimsPrincipal. This way, it’s possible to access claims from users with the Claims property of a principal object. Using the following code snippet, information about all claims is written to the console:

```
Console.WriteLine();
Console.WriteLine("Claims");
foreach (var claim in principal.Claims)
{
    Console.WriteLine("{0}:\t{1}", claim.Subject);
    Console.WriteLine("Issuer: {0}.\t", claim.Issuer);
    Console.WriteLine("Type: {0}.\t", claim.Type);
    Console.WriteLine("Value Type: {0}.\t", claim.ValueType);
    Console.WriteLine("Value: {0}.\t", claim.Value);
    foreach (var prop in claim.Properties)
    {
        Console.WriteLine("{0}:{1}", prop.Key, prop.Value);
    }
    Console.WriteLine();
}
```

Here is an extract of the claims from the Windows Live account, which provides information about the name, the primary ID, and the group identifiers:

```
Claims
Subject: SYSTEM.Security.WindowsIdentity
Issuer: AD AUTHORITY
Type: http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name
Value Type: http://www.w3.org/2001/XMLSchema#string
Value: THERMOS\Christian
Subject: SYSTEM.Security.Principal.WindowsIdentity
Issuer: AUTHORITY
Type: http://schemas.microsoft.com/ws/2008/06/identity/claims/primarysid
Value Type: http://www.w3.org/2001/XMLSchema#string
Value: S-1-5-21-141171500-312083878-1364686672-1001
Property: http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname NTAuthority
Subject: SYSTEM.Security.Principal.WindowsIdentity
Issuer: AD AUTHORITY
Type: http://schemas.microsoft.com/ws/2008/06/identity/claims/groupsid
Value Type: http://www.w3.org/2001/XMLSchema#string
Value: S-1-1-0
Property: http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname WorldAuthority
Subject: SYSTEM.Security.Principal.WindowsIdentity
Issuer: AD AUTHORITY
Type: http://schemas.microsoft.com/ws/2008/06/identity/claims/groupsid
```
