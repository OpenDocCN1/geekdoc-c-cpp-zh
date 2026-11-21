# Programming with Attributes

Sometimes you need to provide metadata about the capabilities of your code. This metadata is meant to tell other code that is inspecting your code (through reflection) specific things about what the code might do. This includes information for the .NET runtime, such as how you want it compiled. There are many attributes available in the .NET Framework. You can also create your own, custom attributes to be applied to your code. In this case, you can write code to examine the metadata about your own application.

Declarative attributes can be applied to classes, properties, methods, parameters, and other elements inside your code. You can apply a single attribute or multiple attributes to an application. Some attributes also might take parameters to indicate additional information to the attribute code.

Note that by convention, all attributes end with the word `Attribute` in their names, such as `SerializableAttribute`. You typically leave the word `attribute` off your declaration, however, because it is not required.

In C#, attributes are placed on code using square brackets (`[]`). For example, you can use the `ConditionalAttribute` to indicate to the compiler which code should be compiled based on environment variables or command-line options. You would apply this attribute to your code as shown.

# C#

![](bbox=[0.11, 0.445, 0.39, 0.46])

```
[System.Diagnostics.Conditional("DEBUG")]
public void EmployeeCalculationsTestMethod()
{
    //code that compiles in the debug version of the
    assembly
}
```

In Visual Basic, you decorate your code elements with an attribute by putting the attribute in angle brackets (`<>`) in front of the code element, as follows.

# VB

![](bbox=[0.11, 0.63, 0.39, 0.645])

```
<Conditional("DEBUG")> Public Sub
EmployeeCalculationsTestMethod()
    'code that compiles in the debug version of the
    assembly
End Sub
```

# Exception Handling

A lot of programming time is spent eliminating exceptions from our code. However, you can't always eliminate all scenarios that might cause an exception. In these cases, you need a way to anticipate the exception and then, if possible, handle the exception in your code. There is where the `Try...Catch...Finally` construct comes into play.

You put a `Try` statement around a block of code you expect might cause an exception. You typically do so if you intend to handle the error. If you are not intending to handle the error, you can let the error bubble up to the calling code. Of course, you need to have an outer-error handler (or manager) inside