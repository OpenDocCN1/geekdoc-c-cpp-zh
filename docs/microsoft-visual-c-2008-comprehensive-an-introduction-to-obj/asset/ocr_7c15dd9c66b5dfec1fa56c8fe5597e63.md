# To use the Sort() and Reverse() methods:

+   1. Open a new file in your text editor.

+   2. Type the beginning of a class named MyTestScores that includes an array of eight integer test scores, an integer you will use as a subscript, and a string that will hold user-entered data.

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

+   3. Add a loop that prompts the user, accepts a test score, converts the score to an integer, and stores it as the appropriate element of the scores array.

```
for(x = 0; x < scores.Length; ++x)
{
   Console.Write("Enter your score on test {0} ", x + 1);
   inputString = Console.ReadLine();
   scores[x] = Convert.ToInt32(inputString);
}
```

NOTE
The program displays x + 1 instead of x because array elements are numbered starting with 1.

+   4. Add a statement that creates a dashed line to visually separate the input from the output. Display “Scores in original order:”, then use a loop to display each score in a field that is six characters wide.

```
Console.WriteLine("\n------------------------------------");
Console.WriteLine("Scores in original order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```

NOTE
You learned to set display field sizes when you learned about format strings in Chapter 2.

+   5. Add another dashed line for visual separation, then pass the scores array to the Array.Sort() method. Print “Scores in sorted order:”, then use a loop to display each of the newly sorted scores.

```
Console.WriteLine("\n------------------------------------");
Array.Sort(scores);
Console.WriteLine("Scores in sorted order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```

+   6. Add one more dashed line, reverse the array elements by passing scores to the Array.Reverse() method, display “Scores in reverse order:”, and show the rearranged scores.

```
Console.WriteLine("\n------------------------------------");
Array.Reverse(scores);
Console.WriteLine("Scores in reverse order:");
for(x = 0; x < scores.Length; ++x)
   Console.Write("{0, 6}", scores[x]);
```