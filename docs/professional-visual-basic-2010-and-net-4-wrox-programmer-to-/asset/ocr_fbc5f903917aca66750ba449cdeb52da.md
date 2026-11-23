> A strong name is a combination of the name of a program, its version number, and its associated cryptographic key and digital signature files.

Identity permissions are granted by the runtime based on information received from the trusted host, or the operating system's loader. Therefore, they are permissions that you don't specifically request. Identity permissions provide additional information to be used by the runtime. The identity information can take the form of a trusted host's URL or can be supplied via a digital signature, the application directory, or the strong name of the assembly. Identity permissions are similar to code access permissions discussed in the preceding section. They derive from the same base class as the code access permissions.

# Role-Based Permissions

Role-based permissions are permissions granted based on the user and the role that code is being called with. Users are authenticated within the operating system platform and hold a Security Identifier (SID) that is associated within a security context. The SID is associated with one or more roles or group memberships that are established within a security context. .NET supports those users or roles associated within a security context and has support for generic and custom users and roles through the concept of principals.

A principal is an object that holds the current caller's credentials. This includes the identity of the user. Principals come in two types: Windows principals and non-Windows principals. Windows-based principal objects are objects that store the Windows SID information regarding the current user context associated with the code that is calling into the module role based permissions that are being used. Non-Windows principals are available to the current thread programmatically via a custom login methodology and which are made available to the current thread.

Role-based permissions are not set against objects within your environment like code access permissions. They are checked within the context of the current user and user's role. The concepts of principals and the PrincipalPermission class are used to establish and check permissions. If a programmer passes the user and role information during a call as captured from a custom login, then the PrincipalPermission class can be used to verify this information as well.

The PrincipalPermission class does not grant access to objects, but has methods that determine whether a caller has been given permissions according to the current permission object through the Demand method. If a security exception is generated, then the user does not have sufficient permission. As an example of how you might use these methods, the following code snippet captures the current Windows account information and displays it on the screen in a text box. It is included as part of the ProvB.Security project, which has the same basic structure as the ProVB_VS2010 project introduced in Chapter 1. Each element of the principal information could be used in a program to validate against, and thus restrict, code execution based on the values in the principal information. This example inserts an Imports System.Security.Principal line at the top of Form1.vb so you can directly reference identity and principal objects without full namespace qualifiers:

```
Imports System.Security.Principal
<PrincipalPermissionAttribute(SecurityAction.Demand, Name:="WSheldon", Role:="Users")> _
Private Sub DisplayPrincipalIdentity()
    ' The attribute above can be used to check security declaratively
    ' similar to how you would check using WPF or Silverlight.
    ' The code below uses Imperative commands to get security information.
    Dim objIdentity As WindowsIdentity = WindowsIdentity.GetCurrent()
    TextBox1.Text = "The current user's identity Name & Environment.NewLine
    TextBox1.Text &= "Is Guest: " & objIdentity.IsGuest & Environment.NewLine
    & Environment.NewLine
```