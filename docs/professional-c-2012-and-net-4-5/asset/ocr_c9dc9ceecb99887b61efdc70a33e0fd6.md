# Optional Arguments

Parameters can also be optional. You must supply a default value for optional parameters, which must be the last ones defined. For example, the following method declaration would be incorrect:

```
void TestMethod(int optionalNumber = 10, int notOptionalNumber)
{
    System.Console.Write(optionalNumber + notOptionalNumber);
}
```

For this method to work, the optionalNumber parameter would have to be defined last.

# Method Overloading

C# supports method overloading—several versions of the method that have different signatures (that is, the same name but a different number of parameters and/or different parameter data types). To overload methods, simply declare the methods with the same name but different numbers or types of parameters:

```
class ResultDisplayer
{
    void DisplayResult(string result)
    {
        // implementation
    }

    void DisplayResult(int result)
    {
        // implementation
    }
}
```

If optional parameters won't work for you, then you need to use method overloading to achieve the same effect:

```
class MyClass
{
    int DoSomething(int x) // want 2nd parameter with default value 10
    {
        DoSomething(x, 10);
    }

    int DoSomething(int x, int y)
    {
        // implementation
    }
}
```

As in any language, method overloading carries with it the potential for subtle runtime bugs if the wrong overload is called. Chapter 4 discusses how to code defensively against these problems. For now, you should know that C# does place some minimum restrictions on the parameters of overloaded methods:

+   - It is not sufficient for two methods to differ only in their return type.
+   - It is not sufficient for two methods to differ only by virtue of a parameter having been declared as ref or out.

# Properties

The idea of a property is that it is a method or a pair of methods dressed to look like a field. A good example of this is the Height property of a Windows form. Suppose that you have the following code:

```
// mainForm is of type System.Windows.Forms
mainForm.Height = 400;
```