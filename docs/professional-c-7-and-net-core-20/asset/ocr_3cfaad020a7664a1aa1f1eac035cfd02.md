Next, you use the type.GetTypeInfo().GetCustomAttributes() method to determine whether this class has any LastModifiedAttribute instances attached to it. If so, you add their details to the output text, using a helper method, WriteAttributeInfo.

Finally, you use the DeclaredMembers property of the TypeInfo type to iterate through all the member methods of this data type, and then do the same with each method as you did for the class—check whether it has any LastModifiedAttribute instances attached to it; if so, you display them using WriteAttributeInfo.

The next bit of code shows the WriteAttributeInfo method, which is responsible for determining what text to display for a given LastModifiedAttribute instance. Note that this method is passed an Attribute reference, so it needs to cast this to a LastModifiedAttribute reference first. After it has done that, it uses the properties that you originally defined for this attribute to retrieve its parameters. It confirms that the date of the attribute is sufficiently recent before actually adding it to the text for display (code file LookupWhatNew/Program.cs):

```
private static void WriteAttributeInfo(Attribute attribute)
{
    if (attribute is LastModifiedAttribute lastModifiedAttribute)
    {
        AddToOutput($"\nModified: {{lastModifiedAttribute.DateModified:D}} + " +
            $"({{lastModifiedAttribute.Changes}})");
        if (lastModifiedAttribute.Issues != null)
        {
            AddToOutput($"\nOutstanding issues: {{lastModifiedAttribute.Issues}}");
        }
    }
}
```

Finally, here is the helper AddToOutput method:

```
static void AddToOutput(string text) =>
    outputText.Append($"[Environment.NewLine]{text}");
```

Running this code produces the results shown here:

```
What's New since Wednesday, February 1, 2017
Assembly: VectorClass, Version=2.1.0.0, Culture=neutral, PublicKeyToken=null
Defined Types:
class Vector
modified: Wednesday, July 19, 2017: updated for C# 7 and .NET Core 2
changes to methods of this class:
System.String ToString()
modified: Wednesday, July 19, 2017: changed ijk format from StringBuilder to format string
System.String ToString()
modified: Wednesday, July 19, 2017: changed ijk format from StringBuilder to format string
```

Note that when you list the types defined in the VectorClass assembly, you actually pick up two classes: Vector and the embedded VectorEnumerator class. In addition, note that because the backDate?to date of 1 Feb is hard-coded in this example, you actually pick up the attributes that are dated July 19 but not those dated earlier.

# USING DYNAMIC LANGUAGE EXTENSIONS FOR REFLECTION

Until now you’ve used reflection for reading metadata. You can also use reflection to create instances dynamically from types that aren’t known at compile time. The next sample shows creating an instance of the Calculator class without the compiler knowing of this type at compile time. The assembly CalculatorLib is loaded dynamically without adding a reference. During runtime, the Calculator object is instantiated, and a method is called. After you know how to use the Reflection API, you’ll do the same using the C# dynamic keyword. This keyword has been part of the C# language since version 4.