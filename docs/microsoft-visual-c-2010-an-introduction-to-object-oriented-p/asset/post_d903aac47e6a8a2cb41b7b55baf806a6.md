
```
using System;
public class ParameterDemo2
{
    public static void Main()
    {
        int quantity = 4;
        Console.WriteLine("In Main quantity is {0}", quantity);
        DisplayReferenceParameter(ref quantity); // notice use of ref
        Console.WriteLine("In Main quantity is {0}", quantity);
    }
    public static void DisplayReferenceParameter(ref int number)
    {
        // notice use of ref
        number = 888;
        Console.WriteLine("In DisplayReferenceParameter(), number is {0}", number);
    }
}
```

Figure 8-3 Program calling method with a reference parameter

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_342_0.png)

Figure 8-4 Output of ParameterDemo2 program

In the header for the DisplayReferenceParameter() method, it makes no difference whether you use the same name as the Main() method's passed variable (quantity) or some other name, such as number. In either case, the passed and received variables occupy the same memory location—the address of one is the address of the other.

When you use a reference parameter, any passed variable must have an assigned value. Using an output parameter is convenient when the passed variable does not have a value yet. For example, the program in Figure 8-5 uses InputMethod() to obtain values for two parameters. The arguments that are sent in the shaded statement get their values from the method, so it makes sense to provide them with no values going in. Instead, they acquire values in the method and retain the values coming out. Figure 8-6 shows a typical execution of the program.

```
using System;
public class InputMethodDemo
{
    public static void Main()
    {
        int first, second;
        InputMethod(out first, out second); // notice use of out
        Console.WriteLine("After InputMethod first is {0}", first);
        Console.WriteLine("and second is {0}", second);
    }

    public static void InputMethod(out int one, out int two)
    // notice use of out
    {
        string s1, s2;
        Console.Write("Enter first integer ");
        s1 = Console.ReadLine();
        Console.Write("Enter second integer ");
        s2 = Console.ReadLine();
        one = Convert.ToInt32(s1);
        two = Convert.ToInt32(s2);
    }
}
```

Figure 8-5 InputMethodDemo program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_343_0.png)

Figure 8-6 Output of InputMethodDemo program

In summary, when you need a method to alter a single value, you have two options:

- You can send an argument to a method that accepts a value parameter, alter the local version of the variable within the method, return the altered value, and assign the return value to the original variable back in the calling method.
- You can send an argument to a method that accepts a reference or output parameter and alter the value at the original memory location within the method.

A major advantage to using reference or output parameters exists when you want a method to change multiple variables. A method can have only a single return type and can return only one value at most. By using reference or output parameters to a method, you can change multiple values.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_344_0.png)

However, a major disadvantage to using reference and output parameters is that they allow multiple methods to have access to the same data, weakening the “black box” paradigm that is so important to object-oriented methodology. You should never use ref or out parameters to avoid having to return a value, but you should understand them so you can use them if required.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_344_1.png)

## Using Parameter Arrays

When you do not know how many arguments of the same data type you might eventually send to a method, you can declare a parameter array—a local array declared within the method header by using the keyword params. Such a method accepts any number of arguments that are all the same type.

For example, a method with the following header accepts an array of strings:

```
public static void DisplayStrings(params string[] people)
```

In the call to this method, you can use one, two, or any other number of strings as actual parameters; within the method, they will be treated as an array. Figure 8-7 shows a program that calls DisplayStrings() three times—once with one string argument, once with three string arguments, and once with an array of strings. In each case, the method works correctly, treating the passed strings as an array and displaying them appropriately. Figure 8-8 shows the output.

```
using System;
public class ParamsDemo
{
    public static void Main()
    {
        string[] names = {"Mark", "Paulette", "Carol", "James"};
        DisplayStrings("Ginger");
        DisplayStrings("George", "Maria", "Thomas");
        DisplayStrings(names);
    }
    public static void DisplayStrings(params string[] people)
    {
        foreach(string person in people)
        Console.Write("{0} ", person);
        Console.WriteLine("\n--------------------");
    }
}
```

Figure 8-7 ParamsDemo program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_345_0.png)

Figure 8-8 Output of ParamsDemo program

You could create an even more flexible method by using a method header such as Display(params Object[] things). Then the passed parameters could be any type—strings, integers, other classes, and so on. The method could be implemented as follows:

```
public static void Display(params Object[] things)
{
    foreach(Object obj in things)
        Console.Write("{0} ", obj);
    Console.WriteLine("\n---------------------------");
}
```

All data types are Objects; you will learn more about the Object class in the chapters Using Classes and Objects and Introduction to Inheritance.

When a method header uses the params keyword, the following two restrictions apply:

- Only one params keyword is permitted in a method declaration.
- If a method declares multiple parameters, the params-qualified parameter must be the last one in the list.

## Understanding Parameter Types

- Both reference and output parameters represent memory addresses that are passed to a method, allowing the method to alter the original variables.
- When you declare a reference parameter in a method header, the parameter must not have been assigned a value.
- When you use an output parameter, it need not contain an original, assigned value when the method is called, but it must receive a value before the method ends.

The false statement is #2. When you declare a reference parameter in a method header, the parameter must not have been assigned a value.

## Overloading Methods

Overloading involves using one term to indicate diverse meanings. When you use the English language, you frequently overload words. When you say “open the door,” “open your eyes,” and “open a computer file,” you describe three very different actions that use different methods and produce different results. However, anyone who speaks English fluently has no trouble comprehending your meaning because the verb “open” is understood in the context of the noun that follows it.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_346_0.png)

Some C# operators are overloaded. For example, a + between two values indicates addition, but a single + to the left of a value means the value is positive. The + sign has different meanings based on the arguments used with it. In the chapter Using Classes and Objects, you will learn how to overload operators to make them mean what you want with your own classes.

When you overload a C# method, you write multiple methods with a shared name but different parameter lists. A method’s name and parameter list constitute the method’s signature.

The compiler understands which method to use based on the arguments you use in a method call. For example, suppose you create a method to display a string surrounded by a border. The method receives a string and uses the string Length property to determine how many asterisks to use to construct a border around the string. Figure 8-9 shows a program that contains the method.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_346_1.png)

Recall that arrays and strings both automatically have a Length property.
