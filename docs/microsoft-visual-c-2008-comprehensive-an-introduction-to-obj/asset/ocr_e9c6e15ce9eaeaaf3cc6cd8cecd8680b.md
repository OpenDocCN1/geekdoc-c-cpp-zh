```
using System;
public class LoopingBankBal
{
    public static void Main()
    {
        double bankBal = 1000;
        const double INT_RATE = 0.04;
        string inputString;
        char response;
        Console.Write("Do you want to see your balance? Y or N ...");
        inputString = Console.ReadLine();
        response = Convert.ToChar(inputString);
        while (response == 'Y')
        {
            Console.WriteLine("Bank balance is {0}", bankBal.ToString("C"));
            bankBal = bankBal + bankBal * INT_RATE;
            Console.Write("Do you want to see next year's balance? Y or N ...");
            inputString = Console.ReadLine();
            response = Convert.ToChar(inputString);
        }
        Console.WriteLine("Have a nice day!");
    }
}
```

Figure 4-7 LoopingBankBal program

![](bbox=[0.02, 0.56, 0.6, 0.78])

Figure 4-8 Typical execution of the LoopingBankBal program

a closing curly brace, and program control returns to the top of the loop, where the Boolean expression in the while loop is tested again. If the user typed Y at the last prompt, then the loop is entered and the increased bankBal value that was calculated during the last loop cycle is finally displayed.