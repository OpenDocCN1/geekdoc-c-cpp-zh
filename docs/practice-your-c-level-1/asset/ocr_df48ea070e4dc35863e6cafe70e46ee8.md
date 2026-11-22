```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            ushort i = 250; ushort j = 300;
            int z = i * j;
            Console.WriteLine("The value is: {0}", z);
            Console.ReadKey();
        }
    }
}
```

Note: The result here could be stored successfully in a different type (int in this case) without any negative impact because the target type for the result is an int and as previously stated, in C#, computations done with respect to a short or an int result in an int.

# Constants.

80. What is a constant (const) in C#?

A constant is a variable with a hardcoded and immutable value. For example, in the class Math, there are the constants PI and E.

You define constants inside their respective classes as follows:

```
class <class name>
{
    <access level> const <field type> <field name> = <value>;
}
```

In the class Math for example, the constants PI and E are declared as:

```
class Math
{
    public const double PI = 3.14159265358979323846; // See the use of the keyword const
    public const double E = 2.71828182845904523534;
}
```

Note: Note that constants are relative to a given class. Therefore, you access PI in the class Math as Math.PI in your code.

81. Write a program to print out the value of the built-in mathematical constant PI. Hint: Math.PI

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Math.PI);
            Console.ReadKey();
        }
    }
}
```

82. Write a program to print out the value of the built-in mathematical constant e.

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Math.E);
            Console.ReadKey();
        }
    }
}
```