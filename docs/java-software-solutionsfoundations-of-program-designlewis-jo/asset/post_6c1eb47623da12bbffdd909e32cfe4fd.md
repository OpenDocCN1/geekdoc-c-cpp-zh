
The basic formats for a JOptionPane dialog box fall into three categories. A *message dialog box* simply displays an output string. An *input dialog box* presents a prompt and a single input text field into which the user can enter one string of data. A *confirm dialog box* presents the user with a simple yes-or-no question.

Let's look at a program that uses each of these types of dialog boxes. Listing 6.9 shows a program that first presents the user with an input dialog box that requests the user to enter an integer. After the user presses the OK button on the input dialog box, a second dialog box (this time a message dialog box) appears, informing the user whether the number entered was even or odd. After the user dismisses that box, a third dialog box appears, to determine whether the user would like to test another number. If the user presses the button labeled Yes, the series of dialog boxes repeats. Otherwise the program terminates.

```
//********************************************************************
//  EvenOdd.java       Author: Lewis/Loftus
//
//  Demonstrates the use of the JOptionPane class.
//********************************************************************

import javax.swing.JOptionPane;

public class EvenOdd
{
   //-----------------------------------------------------------------
   //  Determines if the value input by the user is even or odd.
   //  Uses multiple dialog boxes for user interaction.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      String numStr, result;
      int num, again;

      do
      {
         numStr = JOptionPane.showInputDialog ("Enter an integer: ");
         num = Integer.parseInt(numStr);

         result = "That number is " + ((num%2 == 0) ? "even" : "odd");

         JOptionPane.showMessageDialog (null, result);
         again = JOptionPane.showConfirmDialog (null, "Do Another?");
      }
      while (again == JOptionPane.YES_OPTION);
   }
}
```

### LISTING 6.9 continued

```
}
}
```

### DISPLAY

![](img/1efaab5d34a978460f04ec9facb45c1a_317_0.png)

The first parameter to the showMessageDialog and the showConfirmDialog methods specifies the governing parent component for the dialog box. Using a null reference as this parameter causes the dialog box to appear centered on the screen.

Many of the JOptionPane methods allow the programmer to tailor the contents of the dialog box. Furthermore, the showOptionDialog method can be used to create dialog boxes that combine characteristics of the three basic formats for more elaborate interactions.

## Summary of Key Concepts

- A switch statement matches a character or integer value to one of several possible cases.
- A break statement is usually used at the end of each case alternative of a switch statement.
- The conditional operator evaluates to one of two possible values based on a boolean condition.
- A do statement executes its loop body at least once.
- A for statement is usually used when a loop will be executed a set number of times.
- The for-each version of a for loop simplifies the processing of all elements in an Iterable object.
- The loop statements are functionally equivalent. Which one you use should depend on the situation.
- A dialog box is a pop-up window that allows brief, specific user interaction to provide information or verify an action.

## Exercises

Visit www.myprogramminglab.com to complete many of these Exercises online and get instant feedback.

EX 6.1 What output is produced by the following code fragment?

```
for (int num = 0; num <= 200; num += 2)
    System.out.println (num);
```

EX 6.2 What output is produced by the following code fragment?

```
for (int val = 200; val > 0; val -= 1)
    if (val % 4 != 0)
        System.out.println (val);
```

EX 6.3 Transform the following while loop into an equivalent do loop (make sure it produces the same output).

```
int num = 1;
while (num < 20)
{
    num++;
    System.out.println (num);
}
```

EX 6.4 Transform the while loop from the previous exercise into an equivalent for loop (make sure it produces the same output).

EX 6.5 Write a do loop that verifies that the user enters an even integer value.

EX 6.6 Write a for loop to print the odd numbers from 1 to 99 (inclusive).

EX 6.7 Write a for loop to print the multiples of 3 from 300 down to 3.

EX 6.8 Write a code fragment that reads 10 integer values from the user and prints the highest value entered.

EX 6.9 Write a code fragment that determines and prints the number of times the character 'a' appears in a String object called name.

EX 6.10 Write a code fragment that prints the characters stored in a String object called str backward.

EX 6.11 Write a code fragment that prints every other character in a String object called word starting with the first character.

EX 6.12 Write a method called powersOfTwo that prints the first 10 powers of 2 (starting with 2). The method takes no parameters and doesn't return anything.

EX 6.13 Write a method called aAlarm that prints the string "Alarm!" multiple times on separate lines. The method should accept an integer parameter that specifies how many times the string is printed. Print an error message if the parameter is less than 1.

EX 6.14 Write a method called sum100 that returns the sum of the integers from 1 to 100, inclusive.

EX 6.15 Write a method called sumRange that accepts two integer parameters that represent a range. Issue an error message and return zero if the second parameter is less than the first. Otherwise, the method should return the sum of the integers in that range (inclusive).

EX 6.16 Write a method called countA that accepts a String parameter and returns the number of times the character 'A' is found in the string.

EX 6.17 Write a method called reverse that accepts a String parameter and returns a string that contains the characters of the parameter in reverse order. Note that there is a method in the String class that performs this operation, but for the sake of this exercise, you are expected to write your own.

## Programming Projects

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- PP 6.1 Design and implement an application that reads an integer value and prints the sum of all even integers between 2 and the input value, inclusive. Print an error message if the input value is less than 2. Prompt accordingly.
- PP 6.2 Design and implement an application that reads a string from the user and prints it one character per line.
- PP 6.3 Design and implement an application that produces a multiplication table, showing the results of multiplying the integers 1 through 12 by themselves.
- PP 6.4 Design and implement an application that prints the first few verses of the traveling song “One Hundred Bottles of Beer.” Use a loop such that each iteration prints one verse. Read the number of verses to print from the user. Validate the input. The following are the first two verses of the song:

    ```
    100 bottles of beer on the wall
    100 bottles of beer
    If one of those bottles should happen to fall
    99 bottles of beer on the wall

    99 bottles of beer on the wall
    99 bottles of beer
    If one of those bottles should happen to fall
    98 bottles of beer on the wall
    ```

- PP 6.5 Using the PairOfDice class from PP 4.7, design and implement an application that rolls a pair of dice 1000 times, counting the number of box cars (two sixes) that occur.
- PP 6.6 Using the Coin class defined in this chapter, design and implement a driver class called CountFlips whose main method flips a coin 100 times and counts how many times each side comes up. Print the results.
- PP 6.7 Create modified versions of the Stars program to print the following patterns. Create a separate program to produce each pattern. Hint: Parts b, c, and d require several loops, some of which print a specific number of spaces.
