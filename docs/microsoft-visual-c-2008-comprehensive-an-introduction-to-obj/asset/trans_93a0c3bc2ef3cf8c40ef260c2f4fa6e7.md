

## 使用 Sort() 和 Reverse() 方法:

- 1. Open a new file in your text editor.

- 2. Type the beginning of a class named MyTestScores that includes an array of eight integer test scores, an integer you will use as a subscript, and a string that will hold user-entered data.

```
using System;
public class MyTestScores
{
   public static void Main()
   {
      int[] scores = new int[8];
      int x;
      string inputString;
   }
```

- 3. Add a loop that prompts the user, accepts a test score, converts the score to an integer, and stores it as the appropriate element of the scores array.

```
for(x = 0; x < scores.Length; ++x)
{
   Console.Write("Enter your score on test {0} ", x + 1);
   inputString = Console.ReadLine();
   scores[x] = Convert.ToInt32(inputString);
}
```

> NOTE
> The program displays x + 1 instead of x because array elements are numbered starting with 1.

- 4. Add a statement that creates a dashed line to visually separate the input from the output. Display “Scores in original order:”, then use a loop to display each score in a field that is six characters wide.

```
Console.WriteLine("\n------------------------------------");
Console.WriteLine("Scores in original order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```

> NOTE
> You learned to set display field sizes when you learned about format strings in Chapter 2.

- 5. Add another dashed line for visual separation, then pass the scores array to the Array.Sort() method. Print “Scores in sorted order:”, then use a loop to display each of the newly sorted scores.

```
Console.WriteLine("\n------------------------------------");
Array.Sort(scores);
Console.WriteLine("Scores in sorted order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```

- 6. Add one more dashed line, reverse the array elements by passing scores to the Array.Reverse() method, display “Scores in reverse order:”, and show the rearranged scores.

```
Console.WriteLine("\n------------------------------------");
Array.Reverse(scores);
Console.WriteLine("Scores in reverse order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```

- 7. Add two closing curly braces—one for the `Main()` method and one for the class. Save the file as **MyTestScores.cs**. Compile and execute the program. Figure 5-21 shows a typical execution of the program. The user-entered scores are not in order, but after the call to the `Sort()` method, they appear in ascending order. After the call to the `Reverse()` method, they appear in descending order.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_216_0.png)

Figure 5-21 MyTestScores 程序的典型执行

## 使用常量格式字符串

In the MyTestScores application, you repeatedly use the format string "{0, 6}" in the `Write()` statements to display each score in a field of size 6. Throughout this book, when a constant value has been used repeatedly, you have seen examples that employ a named constant. The advantage of creating a named constant to represent the format string in this program is that you can reformat the output's appearance in the future just by changing one line of code. Next, you will modify the `MyTestScores` class so the format string used for output can be easily modified.

## 修改 MyTestScores 以使用常量格式字符串进行输出:

- 1. Open the MyTestScores application in your text editor. Change the class name to MyTestScoresWithConstantFormat and immediately save the file as MyTestScoresWithConstantFormat.cs.

- 2. At the end of the existing list of declared variables, add a constant declaration as follows:
- const string FORMAT = "{0, 6}";

- 3. Replace each occurrence of "{0, 6}" in the program with `FORMAT`. (With the addition of the constant format string in Step 2, these occurrences should be at lines 18, 23, and 28.) Make sure you replace all eight characters, including the existing quotation marks.

- 4. Save the file and execute the program. The output is identical to the output in Figure 5-21.

- 5. Modify the declaration of the FORMAT constant to the following:

```
const string FORMAT = "{0, 9}";
```

- 6. Save and execute the program. The output looks like Figure 5-22. By changing one character, you have consistently altered the output throughout the program. Whenever possible, you should consider how constants might help expedite future program modifications.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_217_0.png)

Figure 5-22 MyTestScoresWithConstantFormat 程序的典型执行

> Note If it makes more sense to your application, you could define a constant integer such as const int SIZE = 6, and then create a format string with a statement such as string format = "{0, " + SIZE + "}"; In this case, SIZE would be constant, but format would be required to be a variable.

## 章节摘要

- » An array is a list of data items, all of which have the same type and the same name, but are distinguished from each other using a subscript or index. You declare an array variable by inserting a pair of square brackets after the type. You reserve memory for an array by using the keyword new. A subscript (also called an index) is an integer contained within square brackets that indicates one of an array’s variables, or elements. Any array’s elements are numbered 0 through one less than the array’s length.

- » In C#, arrays are objects of a class named System.Array. An array’s fields are initialized to default values. To initialize an array to nondefault values, you use a list of values that are separated by commas and enclosed within curly braces.

- » The power of arrays becomes apparent when you begin to use subscripts that are variables rather than constant values, and when you use loops to process array elements.

- » When you work with array elements, you must ensure that the subscript you use remains in the range of 0 through length - 1. You can use the Length property, which is a member of the System.Array class, to automatically hold an array's length.

- » You can use the foreach statement to cycle through every array element without using subscripts. With the foreach statement, you provide a temporary variable that automatically holds each array value in turn.

- » When you want to determine whether some variable holds one of many possible valid values, you can compare the variable to a list of values in an array. If you set up a parallel array with the same number of elements and corresponding data, you can use the same subscript to access additional information.

- » You can create parallel arrays to more easily perform a range match.

- » The BinarySearch() method finds a requested value in a sorted array. The method returns -1 if the value is not found in the array; otherwise, it returns the array position of the sought value. You cannot use the BinarySearch() method if your array items are not arranged in ascending order; if the array holds duplicate values and you want to find all of them, or if you want to find a range match rather than an exact match.

- » The Sort() method arranges array items in ascending order. The Reverse() method reverses the order of items in an array.

- » C# supports multidimensional arrays—those that require multiple subscripts to access the array elements. The most commonly used multidimensional arrays are two-dimensional arrays that are rectangular. Two-dimensional arrays have two or more columns of values for each row. In a rectangular array, each row has the same number of columns. C# also supports jagged arrays, which are arrays of arrays.

## 第五章

## 关键术语

An **array** is a list of data items that all have the same data type and the same name, but are distinguished from each other by a subscript or index.

The keyword **new** is also known as the **new operator**; it is used to create objects.

Each object in an array is an **array element**.

A **subscript** (also called an **index**) is an integer contained within square brackets that indicates the position of one of an array's elements.

An **initializer list** is the list of values provided for an array.

The class **System.Array** defines fields and methods that belong to every array.

The **Length property** is a member of the `System.Array` class that automatically holds an array's length.

The **foreach statement** is used to cycle through every array element without using a subscript.

A temporary **iteration variable** holds each array value in turn in a `foreach` statement.

A **parallel array** has the same number of elements as another array and corresponding data.

A **range match** determines the pair of limiting values between which a value falls.

