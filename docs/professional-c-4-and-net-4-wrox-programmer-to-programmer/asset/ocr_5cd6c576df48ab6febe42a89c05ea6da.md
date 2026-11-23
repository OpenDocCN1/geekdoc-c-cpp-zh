With C# it is possible to overload and use methods with just the parameter modifier, but it's not good programming practice.

```
```csharp
// C#
ParameterPassing obj = new ParameterPassing();
int a = 1;
obj.ChangeVal(ref a);
Console.WriteLine(a); // writes 3
```
```

```
```cpp
// C++/CLI
ParameterPassing obj;
int a = 1;
obj.ChangeVal(a);
Console.WriteLine(a); // writes 3
```
```

```
```vb
' Visual Basic
Dim obj as new ParameterPassing()
Dim i as Integer = 1
obj.ChangeVal(i)
Console.WriteLine(i) // writes 3
```
```

> C# also defines the out keyword when a parameter is just returned from a method.
> This option is not available from C++/CLI and Visual Basic. As long as the caller and
> callee are in the same application domain, there's really no difference between out and
> ref behind the scenes, and you can use a method declared with the C# out parameter
> modifier from Visual Basic and C++/CLI in the same way as ref parameter modifiers.
> If the method is used across application domains or processes, the attribute [out] can be used with Visual Basic and C++/CLI.

# Constructors

With both C# and C++/CLI, the constructor has the same name as the class. Visual Basic uses a procedure named New. The this and Me keywords are used to access a member of this instance. When invoking another constructor within a constructor, a member initialization is required with C#. With C++/CLI and Visual Basic, it is possible to invoke the constructor as a method.

F# looks a little bit different. One constructor is defined with the type declaration. The constructor with the Person gets two string parameters. Other constructors are defined with the new keyword. new() defines a constructor without parameters. With the Person class, the constructor is invoked with two parameters:

```
```csharp
// C#
public class Person
{
    public Person()
    : this("unknown", "unknown") { }
    public Person(string firstName, string lastName)
    {
        this.firstName = firstName;
        this.lastName = lastName;
    }
    private string firstName;
    private string lastName;
}
```
```