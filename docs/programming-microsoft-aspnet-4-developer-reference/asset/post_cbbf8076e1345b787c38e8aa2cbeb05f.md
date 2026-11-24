
## The <trust> Section

By default, ASP.NET applications run unrestricted and are allowed to do whatever their account is allowed to do. The actual security restrictions that sometimes apply to ASP.NET applications (for example, the inability to write files) are not a sign of partial trust, but more simply the effect of the underprivileged account under which ASP.NET applications normally run.

By tweaking the <trust> section in the root web.config file, you can configure code access security permissions for a Web application and decide whether it has to run fully or partially trusted:

```
<trust level="Medium" originUrl="" />
```

Table 19-2 describes the levels of trust available.

| Level | Description |
| :--- | :--- |
| Full | Applications run fully trusted and can execute arbitrary native code in the process context in which they run. This is the default setting. |
| High | Code can use most permissions that support partial trust. This level is appropriate for applications you want to run with least privilege to mitigate risks. |
| Medium | Code can read and write its own application directories and can interact with databases. |
| Low | Code can read its own application resources but can’t interact with resources located outside of its application space. |
| Minimal | Code can’t interact with any protected resources. Appropriate for nonprofessional hosting sites that simply intend to support generic HTML code and highly isolated business logic. |

Admittedly, restricting the set of things an application can do might be painful at first. However, in the long run (read, if you don’t just give up and deliver the application), it produces better and safer code.

> Note The <trust> section supports an attribute named originUrl. The attribute is a sort of matcher. If you set it, the specified URL is granted the permission to access an HTTP resource using either a Socket or WebRequest class. The permission class involved with this is WebPermission. Of course, the Web permission is granted only if the specified <trust> level supports that. Medium and higher trust levels do.

## ASP.NET Permissions

Let's review in more detail the permission granted to ASP.NET applications when the various trust levels are applied. Key ASP.NET permissions for each trust level are outlined in Table 19-3.

## TABLE 19-3 Main Permissions in ASP.NET Trust Levels

| | High | Medium | Low | Minimal |
|---|---|---|---|---|
| FileIO | Unrestricted | Read/Write to application's space | Read | None |
| IsolatedStorage | Unrestricted | ByUser | ByUser (maximum of 1 MB) | None |
| Printing | DefaultPrinting | Same as High | None | None |
| Security | Assertion, Execution, ControlThread, ControlPrincipal | Same as High | Execution | Execution |
| SqlClient | Unrestricted | Unrestricted (no blank password allowed) | None | None |
| Registry | Unrestricted | None | None | None |
| Environment | Unrestricted | None | None | None |
| Reflection | ReflectionEmit | None | None | None |
| Socket | Unrestricted | None | None | None |
| Web | Unrestricted | Connect to origin host, if configured | Same as Medium | None |

More detailed information about the permissions actually granted to the default trust levels are available in the security configuration files for each level. The name of the file for each level is stored in the <trustLevel> section.

In the end, full-trust applications run unrestricted. High-trust applications have read/write permission for all the files in their application space. However, the physical access to files is still ruled by the NTFS access control list on the resource. High-trust applications have unrestricted access to Microsoft SQL Server but not, for example, to OLE DB classes. (The OleDbPermission and other managed provider permissions are denied to all but fully trusted applications.) Reflection calls are denied, with the exception of those directed at classes in the System.Reflection.Emit namespace.

Medium applications have unrestricted access to SQL Server, but only as long as they don't use blank passwords for accounts. The WebPermission is granted to both medium-trust and low-trust applications, but it requires that the URL be configured in the <trust> section through the originUrl attribute. Low-trust applications have read-only permission for files in their application directories. Isolated storage is still permitted but limited to a 1-MB quota.

