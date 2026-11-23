
ensuring the security of an application in regard of the user is a two-part process: First, users need to be authenticated, and then they need to be authorized to verify that they are allowed to use the requested resources.

What about data that is stored or sent across the network? Is it possible for someone to access this data, for example, by using a network sniffer? Encryption of data is important in this regard. Some technologies, such as Windows Communication Foundation (WCF), provide encryption capabilities by simple configuration, so you can see what’s done behind the scenes.

Yet another aspect is the application itself. If the application is hosted by a web provider, how is the application restricted from doing harm to the server?

This chapter explores the features available in .NET to help you manage security, demonstrating how .NET protects you from malicious code, how to administer security policies, and how to access the security subsystem programmatically.

You can also read about the issues you need to be aware of when making web applications secure.

## VERIFYING USER INFORMATION

Two fundamental pillars of security are authentication and authorization. Authentication is the process of identifying the user, and authorization occurs afterward to verify that the identified user is allowed to access a specific resource. This section shows how to get information about users with identities and principals.

### Working with Windows Identities

You can identify the user running the application by using an identity. The WindowsIdentity class represents a Windows user. If you don’t identify the user with a Windows account, you can use other classes that implement the interface IIdentity. With this interface you have access to the name of the user, information about whether the user is authenticated, and the authentication type.

A principal is an object that contains the identity of the user and the roles to which the user belongs. The interface IPrincipal defines the property Identity, which returns an IIdentity object, and the method IsInRole with which you can verify that the user is a member of a specific role. A role is a collection of users who have the same security permissions, and it is the unit of administration for users. Roles can be Windows groups or just a collection of strings that you define.

The principal classes available with .NET are WindowsPrincipal, GenericPrincipal, and RolePrincipal. Since .NET 4.5, these principal types derive from the base class ClaimsPrincipal. You can also create a custom principal class that implements the interface IPrincipal or derives from ClaimsPrincipal.

The sample code runs only on Windows and makes use of the following dependency and namespaces:

- Dependency
- System.Security.Principal.Windows
- Namespaces
- System
- System.Collections.Generic
- System.Security.Claims
- System.Security.Principal

The following example creates a Console App (.NET Core) that provides access to the principal in an application that, in turn, enables you to access the underlying Windows account. You need to import the System.Security.Principal and System.Security.Claims namespaces. The Main method invokes the method ShowIdentityInformation to write information about the WindowsIdentity to the console, ShowPrincipal to write additional information that is available with principals, and ShowClaims to write information about claims (code file WindowsPrincipal/Program.cs):

```
static void Main()
{
    WindowsIdentity identity = ShowIdentityInformation();
    WindowsPrincipal principal = ShowPrincipal(identity);
    ShowClaims(principal.Claims);
}
```

The method ShowIdentityInformation creates a WindowsIdentity object by invoking the static GetCurrent method of the WindowsIdentity class and accesses its properties to show the identity type, name of the identity, authentication type, and other values (code file WindowsPrincipal/Program.cs):

```
public static WindowsIdentity ShowIdentityInformation()
{
    WindowsIdentity identity = WindowsIdentity.GetCurrent();
    if (identity == null)
    {
        Console.WriteLine("not a Windows Identity");
        return null;
    }
    Console.WriteLine("Identity Type: {0}");
    Console.WriteLine("Name: {0}");
    Console.WriteLine("Authenticated: {0}");
    Console.WriteLine("Authentication Type: {0}");
    Console.WriteLine("Anonymous? {0}");
    Console.WriteLine("Access Token: {0}");
    return identity;
}
```

All identity classes, such as WindowsIdentity, implement the IIdentity interface, which contains three properties—AuthenticationType, IsAuthenticated, and Name—for all derived identity classes to implement. The other properties you’ve seen with the WindowsIdentity are specific to this kind of identity.

When you run the application, you see information like what’s shown in the following snippet. The authentication type shows CloudAP because I’m logged into the system using a Microsoft Live account. Active Directory shows up in the authentication type if you’re using Active Directory.

```
Identity Type: System.Security.Principal.WindowsIdentity
Name: THEROO\Christian
Authenticated: True
Authentication Type: CloudAP
Anonymous? False
Access Token: 564
```

### Windows Principals

A principal contains an identity and offers additional information, such as roles the user belongs to. Principals implement the interface IPrincipal, which offers the method IsInRole in addition to an Identity property. With Windows, all the Windows groups the user is member of are mapped to roles. The method IsInRole is overloaded to accept a security identifier, a role string, or an enumeration value of the WindowsBuiltInRole enumeration. The sample code verifies whether the user belongs to the built-in roles User and Administrator (code file WindowsPrincipal/Program.cs):

```
public static WindowsPrincipal ShowPrincipal(WindowsIdentity identity)
{
    Console.WriteLine("Show principal information");
    WindowsPrincipal principal = new WindowsPrincipal(identity);
    if (principal == null)
    {
        Console.WriteLine("not a Windows Principal");
        return null;
    }
    Console.WriteLine($"Users? {principal.IsInRole(WindowsBuiltInRole.User)}");
    Console.WriteLine(
        $"Administrators? {principal.IsInRole(WindowsBuiltInRole.Administrator)}");
    Console.WriteLine();
    return principal;
}
```

When I run the application, my account belongs to the role Users but not Administrator, and I get the following result:

- Show principal information
- Users: True
- Administrators? False

It is enormously beneficial to be able to easily access details about the current users and their roles. With this information, you can make decisions about what actions should be permitted or denied. The ability to make use of roles and Windows user groups provides the added benefit that administration can be handled using standard user administration tools, and you can usually avoid altering the code when user roles change.

All the principal classes derive from the base class ClaimsPrincipal. This way, it is possible to access claims from users with the Claims property of a principal object. The following section looks at claims.

### Using Claims

Claims offer a lot more flexibility compared to roles. A claim is a statement made about an identity from an authority. An authority such as the Active Directory or the Microsoft Live account authentication service makes claims about users—for example, the claim of the name of the user, claims about groups the user belongs to, or a claim about the age. Is the user already of age 21 or older and eligible for accessing specific resources?

The method ShowClaims accesses a collection of claims to write subject, issuer, claim type, and more options to the console (code file WindowsPrincipal/Program.cs):

```
public static void ShowClaims(IEnumerable<Claim> claims)
{
    Console.WriteLine("Claims");
    foreach (var claim in claims)
    {
        Console.WriteLine($"Subject: {(claim.Subject)}");
        Console.WriteLine($"Issuer: {claim.Issuer}");
        Console.WriteLine($"Type: {claim.Type}");
        Console.WriteLine($"Value: {claim.Value}");
        Console.WriteLine($"ValueType: {claim.ValueType}");
        Console.WriteLine($"Value: {claim.Value}");
        foreach (var prop in claim.Properties)
        {
            Console.WriteLine($"\t{prop.Key} {prop.Value}");
            Console.WriteLine();
        }
    }
}
```

Here is an extract of the claims from the Microsoft Live account, which provides information about the name, the primary ID, and the group identifiers:

- Claims
- Subject: System.Security.Principal.WindowsIdentity
- Issuer: AD AUTHORITY
