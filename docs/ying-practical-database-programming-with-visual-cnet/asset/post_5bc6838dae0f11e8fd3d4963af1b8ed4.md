
where x on the left side of the lambda operator is the input parameter and the y on the right side of the lambda operator is the output parameter. The data type of both the input and the output parameters should be explicitly indicated by the delegate. Therefore the lambda expressions are closely related to delegate. This lambda expression can be read as input x and output y. The syntax of this kind of simple lambda expressions can be written as:

```
(param1, param2, ... paramN) => output
```

A parenthesis should be used to cover all input parameters.

For more complicated lambda expressions, a statement block should be adopted. An example of this kind of syntax is shown below:

```
(x, y) => { if (x > y) return x; else return y; }
```

Note that the data type of both the input and the output parameters must be identical with those types defined in the delegate. For example, in the previous sample expression x => y, if the input x is defined as a string, and the output is defined as an integer by the delegate, the output must be converted to an integer type by using the following lambda expression:

```
x => y.Length
```

where Length is a method to convert the input from a string to an integer.

Another example of using lambda expressions to perform LINQ query is:

```
IEnumerable<Faculty> faculty =
EnumerableExtensions.Where(faculties, f => f.faculty_name ==
"Ying Bai");
```

Here the SQO method Where() is used as a filter in this query. The input is an object with a type of faculties, and the output is a string variable. The compiler is able to infer that "f" refers to a faculty because the first parameter of the Where() method is IEnumerable<Faculty>, such that T must, in fact, be Faculty. Using this knowledge, the compiler also verifies that Faculty has a faculty_name member. Finally, there is no return keyword specified. In the syntactic form, the return member is omitted but this is merely syntactic convenience. The result of the expression is still considered to be the return value.

Lambda expressions also support a more verbose syntax that allows you to specify the types explicitly, as well as execute multiple statements. An example of this kind of syntax is:

```
return EnumerableExtensions.Where(faculties, (Faculty f) =>
{string id = faculty_id; return f.faculty_id = id;});
```

Here the EnumerableExtensions class is used to allow us to access and use the static method Where() since all SQO methods are static methods defined in either Enumerable or Queryable classes. As you know, a static method is defined as a class method and can be accessed and used by each class in which that method is defined. Is that possible for us to access a static method from an instance of that class? Generally, this will be considered as a stupid question since that is impossible. Is there any way to make it possible? The answer is maybe. To get that question answered correctly, let’s go to the next topic.

## 4.9.2 Extension Methods

Regularly, static methods can only be accessed and used by classes in which those static methods are defined. For example, all SQO methods, as we discussed in Sections 4.1.3 and 4.1.4, are static methods defined in either Enumerable or Queryable classes and can be accessed by those classes directly. But those static methods cannot be accessed by any instance of those classes. Let’s use an example to make this story clear.

Figure 4.68 shows a piece of code that defines both class and instance methods.

In this example, the method ConvertToUpper() is an instance method and ConvertToLower() is a class method. To call these methods, different calling strategy must be utilized. To call and execute the instance method ConvertToUpper(), one must first create a new instance of the class Conversion, and then call that method. To call and execute the class method ConvertToLower(), one can directly call it with the class name prefixed in front of that method. Figure 4.69 shows a piece of code to call these two methods.

In some situations, the query would become very complicated if one wants to call those static methods from any instance of those classes. To solve this complex issue, extension methods are developed to simplify the query structures and syntax.

To declare an extension method from existing static method, just add the keyword this to the first argument of that static method. For example, to make the class method

```
public static class Conversion
{
    public string ConvertToUpper(string input)
    {
        return input.ToUpper();
    }
    public static string ConvertToLower(string input)
    {
        return input.ToLower();
    }
}
```

Figure 4.68 Example of defining class and instance method.

```
// call instance method ConvertToUpper.
// first create a new instance of the class Conversion
Conversion conv = new Conversion();
string instResult = conv.ConvertToUpper("conversion");
// call class method ConvertToLower
string classResult = Conversion.ConvertToLower("CONVERSION");
```

Figure 4.69 Example of calling class and instance method.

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

- 1. The extension method will work as an instance method of any object with the same type as the extension method’s first argument’s data type.
- 2. The extension methods can only be declared in static classes.
- 3. Both the class and the extension method are prefixed by the keyword static.

Refer to Figure 4.70. The extension method ConvertToLower() has a data type of string since the first argument’s type is string. This method is declared in a static class Conversion, and both class and this method are prefixed by the keyword static.

## 4.9.3 Implicitly Typed Local Variables

In LINQ query, there’s another language feature known as implicitly typed local variables (or var for short) that instructs the compiler to infer the type of a local becomes. As you know, with the addition of anonymous types to C#, a new problem becomes a main concern, which is that if a variable is being instantiated that is an unnamed type, as in an anonymous type, what type variable would you assign it to? LINQ queries belong to strongly typed queries with two popular types: IEnumerable<T> and IQueryable<T>, as we discussed at the beginning of this chapter. Figure 4.71 shows an example of this kind of variable with an anonymous type.

A compiling error will be encountered when this piece of code is compiled since the data type of the variable faculty is not indicated. In C# 3.0 language enhancement for

```csharp
public static class Main()
{
    // declare an anonymous type variable.
    var faculty = new { faculty_id = "878880", faculty_name = "Ying Bai" };
    Console.WriteLine("Faculty information {0}, {1}", faculty.faculty_id + ", " + faculty.faculty_name);
}
```

Figure 4.72 Declare an anonymous type variable using implicitly typed local variable.

```csharp
Faculty faculty = new Faculty();
faculty.faculty_id = "878880";
faculty.faculty_name = "Ying Bai";
faculty.office = "MTC-211";
faculty.title = "Associate Professor";
```

Figure 4.73 Example of using the object initializer.

LINQ, a new terminology, implicitly typed local variable var, is developed to solve this kind of anonymous type problem. Refer to Figure 4.72, where the code written in Figure 4.71 is rewritten.

This time there would be no error if you compile this piece of code since the keyword var informs the compiler to implicitly infer the variable type from the variable’s initializer. In this example, the initializer for this implicitly typed variable faculty is a string collection. This means that all implicitly typed local variables are statically type checked at the compile time, therefore an initializer is required to allow the compiler to implicitly infer the type from it.

The implicitly typed local variables mean that those variables are just local within a method, for example, the faculty is valid only inside the main() method in the previous example. It is impossible for them to escape the boundaries of a method, property, indexer, or other block because the type cannot be explicitly stated, and var is not legal for fields or parameter types.

Another important terminology applied in C# 3.0 language enhancement for LINQ is the object initializers. Object initializers basically allow the assignment of multiple properties or fields in a single expression. For example, a common pattern for object creation is shown in Figure 4.73.

In this example, there is no constructor of Faculty that takes a faculty id, name, office, and title; however, there are four properties, faculty_id, faculty_name, office, and title, which can be set once an instance faculty is created. Object initializers allow to create a new instance with all necessary initializations being performed at the same time as the instantiation process.

## 4.9.4 Query Expressions

To perform any kind of LINQ query, such as LINQ to Objects, LINQ to ADO.NET, or LINQ to XML, a valid query expression is needed. The query expressions implemented in C# 3.0 have a syntax that is closer to SQL statements and are composed of some clauses. One of the most popular query expressions is the foreach statement. As this
