Note You can retrieve the hidden source code of the profile class (and other internal files) in the Temporary ASP.NET Files folder. The profile class is in particular located in a file named according to the pattern App_Code.xxx.N.cs, where xxx is a system-generated hash code and N is a 0-based index. Note that the path of the Temporary ASP.NET Files folder is different if you're using IIS or the embedded Visual Studio Web server. If you're using IIS, the path is %\Windows%\Microsoft.NET\Framework\v4.0.30319\Temporary ASP.NET Files Otherwise, the path is C:\Users\...\AppData\Local\Temp\Temporary ASP.NET Files You can programmatically find out the real path being used by reading the value of the following expression: HttpRuntime.CodegenDir You can do that by placing a breakpoint somewhere in the page startup code and evaluating the expression in a Visual Studio QuickWatch window.

# Using Collection Types

In the previous example, we worked with single, scalar values. However, the personalization engine fully supports more advanced scenarios, such as using collections or custom types. Let's tackle collections first. The following code demonstrates a Locations property that is a collection of strings:

```
<properties>
  <add name="Locations"
    type="System.Collections.Specialized.StringCollection" />
</properties>
```

Nonscalar values such as collections and arrays must be serialized to fit in a data storage medium. The serializeAs attribute simply specifies how. As mentioned, acceptable values are String, Xml, Binary, and ProviderSpecific. If the serializeAs attribute is not present in the <properties> definition, the String type is assumed. A collection is normally serialized as XML or in a binary format.

# Using Custom Types

You can use a custom type with the ASP.NET personalization layer as long as you mark it as a serializable type. You simply author a class and compile it down to an assembly. The name of the assembly is added to the type information for the profile property:

```
<properties>
  <add name="ShoppingCart"
    type="My.Namespace.DataContainer, MyAssembly"
    serializeAs="Binary" />
</properties>
```