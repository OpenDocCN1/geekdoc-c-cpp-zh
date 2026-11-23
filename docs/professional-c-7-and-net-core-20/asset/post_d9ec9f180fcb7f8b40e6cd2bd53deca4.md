
System.IO.FileSystem.AccessControl

# Namespaces

- System.
- System.IO
- System.Security.AccessControl
- System.Security.Principal

![](img/f39ef1cbdb002552be11a83e02969baf_803_0.png)

> WARNING Access control APIs are available only on Windows, not on Linux or Mac. System.IO.FileSystem APIs are part of the resource management on Windows.

The FileStream class defines the GetAccessControl method, which returns a FileSecurity object. FileSecurity is the .NET class that represents a security descriptor for files. FileSecurity derives from the base classes ObjectSecurity, CommonObjectSecurity, NativeObjectSecurity, and FileSystemSecurity. Other classes that represent a security descriptor are CryptoKeySecurity, EventWaitHandleSecurity, MutexSecurity, RegistrySecurity, SemaphoreSecurity, PipeSecurity, and ActiveDirectorySecurity. All these objects can be secured using an ACL. In general, the corresponding .NET class defines the method GetAccessControl to return the corresponding security class; for example, the Mutex.GetAccessControl method returns a MutexSecurity, and the PipeStream.GetAccessControl method returns a PipeSecurity.

The FileSecurity class defines methods to read and change the DACL and SACL. The method GetAccessRules reads the DACL in the form of the class AuthorizationRuleCollection. To access the SACL, you can use the method GetAuditRules.

With the method GetAccessRules, you can specify whether inherited access rules, and not only access rules directly defined with the object, should be used. The last parameter defines the type of the security identifier that should be returned. This type must derive from the base class IdentityReference. Possible types are NTAccount and SecurityIdentifier. Both these classes represent users or groups; the NTAccount class finds the security object by its name and the SecurityIdentifier class finds the security object by a unique security identifier.

The returned AuthorizationRuleCollection contains AuthorizationRule objects. The AuthorizationRule is the .NET representation of an ACE. In the following example, a file is accessed, so the AuthorizationRule class can be cast to a FileSystemAccessRule. With ACEs of other resources, different .NET representations exist, such as MutexAccessRule and PipeAccessRule. With the FileSystemAccessRule class, the properties AccessControlType, FileSystemRights, and IdentityReference return information about the ACE (code file FileAccessControl/Program.cs).

```csharp
class Program
{
    static void Main(string[] args)
    {
        string filename = null;
        if (args.Length == 0) return;
        filename = args[0];
        using (FileStream stream = File.Open(filename, FileMode.Open))
        {
            FileSystemSecurity accessControl = stream.GetAccessControl();
            AuthorizationRuleCollection rules =
                accessControl.GetAccessRules(true, true,
                    typeof(NTAccount));
            foreach (AuthorizationRule rule in rules)
            {
                var fileRule = rule as FileSystemAccessRule;
                Console.WriteLine("Access type: {0}",
                    (fileRule.AccessControlType));
                Console.WriteLine("Rights: {0}",
                    (fileRule.FileSystemRights));
                Console.WriteLine("Identity: {0}",
                    (fileRule.IdentityReference.Value));
                Console.WriteLine();
            }
        }
    }
}
```

By running the application and passing a filename, you can see the ACL for the file. The following output lists full control to Administrators and System, modification rights to authenticated users, and read and execute rights to all users belonging to the group Users:

Access type: Allow
Rights: FullControl
Identity: BUILTIN\Administrators
Access type: Allow
Rights: FullControl
Identity: NT AUTHORITY\SYSTEM
Access type: Allow
Rights: ReadAndExecute
Identity: BUILTIN\Administrators
Access type: Allow
Rights: FullControl
Identity: Everyone

Setting access rights is very similar to reading access rights. To set access rights, several resource classes that can be secured offer the SetAccessControl and ModifyAccessControl methods. The following code modifies the ACL of a file by invoking the SetAccessControl method from the File class. To this method a FileSecurity object is passed. The FileSecurity object is filled with FileSystemAccessRule objects. The access rules listed here deny write access to the Sales group, give read access to the Everyone group, and give full control to the Developers group:

> NOTE This program runs on your system only if the Windows groups Sales and Developers are defined. You can change the program to use groups that are available in your environment.

