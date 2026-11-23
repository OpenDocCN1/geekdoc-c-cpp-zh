
```csharp
internal class WhatsNewChecker
{
    private static readonly StringBuilder outputText = new StringBuilder(1000);
    private static DateTime backDateTo = new DateTime(2010, 2, 1);

    static void Main()
    {
        Assembly theAssembly = Assembly.Load("VectorClass");
        Attribute supportsAttribute =
            Attribute.GetCustomAttribute(
                theAssembly, typeof(SupportsWhatsNewAttribute));
        string name = theAssembly.FullName;
        AddToMessage("*Assembly: " + name);

        if (supportsAttribute == null)
        {
            AddToMessage(
                "This assembly does not support WhatsNew attributes");
            return;
        }
        else
        {
            AddToMessage("Defined Types:");
        }

        Type[] types = theAssembly.GetTypes();
        foreach (Type definedType in types)
            DisplayTypeInfo(definedType);

        MessageBox.Show(outputText.ToString(),
            "What's New since " + backDateTo.ToLongDateString());
        Console.ReadLine();
    }
}
```

The Main method first loads the VectorClass assembly, and then verifies that it is marked with the SupportsWhatsNew attribute. You know VectorClass has the SupportsWhatsNew attribute applied to it because you have only recently compiled it, but this is a check that would be worth making if users were given a choice of which assembly they wanted to check.

Assuming that all is well, you use the Assembly.GetTypes method to get an array of all the types defined in this assembly, and then loop through them. For each one, you call a method, DisplayTypeInfo, which adds the relevant text, including details regarding any instances of LastModifiedAttribute, to the outputText field. Finally, you show the message box with the complete text. The DisplayTypeInfo method looks like this:

```csharp
private static void DisplayTypeInfo(Type type)
{
    // make sure we only pick out classes
    if (!type.IsClass)
    {
        return;
    }

    AddToMessage("\nclass " + type.Name);
    Attribute[] attribs = Attribute.GetCustomAttributes(type);
    if (attribs.Length == 0)
    {
        AddToMessage("No changes to this class\n");
    }
    else
    {
        foreach (Attribute attrib in attribs)
        {
            WriteAttributeInfo(attrib);
        }
    }

    MethodInfo[] methods = type.GetMethods();
    AddToMessage("Changes to METHODS of this class:\n");
    foreach (MethodInfo nextMethod in methods)
    {
        object[] attrib2 =
            nextMethod.GetCustomAttributes(
                typeof(LastModifiedAttribute), false);
        if (attrib2 != null)
        {
            AddToMessage(
                nextMethod.ReturnType + " " + nextMethod.Name + "()");
            foreach (Attribute nextAttrib in attrib2)
            {
                WriteAttributeInfo(nextAttrib);
            }
        }
    }
}
```

Notice that the first thing you do in this method is check whether the Type reference you have been passed actually represents a class. Because, to keep things simple, you have specified that the LastModified attribute can be applied only to classes and member methods, you would be wasting time by doing any processing if the item is not a class (it could be a class, delegate, or enum).

Next, you use the Attribute.GetCustomAttributes method to determine whether this class has any LastModifiedAttribute instances attached to it. If so, you add their details to the output text, using a helper method, WriteAttributeInfo.

Finally, you use the Type.GetMethods method to iterate through all the member methods of this data type, and then do the same with each method as you did for the class—check whether it has any LastModifiedAttribute instances attached to it; if so, you display them using WriteAttributeInfo.

The next bit of code shows the WriteAttributeInfo method, which is responsible for determining what text to display for a given LastModifiedAttribute instance. Note that this method is passed an Attribute reference, so it needs to cast this to a LastModifiedAttribute reference first. After it has done that, it uses the properties that you originally defined for this attribute to retrieve its parameters. It confirms that the date of the attribute is sufficiently recent before actually adding it to the text for display:

```csharp
private static void WriteAttributeInfo(Attribute attrib)
{
    LastModifiedAttribute lastModifiedAttrib =
        attrib as LastModifiedAttribute;

    if (lastModifiedAttrib == null)
        return;

    // check that date is in range
    DateTime modifiedDate = lastModifiedAttrib.DateModified;
    if (modifiedDate < backDateTo)
    {
        return;
    }
    AddToMessage(" MODIFIED: " +
        modifiedDate.ToLongDateString() + " :");
    AddToMessage(" * " + lastModifiedAttrib.Changes);
    if (lastModifiedAttrib.Issues != null)
    {
        AddToMessage(" Outstanding issues: " +
        lastModifiedAttrib.Issues);
    }
}
```

Finally, here is the helper AddToMessage method:

```csharp
static void AddToMessage(string message)
{
    outputText.Append("\n" + message);
}
```

Running this code produces the results shown in Figure 15-2.

Note that when you list the types defined in the VectorClass assembly, you actually pick up two classes: Vector and the embedded Vector.Enumerator class. In addition, note that because the backDateTo date of 1 Feb is hard-coded into the code, you will pick up only attributes that are dated 14 Feb (when you added the collection support) but not those dated 10 Feb (when you added the IFormattable interface).

## SUMMARY

No chapter can cover the entire topic of reflection, an extensive subject worthy of a book of its own. Instead, this chapter illustrated the Type and Assembly classes, which are the primary entry points through which you can access the extensive capabilities provided by reflection.

In addition, this chapter demonstrated a specific aspect of reflection you are likely to use more often than any other—the inspection of custom attributes. You learned how to define and apply your own custom attributes, and how to retrieve information about custom attributes at runtime.

![](img/9fdff676649c44eb6299d9627f96c2c3_452_0.png)

## FIGURE 15-2

## Errors and Exceptions

## WHAT'S IN THIS CHAPTER?

- Looking at the exception classes
- Using try...catch...finally to capture exceptions
- Creating user-defined exceptions
- Retrieving caller information

## WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter are found at http://www.wrox.com/remtitlecgi?isbn=1118131425 on the Download Code tab. The code for this chapter is divided into the following major examples:

- Simple Exceptions
- Solicit Cold Call
- Caller Information

## INTRODUCTION

Errors happen, and they are not always caused by the person who coded the application. Sometimes your application will generate an error because of an action that was initiated by the end user of the application, or it might be simply due to the environmental context in which your code is running. In any case, you should anticipate errors occurring in your applications and code accordingly.

The .NET Framework has enhanced the ways in which you deal with errors. C#'s mechanism for handling error conditions enables you to provide custom handling for each type of error condition, as well as to separate the code that identifies errors from the code that handles them.

No matter how good your coding is, your programs should be capable of handling any possible errors that may occur. For example, in the middle of some complex processing of your code, you may discover that it doesn't have permission to read a file, or while it is sending network requests, the network may go down. In such exceptional situations, it is not enough for a method to simply return an appropriate error code — there might be 15 or 20 nested method calls, so what you really want the program to do is jump back up through all those calls to exit the task completely and take
