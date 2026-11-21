```
using System;
public class IfElseDecision
{
    public static void Main()
    {
        const int HIGH = 10;
        string numberString;
        int number;
        Console.Write("Enter an integer ");
        numberString = Console.ReadLine();
        number = Convert.ToInt32(numberString);
        if (number > HIGH)
            Console.WriteLine("{0} is greater than {1}",
            number, HIGH);
        else
            Console.WriteLine("{0} is not greater than {1}",
            number, HIGH);
    }
}
```

Figure 3-11 Program with a dual-alternative if-else statement

one or the other of the two WriteLine() statements executes. Figure 3-12 shows two executions of the program.

![](bbox=[0.02, 0.55, 0.42, 0.72])

Figure 3-12 Output of two executions of the IfElseDecision program

> NOTE The indentation shown in the if-else example in Figure 3-11 is not required, but is standard. You vertically align the keyword if with the keyword else, and then indent the action statements that depend on the evaluation.

> NOTE Just as you can block several statements so they all executa when an expression within an if is true, you can block multiple statements after an else so that they will all execute when the evaluated expression is false.