# .NET Namespaces

+   Microsoft.CSharp.RuntimeBinder
+   System
+   System.Reflection

# Invoking a Member with the Reflection API

Next, the Reflection API is used to invoke the method Add of the Calculator instance. First, the calculator instance is retrieved with the helper method GetCalculator. If you would like to add a reference to the CalculatorLib, you could use new Calculator to create an instance. But here’s not that easy.

Invoking the method using reflection has the advantage that the type does not need to be available at compile time. You could add it at a later time just by copying the library in the specified directory. To invoke the member using reflection, the Type object of the instance is retrieved using GetType—a method of the base class Object. With the help of the extension method GetMethod, a MethodInfo object for the method Add is accessed. The MethodInfo defines the Invoke method to call the method using any number of parameters. The first parameter of the Invoke method needs the instance of the type where the member is invoked. The second parameter is of type object[] to pass all the parameters needed by the invocation. You’re passing the values of the x and y variables here (code file DynamicSamples/ClientApp/Program.cs):

```
private static void UsingReflection()
{
    double x = 3;
    double y = 4;
    object calc = GetCalculator();
    object result = calc.GetMethod("Add")
        .Invoke(calc, new object[] { x, y });
    Console.WriteLine($"the result of {x} and {y} is {result}");
}
```

When you run the program, the calculator is invoked, and this result is written to the console:

The result of 3 and 4 is 7

This is quite some work to do for calling a member dynamically. The next section looks at how easy it is to use the dynamic keyword.

# Invoking a Member with the Dynamic Type

Using reflection with the dynamic keyword, the object that is returned from the GetCalculator method is assigned to a variable of a dynamic type. The GetCalculator method itself is not changed, it still returns an object. The result is returned to a variable that is of type dynamic. With this, the Add method is invoked, and two double values are passed to it (code file DynamicSamples/ClientApp/Program.cs):

```
private static void ReflectionNew()
{
    double x = 3;
    double y = 4;
    dynamic calc = GetCalculator();
    double result = calc.Add(x, y);
    Console.WriteLine($"the result of {x} and {y} is {result}");
}
```

The syntax is really simple; it looks like calling a method with strongly typed access. However, there’s no IntelliSense within Visual Studio because you can immediately see coding this from the Visual Studio editor, so it’s easy to make typos.