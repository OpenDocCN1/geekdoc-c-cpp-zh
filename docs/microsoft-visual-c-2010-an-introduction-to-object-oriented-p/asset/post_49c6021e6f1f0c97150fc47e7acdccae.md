
remains 0, and the customer discount is the first discount. However,
if numOfItems is 30, then the while expression is true on the first
loop iteration, sub becomes 1, the while expression is false on the
second iteration, and the second discount is used. In this example,
the last discountRangeUpperLimit array value is 9999999. This very
high value was used with the assumption that no numOfItems would
ever exceed it. As with many issues in programming, multiple correct
approaches frequently exist for the same problem.

## Searching an Array Using a Loop

- 1. A parallel array has the same number of elements as another array, and corresponding data.
- 2. When you search an array for an exact match in a parallel array, you must perform a loop as many times as there are elements in the arrays.
- 3. One practical solution to creating an array with which to perform a range check is to design the array to hold the lowest value in each range.

> The false statement is #2. When you search an array for an exact match in a parallel array, you can perform a loop as many times as there are elements in the parallel array, but once a match is found, the additional loop iterations are unnecessary. It is most efficient to terminate the loop cycles as soon as a match is found.

## Using the BinarySearch(), Sort(), and Reverse() Methods

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_270_0.png)

> You already have used many built-in C# methods such as WriteLine() and ReadLine(). You will learn to write your own methods in the next chapter.

You have already learned that because every array in C# is derived from the System.Array class, you can use the Length property. Additionally, the System.Array class contains a variety of useful, built-in methods that can search, sort, and manipulate array elements.

## Using the BinarySearch() Method

The BinarySearch() method finds a requested value in a sorted array. Instead of employing the logic you used to find a match in the last section, you can take advantage of this built-in method to locate a value within an array, as long as the array items are organized in ascending order.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_271_0.png)

A binary search is one in which a sorted list of objects is split in half repeatedly as the search gets closer and closer to a match. Perhaps you have played a guessing game, trying to guess a number from 1 to 100. If you asked, “Is it less than 50?”, then continued to narrow your guesses upon hearing each subsequent answer, you have performed a binary search.

Figure 6-10 shows a program that declares an array of integer idNumbers arranged in ascending order. The program prompts a user for a value, converts it to an integer, and, rather than using a loop to examine each array element and compare it to the entered value, simply passes the array and the entered value to the BinarySearch() method in the shaded statement. The method returns -1 if the value is not found in the array; otherwise, it returns the array position of the sought value. Figure 6-11 shows two executions of this program.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_271_1.png)

The BinarySearch() method takes two arguments—the array name and the value for which to search. In Chapter 1, you learned that arguments represent information that a method needs to perform its task. When methods require multiple arguments, they are separated by commas. For example, when you have used the Console.WriteLine() method, you have passed a format string and values to be displayed, all separated by commas.

These values must be sorted in ascending order for the BinarySearch() method to work correctly.

```csharp
using System;
public class BinarySearchDemo
{
   public static void Main()
   {
      int[] idNumbers = {122, 167, 204, 219, 345};
      int x;
      string entryString;
      int entryID;
      Console.Write("Enter an Employee ID ");
      entryString = Console.ReadLine();
      entryID = Convert.ToInt32(entryString);
      x = Array.BinarySearch(idNumbers, entryID);
      if(x < 0)
         Console.WriteLine("ID {0} not found", entryID);
      else
         Console.WriteLine("ID {0} found at position {1} ",
         entryId, x);
   }
}
```

### Figure 6-10 BinarySearchDemo program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_271_2.png)

### Figure 6-11 Two executions of the BinarySearchDemo program

When you use the following statement, you send a string to the Write() method:

```
Console.Write("Enter an Employee ID ");
```

When you use the following statement, you get a value back from the ReadLine() method:

```
entryString = Console.ReadLine();
```

In Figure 6-10, the following single statement both sends a value to a method and gets a value back:

```
x = Array.BinarySearch(idNumbers, entryId);
```

The statement calls the method that performs the search, returning a -1 or the position where entryId was found; that value is then stored in x. This single line of code is easier to write, less prone to error, and easier to understand than writing a loop to cycle through the idNumbers array looking for a match. Still, it is worthwhile to understand how to perform the search without the BinarySearch() method, as you learned while studying parallel arrays. You will need to use that technique under the following conditions, when the BinarySearch() method proves inadequate:

- If your array items are not arranged in ascending order, the BinarySearch() method does not work correctly.
- If your array holds duplicate values and you want to find all of them, the BinarySearch() method does not work—it can return only one value, so it returns the position of the first matching value it finds (which is not necessarily the first instance of the value in the array).
- If you want to find a range match rather than an exact match, the BinarySearch() method does not work.

## Using the Sort() Method

The Sort() method arranges array items in ascending order. Ascending order is lowest to highest; it works numerically for number types and alphabetically for characters and strings. To use the method, you pass the array name to Array.Sort(), and the element positions within the array are rearranged appropriately. Figure 6-12 shows a program that sorts an array of strings; Figure 6-13 shows its execution.

```csharp
using System;
public class SortArray
{
    public static void Main()
    {
        string[] names = {"Olive", "Patty",
        "Richard", "Ned", "Mindy"};
        int x;
        Array.Sort(names);
        for(x = 0; x < names.Length; ++x)
        Console.WriteLine(names[x]);
    }
}
```

### Figure 6-12 SortArray program

The Array.Sort() method provides a good example of encapsulation—you can use the method without understanding how it works internally. The method actually uses an algorithm named Quicksort. You will learn how to implement this algorithm yourself as you continue to study programming.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_273_0.png)

### Figure 6-13 Execution of SortArray program

Because the BinarySearch() method requires that array elements be sorted in order, the Sort() method is often used in conjunction with it.

## Using the Reverse() Method

The Reverse() method reverses the order of items in an array. In other words, for any array, the element that starts in position 0 is relocated to position Length - 1, the element that starts in position 1 is relocated to position Length - 2, and so on until the element that starts in position Length - 1 is relocated to position 0. You call the Reverse() method the same way you call the Sort() method—you simply pass the array name to the method. Figure 6-14 shows a program that uses Reverse() with an array of strings, and Figure 6-15 shows its execution.

When you Reverse() an array that contains an odd number of elements, the middle element will remain in its original location.

```csharp
using System;
public class ReverseArray
{
    public static void Main()
    {
        string[] names = {"Zach", "Rose", "Wendy", "Marcia"};
        int x;
        Array.Reverse(names);
        for(x = 0; x < names.Length; ++x)
            Console.WriteLine(names[x]);
    }
}
```

The Reverse() method does not sort array elements; it only rearranges their positions to the opposite order.

### Figure 6-14 ReverseArray program

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_274_0.png)

### Figure 6-15 Execution of ReverseArray program

## Using the BinarySearch(), Sort(), and Reverse() Methods

- 1. When you use the BinarySearch() method with an array, the array items must first be organized in ascending order.
- 2. The Array.Sort() and Array.Reverse() methods are similar in that both require a single argument.
- 3. The Array.Sort() and Array.Reverse() methods are different in that one places items in ascending order and the other places them in descending order.

The false statement is #3. The Array.Sort() method places items in ascending order, the Array.Reverse() method simply reverses the existing order of any array whether it was presorted or not.
