
This style is called dynamic programming. Programmers can now use the “Dynamic” keyword (the new static Type) for creating typed objects or placeholders. These dynamic type objects bypass compile-time type checking. That’s why the types of these placeholders are unknown until runtime. In .NET Framework 4.0 architecture, DLR is built on top of common language runtime (CLR) to support the dynamism of dynamic programming languages like Python and Ruby.

## How to Use Dynamic

First, we have to show you some code snippet from a dynamic type declaration. You have got to declare a variable whose static Type is dynamic. As discussed above, the dynamic is typed objects or placeholders (like var in Visual Basic) that indicate to the compiler that object type will be resolved dynamically.

```csharp
dynamic objdynamic = "Dynamic Programming Sample";
dynamic objstring = objdynamic;
dynamic objint = 1;
dynamic objlist = new List<int> { 1, 2, 3 };
```

In the above example, the Type of “objstring” object will be System.String at runtime. You can also give a return value of any method to dynamic objects. The following code snippet illustrates:

```csharp
static void Main(string[] args)
{
    dynamic objdynamic = GetDynamicObject();
}
public static int GetDynamicObject()
{
    int i = 3;
    int j = 4;
    return i + j;
}
```

2 CodeGuru staff (2010), Dynamic programming using C# 4.0 and Microsoft visual studio, Codeguru

Now let us show you few examples of RuntimeBindingException that can happen while working with a dynamic static type.

```csharp
dynamic dynnullvalue = null;
dynamic objtype = dynnullvalue.GetType();
```

The above code will work in compile time but will throw an exception in runtime as the second statement makes headway to access the Type of null reference. Dynamic objects can't perform object binding on a null reference.

```csharp
dynamic objdynamic = "Dynamic Programming Sample";
int i = objdynamic;
```

The above code will give an implicit conversion error in runtime (string can't be converted to integer). Dynamic will also give runtime exceptions for nonexisting property or method. The following code snippet is going to throw RuntimeBindingException for the same reason.

```csharp
dynamic objdynamic = "Dynamic Programming Sample";
int i = objdynamic.IntValue; // Property doesn't exist
int j = objdynamic.GetIntValue(); // Method doesn't exist
```

Now let us illustrate to you a working example of the dynamic keyword. For creating the sample C# programming console application, I have used Microsoft Visual Studio 2010 Ultimate Edition with .NET Framework 4.0. First, I have created a currency conversion class with 1 method named ConvertCurrency(). This ConvertCurrency() method converts source currency to destination currency type using a conversion factor. The following is a code snippet of the CurrencyConvert class.

```csharp
public class CurrencyConversionService : ICurrencyConversionService
{
    public double ConvertCurrency(string fromCurrency, string toCurrency, double amount)
    {
        if (fromCurrency.Length <= 0 || toCurrency.Length <= 0)
            return 0;
        if (amount <= 0)
            return 0;
        switch (fromCurrency)
        {
            case "INR":
                if (toCurrency.Trim().ToString() == "USD")
                    return amount * 0.0214938;
                if (toCurrency.Trim().ToString() == "EUR")
                    return amount * 0.0175683;
                if (toCurrency.Trim().ToString() == "GBP")
                    return amount * 0.0145759;
                break;
            case "USD":
                if (toCurrency.Trim().ToString() == "INR")
                    return amount * 45.67;
                if (toCurrency.Trim().ToString() == "EUR")
                    return amount * 0.817748;
                if (toCurrency.Trim().ToString() == "GBP")
                    return amount * 0.678214;
                break;
            case "GBP":
                if (toCurrency.Trim().ToString() == "INR")
                    return amount * 68.5929;
                if (toCurrency.Trim().ToString() == "EUR")
                    return amount * 1.20610;
                if (toCurrency.Trim().ToString() == "USD")
                    return amount * 1.47431;
                break;
            default:
                return 0;
        }
        return 0;
    }
}
```

Next, we write the main() method to show how both static CurrencyConvert class and dynamic objects work. You will get an identical converted value for both cases if you are passing the same input parameters. The main() method code example is shown below:

```csharp
class Program
{
    static void Main(string[] args)
    {
        CurrencyConvert objConverter = GetConverter();

        Console.WriteLine(
            objConverter.ConvertCurrency("USD",
            "INR", 50));

        Console.Read();

        // Dynamic

        dynamic dyobjConverter = GetConverter();

        Console.WriteLine(dyobjConverter.ConvertCurrency("USD", "INR", 50));

        Console.ReadLine();
    }

    public static CurrencyConvert GetConverter()
    {
        CurrencyConvert objConverter = new CurrencyConvert();

        return objConverter;
    }
}
```

## Dynamic and Overloading of Methods

In overloaded methods, the runtime determines which functions must be called based on the data type of the input argument. We developed a calculator class with two overloaded versions of the add function to show the runtime resolution of dynamic objects. The following is a sample of code from my calculator class.

```csharp
class Calculator
{
    public double Add(int i, double j)
    {
        return i + j;
    }

    public double Add(int i, int j)
    {
        return System.Convert.ToDouble(i + j);
    }
}
```

Next, we have written the following code section in the main() method to call the add methods dynamically.

```csharp
static void Main(string[] args)
{
    Calculator objcal = new Calculator();
    dynamic myDynamic = GetIntValue();
    dynamic myDynamic1 = GetDoubleValue();
    Console.WriteLine(objcal.Add(myDynamic,
    myDynamic1));
    Console.ReadLine();
    dynamic myDynamic2 = GetIntValue();
    dynamic myDynamic3 = GetIntValue();

    Console.WriteLine(objcal.Add(
    myDynamic2, myDynamic3));
    Console.ReadLine();
}

public static int GetIntValue()
{
    return 10;
}

public static double GetDoubleValue()
{
    return 10.25;
}
```

The first time objcal.Add(myDynamic, myDynamic1) method invocation. Because the dynamic input parameter types are integer and double, the Add(int i, double j) overloaded method of the calculator class is called. Similarly, objcal invokes the Add function for the second time. Add(myDynamic2, myDynamic3), an overloaded method of the calculator class for the matching input parameters data type, is called by the Add(int i, int j) expression.

## Conclusion

Developers may now make interop calls using dynamics. You may also use dynamic to call the COM object's function. The dynamic keyword can be used to replace the sophisticated reflection code you've previously written, but it comes with certain drawbacks. We can't invoke extension methods or anonymous functions, for example.

## UNDERSTANDING REFLECTION

Reflection is when managed code able to read its metadata to figure out assemblies. It allows code to inspect other code within the same assembly. Java's static typing system isn't designed to support the "doSomething" method if the object does not conform to a known interface. But with Reflection, your code can view the object and figure out if it has the "doSomething" method. In addition, you can call it if required.

With Reflection in C#, you can dynamically make an instance of a type and stitch that Type to an existing object. Moreover, you can get the Type from a current object and access its properties. Whenever you use attributes in your code, Reflection provides you access as it gives objects of Type that describe modules, types, and assemblies.

### Defining Reflection in C#

To get an idea about Reflection, there are a few basics you should know about modules, types, and members:

- Assemblies include modules.
- Modules include types.
- Types include members.

You have to use Reflection when you need to check the contents of an assembly as you can get all members of the object by typing "." before an object when viewing your Visual Studio editor IntelliSense.

A program mirrors itself when it extracts metadata from its assemblies, then uses it to modify its behavior or
