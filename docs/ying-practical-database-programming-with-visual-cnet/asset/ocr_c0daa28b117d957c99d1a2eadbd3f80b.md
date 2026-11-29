```
public static class Conversion
{
    // declare the class method ConvertToLower to extension method.
    public static string ConvertToLower(this string input)
    {
        return input.ToLower();
    }
}
```

Figure 4.70 Declare the class method ConvertToLower to extension method.

```
public static class Main()
{
    // declare an anonymous type variable.
    faculty = new { faculty_id = "978880", faculty_name = "Ying Bai" };
    Console.WriteLine("faculty information {0}, {1}", faculty.faculty_id + " " + faculty.faculty_name);
}
```

Figure 4.71 Declare an anonymous type variable.

ConvertToLower() an extension method, add the keyword this to the first argument of that method, as shown in Figure 4.70.

Now the class method ConvertToLower() has been converted to an extension method and can be accessed by any instance of the class Conversion.

The extension methods have the following important properties:

+   1. The extension method will work as an instance method of any object with the same type as the extension method’s first argument’s data type.
+   2. The extension methods can only be declared in static classes.
+   3. Both the class and the extension method are prefixed by the keyword static.

Refer to Figure 4.70. The extension method ConvertToLower() has a data type of string since the first argument’s type is string. This method is declared in a static class Conversion, and both class and this method are prefixed by the keyword static.

# 4.9.3 Implicitly Typed Local Variables

In LINQ query, there’s another language feature known as implicitly typed local variables (or var for short) that instructs the compiler to infer the type of a local becomes. As you know, with the addition of anonymous types to C#, a new problem becomes a main concern, which is that if a variable is being instantiated that is an unnamed type, as in an anonymous type, what type variable would you assign it to? LINQ queries belong to strongly typed queries with two popular types: IEnumerable<T> and IQueryable<T>, as we discussed at the beginning of this chapter. Figure 4.71 shows an example of this kind of variable with an anonymous type.

A compiling error will be encountered when this piece of code is compiled since the data type of the variable faculty is not indicated. In C# 3.0 language enhancement for