```
b) if (m > 5)
    if (n < 20)
    {
        Console.WriteLine("RGB Mode");
    }
    else
    {
        Console.WriteLine("CMYK Mode");
        Console.WriteLine("GreyScale Mode");
    }
}
```

# ## 5.29 (Another Dangling-else Problem)

Based on the dangling-else discussion in Exercise 5.27, modify the given code to produce the output shown in each part of the problem. Use proper indentation techniques. You must not make any additional changes other than inserting braces. We eliminated the indentation from the following code to make the problem more challenging. [Note: It’s possible that no modification is necessary.]

```
if (y == 8)
if (x == 5)
Console.WriteLine("********");
else
Console.WriteLine("########");
Console.WriteLine("$$$$$$");
Console.WriteLine("!!!!!!!!");
Console.WriteLine("&&&&&&");
```

+   a) Assuming that x = 5 and y = 8, the following output is produced:
+   **********
+   $$$$$$
+   $$$$$$
+   &&&&&&

+   b) Assuming that x = 5 and y = 8, the following output is produced:
+   00000

+   c) Assuming that x = 5 and y = 8, the following output is produced:
+   00000
+   &&&&&&

+   d) Assuming that x = 5 and y = 7, the following output is produced.
+   ########
+   $$$$$$
+   $$$$$$
+   &&&&&&

# ## 5.30 (Rectangle of Asterisks)

Write an app that prompts the user to enter the length and width of a rectangle, then displays a rectangle of that length and width made of and filled with asterisks. Your app should work for rectangles of all lengths between 1 and 15 and of all widths between 1 and 10. If your user enters a length or width less than 1 or a length greater than 15 or a width greater than 10, your app should display a rectangle with either length and width as 1 or length as 15 and width as 10, respectively.

# ## 5.31 (Expanded Form)

A number is in its expanded form when it is expressed as the sum of the products of its digits and the place value of each digit in the number. For example, 13023 can be expressed as (1 x 10000) + (3 x 1000) + (0 x 100) + (2 x 10) + (3 x 1). Write an app that reads in a six-digit integer and shows its expanded form. If the number is not six digits long, display an error message, and allow the user to enter a new number. [Hint: Use the remainder and division operators to pick off the number’s digits one at a time, from right to left.]

# ## 5.32 (Displaying the Decimal Equivalent of a Binary Number)

Write an app that inputs an integer containing only 0s and 1s (i.e., a binary integer) and displays its decimal equivalent. [Hint: Picking the digits off a binary number is similar to picking the digits off a decimal number, which