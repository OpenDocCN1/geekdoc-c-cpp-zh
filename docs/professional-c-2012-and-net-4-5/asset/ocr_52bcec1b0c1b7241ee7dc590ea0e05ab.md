users need to be authenticated, and then they need to be authorized to verify that they are allowed to use the requested resources.

What about data that is stored or sent across the network? Is it possible for someone to access this data, for example, by using a network sniffer? Encryption of data is important in this regard. Some technologies, such as Windows Communication Foundation (WCF) provide encryption capabilities by simple configuration, so you can see what’s done behind the scenes.

Yet another aspect is the application itself. If the application is hosted by a web provider, how is the application restricted from doing harm to the server?

This chapter explores the features available in .NET to help you manage security, demonstrating how .NET protects you from malicious code, how to administer security policies, and how to access the security subsystem programmatically.

# # AUTHENTICATION AND AUTHORIZATION

Two fundamental pillars of security are authentication and authorization. Authentication is the process of identifying the user, and authorization occurs afterward to verify that the identified user is allowed to access a specific resource.

# ## Identity and Principal

You can identify the user running the application by using an identity. The WindowsIdentity class represents a Windows user. If you don’t identify the user with a Windows account, you can use other classes that implement the interface IIdentity. With this interface you have access to the name of the user, information about whether the user is authenticated, and the authentication type.

A principal is an object that contains the identity of the user and the roles to which the user belongs. The interface IPrincipal defines the property Identity, which returns an IIdentity object, and the method IsInRole with which you can verify that the user is a member of a specific role. A role is a collection of users who have the same security permissions, and it is the unit of administration for users. Roles can be Windows groups or just a collection of strings that you define.

The principal classes available with .NET are WindowsPrincipal, GenericPrincipal, and RolePrincipal. Beginning with .NET 4.5, these principal types derive from the base class ClaimsPrincipal. You can also create a custom principal class that implements the interface IPrincipal or derives from ClaimsPrincipal.

The following example creates a console application that provides access to the principal in an application that, in turn, enables you to access the underlying Windows account. You need to import the System.Security.Principal and System.Security.Claims namespaces. First, you must specify that .NET should automatically hook up the principal with the underlying Windows account. This must be done because .NET, by default, only populates the principal with a generic principal. You can do it like this (code file WindowsPrincipal/Program.cs):

```
using System;
using System.Security.Claims;
using System.Security.Principal;

namespace Wrox.ProCSharp.Security
{
    class Program
    {
        static void Main()
        {
            AppDomain.CurrentDomain.SetPrincipalPolicy(
                PrincipalPolicy.WindowsPrincipal);
```