
Iteration statements (loops) allow statements inside the loop to be repeated a number of times or until a certain condition becomes invalid. We can set the number of times the loop should repeat by explicitly stating it (as done with a for loop), or we can have a condition determine the number of times the loop should repeat (as done with a while loop).

## for loop

The `for` statement executes its inner-statements a number of times, specified in the condition section of the `for` loop block. An example as follows:

```
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);
}
```

In the previous example, the `for` loop is supplied with an initializer, a condition, and an iterator. The initializer is the starting point for the loop. As in the previous example, an integer variable named `i` is set to 0. The condition is where `i` is tested if it is less than 5. If `i` is any number from 0 to 4, the loop will execute the statement or statements inside the `for` block. The iterator is the last part where `i` gets incremented by 1 with the use of the `++` operator.

The `for` loop, also known as a counter loop, cannot loop more than what was specified, but with the help of the `continue`, `break`, and `throw` statements, we can exit it early.

## foreach loop

The foreach statement executes statements for each element in an instance of a type that implements either the `System.Collections.IEnumerable` or the `System.Collections.Generic.IEnumerable<T>` interfaces (such as the `Hashtable` we spoke about earlier). It sounds more complicated than what it is. Here is a small example:

```
var lstFibonacci = new List<int> { 0, 1, 1, 2, 3, 5, 8, 13,
21, 34, 55 };
foreach (int element in lstFibonacci)
{
    Console.WriteLine($"Element: {element}");
}
```

A list of Fibonacci numbers gets created, and a foreach loop is used to iterate through each of the list's elements to display them in the Console window.

## do loop

The do loop executes statements while a specified condition is true or until the specified condition becomes false. The condition is re-evaluated after each iteration of the do loop. Very important to remember is that a do-while loop executes at least one time regardless of whether the condition checked for is true or false. Here is an example:

```
int i = 0;
do
{
    Console.WriteLine(i);
    i++;
} while (i < 5);
```

An integer variable is created. Inside the do loop, the value of i gets printed inside the Console window. The value of i gets increased by 1 in each iteration. Finally, the while condition tests the value of i. Be careful not to create an infinite loop. An infinite loop is a loop that does not exist. Why? Well, because the value being tested never changes. If we removed the part where i gets incremented, this do loop will never exit.

In order to exit a do-while loop, the goto, return or throw statements can be used.

## while

The while loop executes statements while a specified condition evaluates to true. The condition is evaluated before each execution of the while loop, causing it to execute zero or more times. An example follows:

```
int i = 0;
while (i < 5)
{
    Console.WriteLine(i);
    i++;
}
```

An integer variable named *i* is created. The test for condition starts the *while* loop. If the condition is true, the statements inside the loop get executed. If the condition is initially false (*i* is equal to or greater than 5), the *while* loop will never get executed.

We can exit a *while* loop by using the *goto*, *return*, or *throw* statements.

## Conclusion

In this chapter, we brushed up on our C# skills. We learned about variables, data types, and constants. We had a look at collections and arrays and branching statements like loops and conditional statements.

In the upcoming chapter, we will explore the new and improved features of C# 9 and highlight coming changes in C# 10.

## Points to remember

- Selection statements cause the program control flow to change depending on whether a certain condition is true or false.
- Iteration statements (loops) allow statements inside the loop to be repeated a number of times or until a certain condition becomes invalid.
- An array can hold multiple variables of the same type.
- A constant’s value cannot change after it has been assigned a value.

## Questions

- 1. Define the term: Selection statement.
- 2. Define the term: Iteration statements.
- 3. What is an Enum?
- 4. How does a Hashtable work?

## Answers

- 1. A selection statement causes the program control flow to change depending on whether a certain condition is true or false.
- 2. Iteration statements (loops) allow statements inside the loop to be repeated a number of times or until a certain condition becomes invalid.
- 3. An Enumeration is a list of named constants.
- 4. The Hashtable collection class enables us to store a collection of information that relates to a certain key.

## Key terms

- Variables
- Data types
- Constants
- Collections
- Arrays
- Iteration Statements
- Selection statements
- Cool (C-like Object-Oriented Language)

## References

- Visual Studio In-Depth: https://www.amazon.com/Visual-Studio-2019-Depth-applications/product-reviews/9389328322/ref=cm_cr_dp_d_show_all_btm?ie=UTF8&reviewerType=all_reviews

## New and Improved Features in C#

### Introduction

It is quite amazing to see how C# has grown through the years. With every iteration of .NET, the C# language becomes more powerful and intelligent. C# is a real step forward. The C# language keeps modernizing and reinventing so that it can keep up with more and more modern applications.

### Structure

The following topics will be covered:

- Records
- Init only setters
- Top-level statements
- New Interop features
- Fit and Finish features
- Pattern matching enhancements

### Objective

In this chapter, we will learn the new and improved features of the C# language. These changes and updates will help the developers to continuously improve code performance as well as to write enterprise applications. Highlights of this chapter include the new records feature, new fit and finish features, and enhancements to pattern matching.

### Records

With C# comes record types. The keyword record defines a reference type that provides built-in functionality for encapsulating data. The record types can be created with immutable properties by using positional parameters or by using the standard property syntax, which is given as follows:

### Positional parameters example

```
public record Student(string FirstName, string LastName, int Age);
```

### Standard property syntax example

```
public record Student
{
    public string FirstName { get; init; }
    public string LastName { get; init; }
    public int Age { get; init; }
};
```

### Mutable property syntax example

```
public record Student
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age { get; set; }
};
```

Keep in mind that although records can be mutable, as shown in the previous example, they are intended for use with immutable data models.

### Positional property definition syntax example

```
public record Student(string FirstName, string LastName, int Age);
public static void Main()
{
    Student student = new("Ockert", "du Preez", 43);
    Console.WriteLine(student);
    // output: Student{ FirstName = Ockert, LastName = du Preez, Age = 43 }
}
```

Positional parameters are used in the previous example to declare properties of a record and to initialize the values when an instance is created. For more information regarding the differences between immutable and mutable, please refer to the References section at the end of this chapter.

Let us take a look at another example, this time demonstrating *value* equality:

```
public record Student(string FirstName, string LastName,
string[] Subjects);
public static void Main()
{
    var subjects = new string[3];
    Student student1 = new("Ockert", "du Preez", subjects);
    Student student2 = new("Ockert", "du Preez", subjects);
    Console.WriteLine(student1 == student2); //True
    student1.Subjects[0] = "High Performance Enterprise Apps using C# and .NET";
    Console.WriteLine(student1 == student2); //True
    Console.WriteLine(ReferenceEquals(student1, student2));
    //False
}
```

What is going on here? Let us have a closer look.

In the previous code segment, we check for value equality. This means that two variables of a record type are always equal if the types, all property values, and field values match.

The first check equates to true because the values of **FirstName**, **LastName**, and the string array are also the same. The second check equates to true. The final check equates to false because the student1 object contains a subject that the student2 object does not have.

### One last example on records

Let us have a look at the following code segment:

```
public abstract record Student(string FirstName, string
LastName);
public record Instructor(string FirstName, string LastName,
string Subject)
    : Student(FirstName, LastName);
public static void Main()
{
