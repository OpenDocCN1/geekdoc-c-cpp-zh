+   - all levels get a room
+   - bronze = adds free parking + newspaper
+   - silver = bronze level features + breakfast
+   - gold = silver level features + dinner for one

Write a program that takes as input a string indicating which level the guest is at and then using the switch & goto commands, print out in detail all the benefits of each level. Ensure that you do not replicate code.

Hint: Within a switch block, you can jump from one case to another, using the goto statement.

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("What is the customer reward level: ");
            string customerLevel = Console.ReadLine();
            customerLevel = customerLevel.ToLower(); // for uniformity in processing
            if((customerLevel.Equals("bronze")==false)&
            (customerLevel.Equals("silver")==false)&
            (customerLevel.Equals("gold")==false))
            {
                Console.WriteLine("Guest level must be one of Bronze, Silver or Gold. Exiting");
                return;
            }
            Console.WriteLine("Your benefits are:");
            switch (customerLevel)
            {
                case "bronze":
                    Console.WriteLine("\t room");
                    Console.WriteLine("\t free parking");
                    Console.WriteLine("\t included newspaper");
                    break;
                case "silver":
                    Console.WriteLine("\t included breakfast");
                    goto case "bronze";
                    // see the use of goto within a switch statement
                    // also notice that we do not have to add a break statement at the end of
                    // a case statement where a goto is the last statement therein.
                case "gold":
                    Console.WriteLine("\t included dinner for 1");
                    goto case "silver";
            }
            Console.ReadKey();
        }
    }
}
```

Note(s): You are encouraged to step through the solution with the debugger to trace the way in which the goto statement moves through the cases, especially in the case of case "gold" where it jumps to case "silver" which itself jumps to case "bronze".
Also note that this particular problem is not best solved by a switch block as it does not present the most elegant possible solution, given the "jumping around" that that goto statement facilitates. The use of the goto statement is generally discouraged in code; its usage in this example is to show you how a goto statement can be used within a switch block.