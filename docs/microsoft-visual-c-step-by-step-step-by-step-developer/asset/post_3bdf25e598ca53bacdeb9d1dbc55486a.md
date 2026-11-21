
currentMin = i;
}
// At the end of the loop, currentMin holds the value of the smallest
// item in the list of parameters, so return this value.
return currentMin;
}

> Note The ArgumentException class is specifically designed to be thrown by a method if the arguments supplied do not meet the requirements of the method.

To use the Min method to find the minimum of two int variables named first and second, you can write this:

```
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Utils.Min(array);
```

And to use the Min method to find the minimum of three int variables (named first, second, and third), you can write this:

```
int[] array = new int[3];
array[0] = first;
array[1] = second;
array[2] = third;
int min = Utils.Min(array);
```

You can see that this solution avoids the need for a large number of overloads, but it does so at a price: you must write additional code to populate the array that you pass in. You can, of course, use an anonymous array if you prefer, like this:

```
int min = Utils.Min(new int[] {first, second, third});
```

However, the point is that you still need to create and populate an array, and the syntax can get a little confusing. The solution is to get the compiler to write some of this code for you by using a params array as the parameter to the Min method.

## Declaring a params array

Using a params array, you can pass a variable number of arguments to a method. You indicate a params array by using the params keyword as an array parameter modifier when you define the method parameters. For example, here’s Min again—this time with its array parameter declared as a params array:

```
class Utils
{
    public static int Min(params int[] paramList)
    {
        // code exactly as before
    }
}
```

The effect of the params keyword on the Min method is that it enables you to call the method by using any number of integer arguments without worrying about creating an array. For example, to find the minimum of two integer values, you can simply write this:

```
int min = Utils.Min(first, second);
```

The compiler translates this call into code similar to this:

```
int[] array = new int[2];
array[0] = first;
array[1] = second;
int min = Utils.Min(array);
```

To find the minimum of three integer values, you write the code shown here, which is also converted by the compiler to the corresponding code that uses an array:

```
int min = Utils.Min(first, second, third);
```

Both calls to Min (one call with two arguments and the other with three arguments) resolve to the same Min method with the params keyword. And, as you can probably guess, you can call this Min method with any number of int arguments. The compiler just counts the number of int arguments, creates an int array of that size, fills the array with the arguments, and then calls the method by passing the single array parameter.

> **Note** If you're a C or C++ programmer, you might recognize params as a type-safe equivalent of the varargs macros from the stdarg.h header file. Java also has a varargs facility that operates similarly.

There are several points worth noting about params arrays:

- You can't use the params keyword with multidimensional arrays. For example, the code in the following example will not compile:

```
// compile-time error
public static int Min(params int[,] table)
...
```

- You can't overload a method based solely on the params keyword. The params keyword does not form part of a method's signature, as shown in this example. Here, the compiler would not be able to distinguish between these methods in code that calls them:

```
// compile-time error: duplicate declaration
public static int Min(int[] paramList)
...
public static int Min(params int[] paramList)
...
```

- You're not allowed to specify the ref or out modifier with params arrays, as shown in this example:

```
// compile-time errors
public static int Min(ref params int[] paramList)
public static int Min(out params int[] paramList)
...
```

- A params array must be the last parameter. (This means you can have only one params array per method.) Consider this example:

```
// compile-time error
public static int Min(params int[] paramList, int i)
...
```

- A non-params method always takes priority over a params method. This means you can still create an overloaded version of a method for the common cases, such as in the following example:

```
public static int Min(int leftHandSide, int rightHandSide)
...
public static int Min(params int[] paramList)
...
```

The first version of the Min method is used when it's called using two int arguments. The second version is used if any other number of int arguments is supplied. This includes the case in which the method is called with no arguments. Adding the non-params array method might be a useful optimization technique because the compiler won't have to create and populate so many arrays.

## Using params object[]

A parameter array of type int is very useful. With it, you can pass any number of int arguments in a method call. However, what if not only the number of arguments varies, but also the argument type? C# has a way to solve this problem, too. The technique is based on the facts that object is the root of all classes and that the compiler can generate code that converts value types (things that aren't classes) to objects by using boxing, as described in Chapter 8, “Understanding values and references.”