```csharp
private void WriteAcl(string filename)
{
    var salesIdentity = new NTAccount("Sales");
    var developersIdentity = new NTAccount("Developers");
    var everyoneIdentity = new WindowsIdentity("everyone");
    var everyone = new FileSystemAccessRule(everyoneIdentity,
        FileSystemRights.Write, AccessControlType.Deny);
    var everyoneRead = new FileSystemAccessRule(everyoneIdentity,
        FileSystemRights.Read, AccessControlType.Allow);
    var developersAce = new FileSystemAccessRule(developersIdentity,
        FileSystemRights.FullControl, AccessControlType.Allow);
    var salesAce = new FileSystemAccessRule(salesIdentity,
        FileSystemRights.Read, AccessControlType.Allow);
    securityDescriptor.SetAccessRule(everyone);
    securityDescriptor.SetAccessRule(developersAce);
    securityDescriptor.SetAccessRule(salesAce);
    File.SetAccessControl(filename, securityDescriptor);
}
```

> NOTE You can verify the access rules by opening the Properties window and selecting a file in Windows Explorer. Select the Security tab to see the ACL.

# WEB SECURITY

Web applications have some specific security issues you need to be aware of with applications that allow user input. User input cannot be trusted. Verifying input data on the client using JavaScript or built-in HTML5 features is only for the convenience of the user. Errors can be shown without making an extra network request to the server. However, the client cannot be trusted. HTTP requests can be intercepted, and the user (a hacker) can make different requests that bypass the HTML5 and JavaScript validation.

This section looks at common issues with web applications, and what you need to be aware of avoiding the issues.

> NOTE This section makes use of ASP.NET Core and ASP.NET MVC. Read Chapter 30 and Chapter 31, “ASP.NET Core MVC” for more information on these technologies.

# Encoding

Never trust user input. Writing user information to a database and using this information to display on a website can be the cause of a typical hack. For example, a community website was showing the latest five new users on the home page. One of the new users managed to add a script to the username, and the script did a redirect to a malicious website. Because the user information was shown for every user coming to this site, every user was redirected.

Let’s have a look at how easy it is to simulate and to avoid such a behavior with the next example. In the following code snippet, the /echo URL is mapped to an answer that returns the input from the user assigned to the x parameter that sends the response using context.Response.WriteAsync (code file ASPNETCoreMVC.Security/Startup.cs):

```csharp
app.Map("/echo", app =>
{
    app.Run(async context =>
    {
        string data = context.Request.Query["x"];
        await context.Response.WriteAsync(data);
    });
});
```

Now passing the request
http://localhost:24897/echo?x=I'm a nice user

The string I'm a nice user is returned to the browser. This is not that bad, but users can't play differently. For example, users can input HTML code such as this:
http://localhost:24897/echo?x=<h1>this wanted?</h1>

The result shows the input string is formatted with the HTML <h1> tag. Users can do more bad things by entering JavaScript code:
localhost:24897/echo?x=<script>alert("this is bad")</script>

In most browsers, a pop-up window where the user entered text shows up. In case you try this with Google Chrome, there's a separate measure to avoid this issue. This browser shows an error page, This page isn't working with additional information ERR_BLOCKED_BY_XSS_AUDITOR.

If you try to avoid this issue by checking for <script> elements with the input and not return a thing in that case, you'll likely fail. Instead of using the <script> element, users can also use Unicode numbers for the angle brackets with the same result. Instead, let's encode the user input to not let it be interpreted by the browser.

You can use the HtmlEncoder class from the namespace System.Text.Encodings.Web to encode user input:

```csharp
app.Map("/echoenc", app1 =>
{
    app1.Run(async context =>
    {
        string data = context.Request.Query["x"];
        await context.Response.WriteAsync(HtmlEncoder.Default.Encode(data));
    });
});
```

When you use HtmlEncoder class, the user can enter <h1> elements with the input http://localhost:24897/echoenc?x=<h1>this gets converted</h1>. As a result, <h1>this gets converted</h1> is shown in the browser. The character is encoded to &lt;, and thus displayed as text. The complete encoded string is:
&lt;h1&gt;this gets converted&lt;/h1&gt;

Similarly, the script element is converted and doesn't run as script in the browser.

> NOTE You can use the HtmlEncoder class to allow specific inputs to go through—for example, you might allow the user to add <b> elements. You can create an encoder with accepted inputs using the HtmlEncoder.Create method. Nowadays a preferred method is to allow the user to make some formatting by using Markdown and converting Markdown to HTML. You can read my blog article about Markdown at https://csharp.christiannagel.com/2016/07/03/markdown/.

The sample code has so far made use of ASP.NET Core functionality. When you directly return a string from an ASP.NET Core MVC controller or inside a view, encoding happens by default. You need to make extra investment to not encode the result here.

Just returning a string with an ASP.NET Core controller results in an encoded string (code file ASPNETCoreMVCSecurity/Controllers/HomeController.cs):

```csharp
public string Echo(string x) => x;
```
