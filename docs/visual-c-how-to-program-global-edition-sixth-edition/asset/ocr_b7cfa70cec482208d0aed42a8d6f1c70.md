# 5.5 The answers to Self-Review Exercise 5.5 are as follows:

+   a) `int sum = 0;`
+   b) `int x = 1;`
+   c) `sum += x; // or sum = sum + x;`
+   d) `Console.WriteLine("The sum is: {sum}");`

# 5.6 The app is as follows:

```
// Ex. 5.6: Calculate.cs
// Calculate the sum of the integers from 1 to 10
using System;

class Calculate
{
    static void Main()
    {
        int sum = 0; // initialize sum to 0 for totaling
        int x = 1; // initialize x to 1 for counting

        while (x <= 10) // while x is less than or equal to 10
        {
            sum += x; // add x to sum
            ++x; // increment x
        } // end while

        Console.WriteLine("The sum is: {sum}");
    }
}
```

The sum is: 55

# 5.7 product = 25, x = 6

# 5.8 The answers to Self-Review Exercise 5.8 are as follows:

+   a) Error: The closing right brace of the while statement's body is missing.
+      Correction: Add a closing right brace after the statement ++x;.
+   b) Error: The semicolon after else results in a logic error. The second output statement will always execute.
+      Correction: Remove the semicolon after else.

5.9 The value of the variable z is never changed in the while statement. Therefore, an infinite loop occurs if the loop-continuation condition (z > 0) is initially true. To prevent an infinite loop, z must be decremented so that it eventually becomes less than 0.

# Exercises

# 5.10 What are the selection statements provided by C#? How are these selection statements different from each other?

# 5.11 (Integer Division) Explain what happens when a C# app attempts to divide one integer by another. What happens to the fractional part of the calculation? How can you avoid that outcome?

# 5.12 (Ternary Operator) Why is the ternary operator (?) called a conditional operator?

# 5.13 (Choosing Iteration Statements) What type of iteration would be appropriate for calculating the sum of the first 100 positive integers? What type of iteration would be appropriate for calculat-