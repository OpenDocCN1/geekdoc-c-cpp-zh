As an example, consider the HandlingAFormatException program in Figure 9-18. This program asks a user to input an integer value that will be used as a sports team player's number. A Boolean variable named isGoodNumber is initialized to false; this variable controls the data entry loop that will continue to execute until the variable's value becomes true.

```
```csharp
using System;
public class HandlingAFormatException
{
    public static void Main()
    {
        int playerNumber = 0;
        string strNumber;
        bool isGoodNumber = false;
        while(!isGoodNumber)
        {
            try
            {
                Console.Write("Enter player's number ");
                strNumber = Console.ReadLine();
                playerNumber = Convert.ToInt32(strNumber);
                isGoodNumber = true;
            }
            catch(FormatException fe)
            {
                Console.WriteLine(fe.Message +
                " Player's number should be an integer.");
            }
        }
        Console.WriteLine("Player's number is " + playerNumber);
    }
}
```
```

Figure 9-18 HandlingAFormatException program

Within the try block in Figure 9-18, a string value is read from the keyboard and then converted to an integer. However, when users enter values from the keyboard, they don't always enter the correct value types. For example, instead of an integer, a user might enter a floating-point number or a non-numeric character. Any keyboard data will successfully be accepted into a string, but only strings containing all digits (or a + or - sign) will successfully be converted to integers. If the user enters a noninteger, the Convert.ToInt32() method throws a FormatException and execution continues with the catch block at the bottom of the loop. The program “gets past” the Convert.ToInt32() method only when the user enters an integer and the ToInt32() method is successful. Only then will isGoodNumber