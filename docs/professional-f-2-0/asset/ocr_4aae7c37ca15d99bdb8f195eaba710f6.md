```
open System.Reflection

[<assembly:AssemblyVersion("1.0.0.0")>]
[<assembly:AssemblyCopyright("c) 2010 Neward & Associates")>]
do
()
```

Note that to “attach” the attribute to something not at a type or function level, the F# compiler requires all assembly-level attributes to be attached to a do block declared at the top-level of the file. In general, it’s most often going to be easiest to put these attributes into the same file that contains the program’s entry point, if one is specified.

These attributes (AssemblyFileVersion, AssemblyDescription, AssemblyTitle, AssemblyCopyright, AssemblyTrademark, AssemblyCompany, AssemblyKeyFile, and so on) are described in more detail in the MSDN documentation in the System.Reflection namespace — aside from the F# syntax, they are exactly identical to examples described in C# or Visual Basic.

# ## DefaultMember

This attribute, when used on a type, indicates the default member for that type, which is often used in other .NET languages as a shorthand way of accessing an indexer property.

# ## Serializable, NonSerialized

The Serializable attribute is used to mark a type as being eligible for serialization, a process by which an object instance can be reduced to a stream of bytes, then brought back into existence from that same stream of bytes, and contains the same field data as it contained at the time of serialization. The NotSerializable attribute is used to mark a field as being exempt from this serialization process in a Serializable-marked type.

For more details on Serializable and NotSerialized, see the MSDN documentation and the namespace System.Runtime.Serialization.

# ## AutoOpen

This is an F#-only attribute applicable at the assembly level. When used, it takes a string as a parameter, indicating a namespace or module name. When this assembly is referenced, the namespace or module specified in this attribute is automatically opened, as if the F# programmer had typed open <namespace> in the script or source file referencing the assembly.

It has no meaning outside of F#.

# ## Other Attributes

The .NET BCL is chock-full of other attributes used in a variety of tech-specific settings, such as the custom attributes used in Windows Communication Foundation (WCF) code to indicate communication bindings for services and clients. Use of these attributes follows the same patterns as the previous attributes, and deeper coverage of those attributes accompanies the appropriate text in Part IV, “Applications.”