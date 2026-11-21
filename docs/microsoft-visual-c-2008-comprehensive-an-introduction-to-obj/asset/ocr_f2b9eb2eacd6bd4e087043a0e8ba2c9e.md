than LIMIT, and so the loop body executes. The loop body shown in Figure 4-2 contains two statements. The first prints "Hello" and the second adds 1 to number. The next time number is evaluated, its value is 2, which is still less than LIMIT, so the loop body executes again. "Hello" prints a third time and the number becomes 4, then "Hello" prints a fourth time and the number becomes 5. Now when the expression number < LIMIT evaluates, it is false, so the loop ends. If there were any subsequent statements following the while loop's closing curly brace, they would execute after the loop was finished.

Figure 4-3 shows a C# program that uses the same logic as diagrammed in Figure 4-2. After the declarations, the shaded while expression compares number to LIMIT. The two statements that execute each time the Boolean expression is true are blocked using a pair of curly braces. Figure 4-4 shows the output.

```
using System;
public class FourHellos
{
   public static void Main()
   {
      int number = 1;
      const int LIMIT = 5;
      while(number < LIMIT)
      {
         Console.WriteLine("Hello");
         number = number + 1;
      }
   }
}
```

Figure 4-3 A program that contains a while loop whose body executes four times

![](bbox=[0.21, 0.63, 0.58, 0.78])

Figure 4-4 Output of FourHellos program

> >>>NOTE<<< To an algebra student, a statement such as number = number + 1; looks wrong—a value can never be one more than itself. In C# (and many other programming languages), however, the expression number = number + 1; isn't a mathematical equation; rather, it is a programming language statement that takes the value of number, adds 1 to it, and assigns the new value back to number. Recall from Chapter 2 that you also can use a shortcut operator to increase the value of a variable by 1. Instead of number = number + 1, you could achieve the same final result by writing number++;, ++number;, or number += 1.