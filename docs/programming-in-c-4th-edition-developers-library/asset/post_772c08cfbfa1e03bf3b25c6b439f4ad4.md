
[Click here to view code image]()

```
Programming is fun.
And programming in C is even more fun.
```

As you will see from the next program example, it is not necessary to make a separate call to the `printf()` routine for each line of output. Study the program listed in Program 2.3 and try to predict the results before examining the output. (No cheating now!)

## Program 2.3 Displaying Multiple Lines of Output

[Click here to view code image]()

```
#include <stdio.h>
int main (void)
{
    printf ("Testing...\n...1\n...2\n...3\n");
    return 0;
}
```

### Program 2.3 Output

```
Testing...
...1
...2
...3
```

## Displaying the Values of Variables

The `printf()` routine is the most commonly used routine in this book. This is because it provides an easy and convenient means to display program results. Not only can simple phrases be displayed, but the values of *variables* and the results of computations can also be displayed. In fact, Program 2.4 uses the `printf()` routine to display the results of adding two numbers, namely 50 and 25.

## Program 2.4 Displaying Variables

[Click here to view code image]()

```
#include <stdio.h>
int main (void)
{
    int sum;
    sum = 50 + 25;
    printf ("The sum of 50 and 25 is %i\n", sum);
    return 0;
}
```

### Program 2.4 Output

```
The sum of 50 and 25 is 75
```

In Program 2.4, the first C program statement declares the variable sum to be of type integer. C requires that all program variables be declared before they are used in a program. The declaration of a variable specifies to the C compiler how a particular variable will be used by the program. This information is needed by the compiler to generate the correct instructions to store and retrieve values into and out of the variable. A variable declared as type int can only be used to hold integral values; that is, values without decimal places. Examples of integral values are 3, 5, -20, and 0. Numbers with decimal places, such as 3.14, 2.455, and 27.0, for example, are known as floating-point numbers.

The integer variable sum is used to store the result of the addition of the two integers 50 and 25. A blank line was intentionally left following the declaration of this variable to visually separate the variable declarations of the routine from the program statements; this is strictly a matter of style. Sometimes, the addition of a single blank line in a program can help to make the program more readable.

The program statement

```
sum = 50 + 25;
```

reads as it would in most other programming languages: The number 50 is added (as indicated by the plus sign) to the number 25, and the result is stored (as indicated by the assignment operator, the equal sign) in the variable sum.

The printf() routine call in Program 2.4 now has two items or arguments enclosed within the parentheses. These arguments are separated by a comma. The first argument to the printf() routine is always the character string to be displayed. However, along with the display of the character string, you might also frequently want to have the value of certain program variables displayed. In this case, you want to have the value of the variable sum displayed at the terminal after the characters The sum of 50 and 25 is are displayed. The percent character inside the first argument is a special character recognized by the `printf()` function. The character that immediately follows the percent sign specifies what type of value is to be displayed at that point. In the preceding program, the letter `i` is recognized by the `printf()` routine as signifying that an integer value is to be displayed.²

2. Note that `printf` also allows you to specify `%d` format characters to display an integer. This book consistently uses `%i` throughout the remaining chapters.

Whenever the `printf()` routine finds the `%i` characters inside a character string, it automatically displays the value of the next argument to the `printf()` routine. Because `sum` is the next argument to `printf()`, its value is automatically displayed after the characters “The sum of 50 and 25 is ” are displayed.

Now try to predict the output from Program 2.5.

## Program 2.5 Displaying Multiple Values

[Click here to view code image]()

```
#include <stdio.h>

int main (void)
{
   int value1, value2, sum;

   value1 = 50;
   value2 = 25;
   sum = value1 + value2;
   printf ("The sum of %i and %i is %i\n", value1, value2,
          sum);

   return 0;
}
```

### Program 2.5 Output

```
The sum of 50 and 25 is 75
```

The first program statement declares three variables called `value1`, `value2`, and `sum` all to be of type `int`. This statement could have equivalently been expressed using three separate declaratory statements as follows:

```
int value1;
int value2;
int sum;
```

After the three variables have been declared, the program assigns the value 50 to the variable value1 and then assigns 25 to value2. The sum of these two variables is then computed, and the result is assigned to the variable sum.

The call to the printf() routine now contains four arguments. Once again, the first argument, commonly called the format string, describes to the system how the remaining arguments are to be displayed. The value of value1 is to be displayed immediately following the display of the “The sum of” characters. Similarly, the values of value2 and sum are to be printed at the appropriate points, as indicated by the next two occurrences of the %i characters in the format string.

## Comments

The final program in this chapter (Program 2.6) introduces the concept of the comment. A comment statement is used in a program to document a program and to enhance its readability. As you will see from the following example, comments serve to tell the reader of the program—the programmer or someone else whose responsibility it is to maintain the program—just what the programmer had in mind when he or she wrote a particular program or a particular sequence of statements.

## Program 2.6 Using Comments in a Program

[Click here to view code image]()

```
/* This program adds two integer values
   and displays the results */

#include <stdio.h>

int main (void)
{
    // Declare variables
    int value1, value2, sum;

    // Assign values and calculate their sum
    value1 = 50;
    value2 = 25;
    sum = value1 + value2;

    // Display the result
    printf ("The sum of %i and %i is %i\n", value1, value2,
            sum);

    return 0;
}
```

```
The sum of 50 and 25 is 75
```

There are two ways to insert comments into a C program. A comment can be initiated by the two characters / and *. This marks the *beginning* of the comment. These types of comments have to be *terminated*. To end the comment, the characters * and / are used without any embedding spaces. All characters included between the opening /* and the closing */ are treated as part of the comment statement and are ignored by the C compiler. This form of comment is often used when comments span several lines in the program. The second way to add a comment to your program is by using two consecutive slash characters //. Any characters that follow these slashes up to the end of the line are ignored by the compiler.

In Program 2.6, four separate comment statements were used. This program is otherwise identical to Program 2.5. Admittedly, this is a contrived example because only the first comment at the head of the program is useful. (Yes, it is possible to insert so many comments into a program that the readability of the program is actually degraded instead of improved!)

The intelligent use of comment statements inside a program cannot be overemphasized. Many times, a programmer returns to a program that he coded perhaps only six months ago, only to discover to his dismay that he could not for the life of him remember the purpose of a particular routine or of a particular group of statements. A simple comment statement judiciously inserted at that particular point in the program might have saved a significant amount of time otherwise wasted on rethinking the logic of the routine or set of statements.

It is a good idea to get into the habit of inserting comment statements into the program as the program is being written or typed in. There are good reasons for this. First, it is far easier to document the program while the particular program logic is still fresh in your mind than it is to go back and rethink the logic after the program has been completed. Second, by inserting comments into the program at such an early stage of the game, you get to reap the benefits of the comments during the debug phase, when program logic errors are being isolated and debugged. A comment can not only help you read through the program, but it can also help point the way to the source of the logic mistake. Finally, I have yet to discover a programmer who actually enjoyed documenting a program. In fact, after you have finished debugging your program, you will probably not relish the idea of going back to the program to insert comments. Inserting comments while developing the program makes this sometimes-tedious task a bit easier to swallow.

This concludes this introductory chapter on developing programs in C. By now,
