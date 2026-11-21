message “IndexOutOfRangeException” when you run the program. This message means the index, or subscript, does not hold a value that legally can access an array element. For example, if you declare an array of five integers, you can display them as follows:

```
int[] myScores = {100, 75, 88, 100, 90};
for(int sub = 0; sub < 5; ++sub)
Console.WriteLine("{0} ", myScores[sub]);
```

You will learn about IndexOutOfRangeException in the chapter Exception Handling.

An array's Length is a read-only property—you cannot assign it a new value. It is capitalized, like all property identifiers. You will create property identifiers for your own classes in the chapter Using Classes and Objects.

If you modify your program to change the size of the array, you must remember to change the comparison in the for loop as well as every other reference to the array size within the program. Many text editors have a “find and replace” feature that lets you change (for example) all of the 5s in a file, either simultaneously or one by one. However, you must be careful not to change 5s that have nothing to do with the array; for example, do not change the 5 in the score 75 inadvertently—it is the second listed value in the myScores array and has nothing to do with the array size.

A better approach is to use a value that is automatically altered when you declare an array. Because every array automatically derives from the class System.Array, you can use the fields and methods that are part of the System.Array class with any array you create. The Length property is a member of the System.Array class that automatically holds an array's length and is always updated to reflect any changes you make to an array's size. The following segment of code displays “Array size is 5” and subsequently displays the array’s contents:

In C#, every string also has a built-in Length property, for example, if you declare string firstName = "Chloe", then firstName.Length is 5.

```
int[] myScores = {100, 76, 88, 100, 90};
Console.WriteLine("Array size is {0}", myScores.Length);
for(int x = 0; x < myScores.Length; ++x)
Console.WriteLine(myScores[x]);
```

# Using foreach

You can easily navigate through arrays using a for or while loop that varies a subscript from 0 through Array.Length - 1. C# also supports a foreach statement that you can use to cycle through every array element without using a subscript. With the foreach statement, you provide a temporary iteration variable that automatically holds each array value in turn.

For example, the following code displays each element in the payRate array in sequence: