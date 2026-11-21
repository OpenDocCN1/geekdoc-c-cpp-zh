
## Using Array Arguments

Suppose you want to write a method to determine the minimum value in a set of values passed as parameters. One way is to use an array. For example, to find the smallest of several int values, you could write a static method named Min with a single parameter representing an array of int values:

```
class Util
{
    public static int Min(int[] paramList)
    {
        if (paramList == null || paramList.Length == 0)
            throw new ArgumentException("Util.Min: not enough arguments");
        int currentMin = paramList[0];
        foreach (int i in paramList)
        {
            if (i < currentMin)
                currentMin = i;
        }
        return currentMin;
    }
}
```

> Note The ArgumentException class is specifically designed to be thrown by a method if the arguments supplied do not meet the requirements of the method.

To use the Min method to find the minimum of two int values, you write this:

```
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Util.Min(array);
```

And to use the Min method to find the minimum of three int values, you write this:

```
int[] array = new int[3];
array[0] = first;
array[1] = second;
array[2] = third;
int min = Util.Min(array);
```

You can see that this solution avoids the need for a large number of overloads, but it does so at a price: you have to write additional code to populate the array that you pass in. However, you can get the compiler to write some of this code for you by using the params keyword to declare a params array.

## Declaring a params Array

You use the `params` keyword as an array parameter modifier. For example, here's `Min` again—this time with its array parameter declared as a `params` array:

```
class Util
{
    public static int Min(params int[] paramList)
    {
        // code exactly as before
    }
}
```

The effect of the `params` keyword on the `Min` method is that it allows you to call it by using any number of integer arguments. For example, to find the minimum of two integer values, you write this:

```
int min = Util.Min(first, second);
```

The compiler translates this call to code similar to this:

```
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Util.Min(array);
```

To find the minimum of three integer values, you write the code shown here, which is also converted by the compiler to the corresponding code that uses an array:

```
int min = Util.Min(first, second, third);
```

Both calls to `Min` (one call with two arguments and another with three arguments) resolve to the same `Min` method with the `params` keyword. And as you can probably guess, you can call this `Min` method with any number of `int` arguments. The compiler just counts the number of `int` arguments, creates an `int` array of that size, fills the array with the arguments, and then calls the method by passing the single array parameter.

> **Note** C and C++ programmers might recognize `params` as a type-safe equivalent of the `varargs` macros from the header file stdarg.h.

There are several points worth noting about `params` arrays:

- You can't use the `params` keyword on multidimensional arrays. The code in the following example will not compile:

```
// compile-time error
public static int Min(params int[,] table)
...
```

- You can't overload a method based solely on the `params` keyword. The `params` keyword doesn't form part of a method's signature, as shown in this example:

```
// compile-time error: duplicate declaration
public static int Min(int[] paramList)
...
public static int Min(params int[] paramList)
...
```

- You're not allowed to specify the `ref` or `out` modifier with `params` arrays, as shown in this example:

```
// compile-time errors
public static int Min(ref params int[] paramList)
...
public static int Min(out params int[] paramList)
...
```

- A `params` array must be the last parameter. (This means that you can have only one `params` array per method.) Consider this example:

```
// compile-time error
public static int Min(params int[] paramList, int i)
...
```

- A non-`params` method always takes priority over a `params` method. This means that if you want to, you can still create an overloaded version of a method for the common cases. For example:

```
public static int Min(int leftHandSide, int rightHandSide)
...
public static int Min(params int[] paramList)
...
```

The first version of the `Min` method is used when called using two `int` arguments. The second version is used if any other number of `int` arguments is supplied. This includes the case where the method is called with no arguments.

Adding the non-`params` array method might not be a useful optimization technique because the compiler won't have to create and populate so many arrays.

- The compiler detects and rejects any potentially ambiguous overloads. For example, the following two `Min` methods are ambiguous; it's not clear which one should be called if you pass two `int` arguments:

```
// compile-time error
public static int Min(params int[] paramList)
...
public static int Min(int, params int[] paramList)
...
```

## Using params object[]

A parameter array of type int is very useful because it enables you to pass any number of int arguments in a method call. However, what if not only the number of arguments varies but also the argument type? C# has a way to solve this problem, too. The technique is based on the facts that object is the root of all classes and that the compiler can generate code that converts value types (things that aren't classes) to objects by using boxing, as described in Chapter 8, "Understanding Values and References." You can use a parameters array of type object to declare a method that accepts any number of object arguments, allowing the arguments passed in to be of any type. Look at this example:

```
class Black
{
    public static void Hole(params object[] paramList)
}
...
```

I've called this method Black.Hole, because no argument can escape from it:

- You can pass the method no arguments at all, in which case the compiler will pass an object array whose length is 0:

```
Black.Hole();
// converted to Black.Hole(new object[0]);
```

Tip It's perfectly safe to attempt to iterate through a zero-length array by using a foreach statement.

- You can call the Black.Hole method by passing null as the argument. An array is a reference type, so you're allowed to initialize an array with null:

```
Black.Hole(null);
```

- You can pass the Black.Hole method an actual array. In other words, you can manually create the array normally created by the compiler:

```
object[] array = new object[2];
array[0] = "forty two";
array[1] = 42;
Black.Hole(array);
```

- You can pass the Black.Hole method any other arguments of different types, and these arguments will automatically be wrapped inside an object array:

```
Black.Hole("forty two", 42);
//converted to Black.Hole(new object[]{"forty two", 42});
```

## The Console.WriteLine Method

The Console class contains many overloads for the WriteLine method. One of these overloads looks like this:

```
public static void WriteLine(string format, params object[] arg);
```

This overload enables the WriteLine method to support a format string argument that contains placeholders, each of which can be replaced at run time with a variable of any type.

Here's an example of a call to this method:

```
Console.WriteLine("Forename:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}", fname, mi, lname, age);
```

The compiler resolves this call into the following:

```
Console.WriteLine("Forename:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}", new object[4]{fname, mi, lname, age});
```

## Using a params Array

In the following exercise, you will implement and test a static method named Util.Sum. The purpose of this method is to calculate the sum of a variable number of int arguments passed to it, returning the result as an int. You will do this by writing Util.Sum to take a params int[] parameter. You will implement two checks on the params parameter to ensure that the Util.Sum method is completely robust. You will then call the Util.Sum method with a variety of different arguments to test it.

## Write a params array method

- 1. Start Microsoft Visual Studio 2010 if it is not already running.
- 2. Open the ParamsArray project, located in the \Microsoft Press\Visual CSharp Step By Step(Chapter 11)\ParamArrays folder in your Documents folder.
- 3. Display the Util.cs file in the Code and Text Editor window. The Util.cs file contains an empty class named Util in the ParamsArray namespace.
- 4. Add a public static method named Sum to the Util class.

The Sum method returns an int and accepts a params array of int values. The Sum method should look like this:

```
public static int Sum(params int[] paramList)
{
}
```

The first step in implementing the Sum method is to check the paramList parameter. Apart from containing a valid set of integers, it can also be null or it can be an array of zero length. In both of these cases, it is difficult to calculate the sum, so the best option is to throw an ArgumentException. (You could argue that the sum of the integers in a zero-length array is 0, but we will treat this situation as an exception in this example.)
