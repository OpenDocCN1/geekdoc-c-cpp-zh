
## 21.7 C# 6 Dictionary Initializers and Collection Initializers

C# supports two new features with respect to initializing collections—index initializers and using collection initializers with collections that have an Add extension method.

### C# 6 Index Initializers

Prior to C# 6, you could use a fully braced collection initializer to initialize a Dictionary’s key-value pairs. For example, if you have a Dictionary<string, int> named toolInventory, you could create and initialize it as follows:

```csharp
var toolInventory = new Dictionary<string, int>{
    {"Hammer", 13},
    {"Saw", 17},
    {"Screwdriver", 7}
};
```

This is shorthand for creating the Dictionary then using its Add method to add each key-value pairs.

C# 6 introduces the index initializers, which enable you to clearly indicate the key and the value in each key-value pair as follows:

```csharp
var toolInventory = new Dictionary<string, int>{
    ["Hammer"] = 13,
    ["Saw"] = 17,
    ["Screwdriver"] = 7
};
```

### C# 6 Collection Initializers Now Support Collections with Add Extension Methods

Prior to C# 6, any collection that defined an Add instance method could be initialized with a collection initializer. As of C# 6, the compiler also supports collection initializers for any collection that has an Add extension method.

## 21.8 Delegates

In Section 14.3.3, we introduced the concept of a delegate—an object that holds a reference to a method.1 You can call a method through a variable of a delegate type—thus delegating the referenced method the responsibility of performing a task. Delegates also allow you to pass methods to and from other methods. We introduced delegates in the context of GUI event handlers, but they’re used in many areas of the .NET Framework. For example, in Chapter 9, we introduced LINQ query syntax. The compiler converts such LINQ queries into calls to extension methods—many of which have delegate parameters. Figure 21.6 defines and uses a delegate type. In Section 21.11, we’ll use delegates in the context of LINQ extension methods.

```csharp
// Fig. 21.6: Delegates.cs
// Using delegates to pass functions as arguments.
using System;
using System.Collections.Generic;

class Delegates
{
   // delegate for a function that receives an int and returns a bool
   public delegate bool NumberPredicate(int number);

   static void Main()
   {
      int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

      // create an instance of the NumberPredicate delegate type
      NumberPredicate evenPredicate = IsEven;

      // call IsEven using a delegate variable
      Console.WriteLine(
         $"Call IsEven using a delegate variable: {evenPredicate(4)}");

      // filter the even numbers using method IsEven
      List<int> evenNumbers = FilterArray(numbers, evenPredicate);

      // display the result
      DisplayList("Use IsEven to filter even numbers: ", evenNumbers);

      // filter the odd numbers using method IsOdd
      List<int> oddNumbers = FilterArray(numbers, IsOdd);

      // display the result
      DisplayList("Use IsOdd to filter odd numbers: ", oddNumbers);

      // filter numbers greater than 5 using method IsOver5
      List<int> numbersOver5 = FilterArray(numbers, IsOver5);

      // display the result
      DisplayList("Use IsOver5 to filter numbers over 5: ", numbersOver5);
   }

   // select an array's elements that satisfy the predicate
   private static List<int> FilterArray(int[] intArray,
      NumberPredicate predicate)
   {
      // hold the selected elements
      var result = new List<int>();

      // iterate over each element in the array
      foreach (var item in intArray)
      {
         // if the element satisfies the predicate
         if (predicate(item)) // invokes method referenced by predicate
         {
            result.Add(item); // add the element to the result
         }
      }
      return result; // return the result
   }

   // determine whether an int is even
   private static bool IsEven(int number) => number % 2 == 0;

   // determine whether an int is odd
   private static bool IsOdd(int number) => number % 2 == 1;

   // determine whether an int is greater than 5
   private static bool IsOver5(int number) => number > 5;

   // display the elements of a List
   private static void DisplayList(string description, List<int> list)
   {
       Console.Write(description); // display the output's description

       // iterate over each element in the List
       foreach (var item in list)
       {
           Console.Write($"{item} "); // print item followed by a space
       }
       Console.WriteLine(); // add a new line
   }
}
```

> Call IsEven using a delegate variable: True
> Use IsEven to filter even numbers: 2 4 6 8 10
> Use IsOdd to filter odd numbers: 1 3 5 7 9
> Use IsOver5 to filter numbers over 5: 6 7 8 9 10

**Fig. 21.6 |** Using delegates to pass functions as arguments. (Part 2 of 2.)

### 21.8.1 Declaring a Delegate Type

Line 9 defines a delegate type named NumberPredicate. A variable of this type can store a reference to any method that takes one int argument and returns a bool. A delegate type is declared by preceding a method header with keyword delegate (placed after any access specifiers, such as public or private) and following the method header with a semicolon. A delegate type declaration includes the method header only—the header describes a set of methods with specific parameters and a specific return type.

### 21.8.2 Declaring a Delegate Variable

Line 16 declares evenPredicate as a NumberPredicate variable and initializes it with a reference to the expression-bodied IsEven method (line 62). Since method IsEven's signature matches the NumberPredicate delegate's signature, IsEven can be referenced by a variable of type NumberPredicate. Variable evenPredicate can now be used as an alias for method IsEven. A NumberPredicate variable can hold a reference to any method that receives an int and returns a bool. Lines 19–20 use variable evenPredicate to call method IsEven, then display the result. The method referenced by the delegate is called using the delegate variable’s name in place of the method’s name, as in

```csharp
evenPredicate(4)
```

### 21.8.3 Delegate Parameters

The real power of delegates is in passing method references as arguments to methods, as we do in this example with method FilterArray (lines 42–59). The method takes as arguments

- an int array and
- a NumberPredicate that references a method used to filter the array elements.

The method returns a List<int> containing only the ints that satisfy the condition specified by the NumberPredicate. FilterArray returns a List, because we don’t know in advance how many elements will be included in the result.

The foreach statement (lines 49–56) calls the method referenced by the NumberPredicate delegate (line 52) once for each element of the array. If the method call returns true, the element is included in result. The NumberPredicate is guaranteed to return either true or false, because any method referenced by a NumberPredicate must return a bool—as specified by the definition of the NumberPredicate delegate type (line 9). Line 23 passes to FilterArray the int array (numbers) and the NumberPredicate that references the IsEven method (evenPredicate). FilterArray then calls the NumberPredicate delegate on each array element. Line 23 assigns the List returned by FilterArray to variable evenNumbers and line 26 calls method DisplayList (lines 71–82) to display the results.

### 21.8.4 Passing a Method Name Directly to a Delegate Parameter

Line 29 calls method FilterArray to select the odd numbers in the array. In this case, we pass the method name IsOdd (defined in line 65) as FilterArray’s second argument, rather than creating a NumberPredicate variable. Line 32 displays the results showing only the odd numbers. Line 35 calls method FilterArray to select the numbers greater than 5 in the array, using method IsOver5 (defined in line 68) as FilterArray’s second argument. Line 38 displays the elements that are greater than 5.

## 21.9 Lambda Expressions

Lambda expressions allow you to define simple, anonymous methods—that is, methods that do not have names and that are defined where they are assigned to a delegate or passed to a delegate parameter. In many cases, working with lambda expressions can reduce the size of your code and the complexity of working with delegates. As you’ll see in later examples, lambda expressions are particularly powerful when combined with the where clause in LINQ queries. Figure 21.7 reimplements the example of Fig. 21.6 using lambda expressions rather than explicitly declared methods IsEven, IsOdd and IsOver5.