You can use a parameters array of type object to declare a method that accepts any number of object arguments, allowing the arguments passed in to be of any type. Look at this example:

```
class Black
{
public static void Hole(params object[] paramList)
...
}
```

I call this method Black.Hole because no argument can escape from it:

- You can pass the method no arguments at all, in which case the compiler will pass an object array whose length is 0:

  Black.Hole(); // converted to Black.Hole(new object[0]);

- You can call the Black.Hole method by passing null as the argument. An array is a reference type, so you're allowed to initialize an array with null:

  Black.Hole(null);

- You can pass the Black.Hole method an actual array. In other words, you can manually create the array normally generated by the compiler:

  object[] array = new object[2];
  array[0] = "forty two";
  array[1] = 42;
  Black.Hole(array);

- You can pass the Black.Hole method arguments of different types, and these arguments will automatically be wrapped inside an object array:

  Black.Hole("forty two", 42);
  //converted to Black.Hole(new object[]{"forty two", 42});

## The Console.WriteLine method

The Console class contains many overloads for the WriteLine method. One of these overloads looks like this:

```
public static void WriteLine(string format, params object[] arg);
```

Although string interpolation has very nearly made this version of the WriteLine method redundant, this overload was frequently used in previous editions of the C# language. This overload enables the WriteLine method to support a format string argument that contains numeric placeholders, each of which can be replaced at runtime with a variable of any type that is specified as a list of parameters (placeholder {i} is replaced with the ith variable in the list that follows).

Here's an example of a call to this method (the variables fname and lname are strings, mi is a char, and age is an int):

```
Console.WriteLine("First name:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}",
fname, mi, lname, age);
```

The compiler resolves this call to the following:

```
Console.WriteLine("First name:{0}, Middle Initial:{1}, Last name:{2}, Age:{3}",
new object[]{fname, mi, lname, age});
```

## Using a params array

In the following exercise, you'll implement and test a static method named Sum. The purpose of this method is to calculate the sum of a variable number of int arguments passed to it, returning the result as an int. You'll do this by writing Sum to take a params int[] parameter. You'll implement two checks on the params parameter to ensure that the Sum method is completely robust. You will then call the Sum method with a variety of different arguments to test it.

### To write a params array method

- 1. Start Microsoft Visual Studio 2022, if it is not already running.

- 2. Open the **ParamsArray** solution, which is located in the **\\Microsoft Press\\VCSBS\\Chapter 11\\ ParamsArray** folder in your **Documents** folder.

The ParamsArray project contains the Program class in the Program.cs file, including the doWork method framework you've seen in previous chapters. You'll implement the Sum method as a static method of another class called Utils (short for utility), which you'll add to the project.

- 3. In Solution Explorer, right-click the ParamsArray project in the ParamsArray solution, point to **Add**, and then select **Class**.

- 4. In the **Add New Item ParamsArray** dialog, in the middle pane, select the **Class** template. In the **Name** box, type **Utils.cs**, and then select **Add**.

The Utils.cs file is created and added to the project. It contains an empty class named Utils in the ParamsArray namespace.

- 5. Add a public static method named **Sum** to the **Utils** class. This method should return an **int** and accept a params array of int values named **paramList**. It should look like this:

```
public static int Sum(params int[] paramList)
{
}
```

The first step in implementing the Sum method is to check the paramList parameter. This parameter can contain a valid set of integers, can be null, or can be an array of zero length. In the latter two cases, it's difficult to calculate the sum, so the best option is to throw an ArgumentException exception. (You could argue that the sum of the integers in a zero-length array is 0, but you'll treat this situation as an exception in this example.)

- 6. Add the following code shown in bold to **Sum**. This code throws an **ArgumentException** exception if **paramList** is **null**. The **Sum** method should now look like this:

```
public static int Sum(params int[] paramList)
{
    if (paramList == null)
    {
        throw new ArgumentException("Utils.Sum: null parameter list");
    }
}
```
