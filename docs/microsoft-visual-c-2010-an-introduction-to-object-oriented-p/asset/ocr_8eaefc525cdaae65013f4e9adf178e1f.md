![](bbox=[0.105, 0.065, 0.155, 0.125])

A binary search is one in which a sorted list of objects is split in half repeatedly as the search gets closer and closer to a match. Perhaps you have played a guessing game, trying to guess a number from 1 to 100. If you asked, “Is it less than 50?”, then continued to narrow your guesses upon hearing each subsequent answer, you have performed a binary search.

Figure 6-10 shows a program that declares an array of integer idNumbers arranged in ascending order. The program prompts a user for a value, converts it to an integer, and, rather than using a loop to examine each array element and compare it to the entered value, simply passes the array and the entered value to the BinarySearch() method in the shaded statement. The method returns –1 if the value is not found in the array; otherwise, it returns the array position of the sought value. Figure 6-11 shows two executions of this program.

![](bbox=[0.305, 0.265, 0.355, 0.325])

The BinarySearch() method takes two arguments—the array name and the value for which to search. In Chapter 1, you learned that arguments represent information that a method needs to perform its task. When methods require multiple arguments, they are separated by commas. For example, when you have used the Console.WriteLine() method, you have passed a format string and values to be displayed, all separated by commas.

These values must be sorted in ascending order for the BinarySearch() method to work correctly.

```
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
```

# Figure 6-10 BinarySearchDemo program

![](bbox=[0.125, 0.775, 0.505, 0.945])

# Figure 6-11 Two executions of the BinarySearchDemo program