A rule of thumb is that Medium trust should be fine for most ASP.NET applications and applying it shouldn’t cause significant headaches, provided that you don’t need to access legacy Component Object Model (COM) objects or databases exposed via OLE DB providers. However, there are a few common situations in which adapting an application to Medium trust requires some configuration work. A popular example is setting NHibernate to work in a Medium-trust environment. (See http://blog.yeticode.co.uk/2010/03/running-nhibernate-in-medium-trust for details.)

## Granting Privileges Beyond the Trust Level

What if one of the tasks to perform requires privileges that the trust level doesn’t grant? There are two basic approaches. The simplest approach is to customize the policy file for the trust level and add any permissions you need. The solution is easy to implement and doesn’t require code changes. It does require administrator rights to edit the security policy files. From a pure security perspective, it is not a great solution because you’re just adding to the whole application the permissions you need for a particular method of a particular page or assembly.

The second approach requires a bit of refactoring but leads to better and safer code. The idea is to sandbox the server-side code and make it delegate to external components (for example, serviced components or command-line programs) the execution of any tasks that exceed the application’s permission set. Obviously, the external component will be configured to have all required permissions.

> Note Code sandboxing is the only option you have if your partially trusted ASP.NET application is trying to make calls into an assembly that doesn’t include the AllowPartiallyTrustedCallers attribute. For more information on programming for medium trust, check out the contents at the following URL: http://msdn2.microsoft.com/en-us/library/ms998341.aspx. In spite of the title, which refers to ASP.NET 2, the content is still up to date.

## ASP.NET Authentication Methods

Depending on the type of the requested resource, IIS might or might not be able to handle the request itself. If the resource needs the involvement of ASP.NET (for example, it is an .aspx file), IIS hands the request over to ASP.NET along with the security token of the authenticated, or anonymous, user. What happens next depends on the ASP.NET configuration.

Originally, ASP.NET supported three types of authentication methods: Windows, Passport, and Forms. A fourth possibility, None, meaning that ASP.NET does not even attempt to perform its own authentication and completely relies on the authentication already carried out by IIS. In this case, anonymous users can connect and resources are accessed using the default ASP.NET account. In ASP.NET 4, Passport authentication is marked as obsolete. It is largely replaced by OAuth. In particular, you can use your Windows Live ID with OAuth.

You choose the ASP.NET authentication mechanism using the <authentication> section in the root web.config file. Child subdirectories inherit the authentication mode chosen for the application. By default, the authentication mode is set to Windows. Let's briefly examine Windows authentication and reserve wider coverage for the most commonly used authentication method—Forms authentication.

### Windows Authentication

When using Windows authentication, ASP.NET works in conjunction with IIS. The real authentication is performed by IIS, which uses one of its authentication methods: Basic or Integrated Windows. When IIS has authenticated the user, it passes the security token on to ASP.NET. When in Windows authentication mode, ASP.NET does not perform any further authentication steps and limits its use of the IIS token to authorizing access to the resources.

Typically, you use the Windows authentication method in intranet scenarios when the users of your application have Windows accounts that can be authenticated only by the Web server. Let's assume that you configured the Web server to work with the Integrated Windows authentication mode and that you disabled anonymous access. The ASP.NET application works in Windows authentication mode. What happens when a user connects to the application? First, IIS authenticates the user (popping up a dialog box if the account of the local user doesn't match any accounts on the Web server or in the trusted domain) and then hands the security token over to ASP.NET.

### Using ACLs to Authorize Access

In most cases, Windows authentication is used in conjunction with file authorization—via the FileAuthorizationModule HTTP module. User-specific pages in the Web application can be protected from unauthorized access by using access control lists (ACLs) on the file. When ASP.NET is about to access a resource, the FileAuthorizationModule HTTP module is called into action. File authorization performs an ACL check on ASP.NET files using the caller's identity. For example, it will be sure that the user Joe will never be able to access an .aspx page whose ACL doesn't include an entry for him.

Note, though, that file authorization does not require impersonation at the ASP.NET level and, more importantly, it works regardless of whether the impersonation flag is turned on. Once you've set an appropriately configured ACL on an ASP.NET resource, you're pretty much done. Nobody will be able to access the resource without permission.
