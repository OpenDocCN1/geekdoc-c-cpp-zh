
## FIGURE 2.16 Compiler Listing of a Program with Syntax Errors

```c
221 /* Converts distances from miles to kilometers. */
222
223 #include <stdio.h> /* printf, scanf definitions */
226 #define KMS_PER_MILE 1.609 /* conversion constant */
267
268 int
269 main(void)
270 {
271 double kms
272
273 /* Get the distance in miles. */
274 printf("Enter the distance in miles> ");
274 **** Semicolon added at the end of the previous source line
275 scanf("%lf", &miles);
**** Identifier "miles" is not declared within this scope
**** Invalid operand of address-of operator
276
277 /* Convert the distance to kilometers. */
278 kms = KMS_PER_MILE * miles;
**** Identifier "miles" is not declared within this scope
279
280 /* Display the distance in kilometers. */
281 printf("That equals %f kilometers.\n", kms);
282
283 return (0);
284 }
**** Unexpected end-of-file encountered in a comment
**** ")" inserted before end-of-file
```

The mistyped close-comment character sequence also causes multiple messages. Because any text is valid inside a comment, the compiler is unaware that there is a problem until it comes to the end of the source file without having encountered a } to end the program. After complaining about this unexpected turn of events (see line following line 284), it does what it can to correct the situation by closing the comment at the end of the source file text and adding a } to end the program properly.

Mistyping a close-comment sequence can cause errors that are very difficult to find. If the comment that is not correctly closed is in the middle of a program, the compiler will simply continue to treat program lines as comment text until it comes to the */ that closes the next comment. When you begin getting error messages that make you think your compiler isn't seeing part of your program, recheck your comments carefully. In the worst case, treating these executable statements as comments may not cause a syntax error—then the program will simply run incorrectly. Mistyping the open-comment sequence /* will make the compiler attempt to process the comment as a C statement, causing a syntax error.

Your strategy for correcting syntax errors should take into account the fact that one error can lead to many error messages. It is often a good idea to concentrate on correcting the errors in the declaration part of a program first. Then recompile the program before you attempt to fix other errors. Many of the other error messages will disappear once the declarations are correct.

Syntax errors are often caused by the improper use of quotation marks with format strings. Make sure that you always use a quote (") to begin and end a string.

- run-time error
- an attempt to perform
- an invalid operation,
- detected during
- program execution

## Run-Time Errors

Run-time errors may be detected and displayed by the computer during the execution of a program. A run-time error occurs when the program directs the computer to perform an illegal operation, such as dividing a number by zero. When a run-time error is discovered, the computer will stop executing your program and will display a diagnostic message that indicates the line where the error was detected.

The program in Fig. 2.17 compiles successfully, but should not run to completion if the first integer entered is greater than the second. In this case, integer division causes the value assigned to temp in line 271 to be zero. Using temp as a divisor in

## FIGURE 2.17 A Program with a Run-Time Error

```c
111 #include <stdio.h>
126
263 int
264 main(void)
265 {
266     int    first, second;
267     double temp, ans;
268

269     printf("Enter two integers> ");
270     scanf("%d%d", &first, &second);
271

272     temp = second / first;
273     ans = first / temp;
274     printf("The result is %.3f\n", ans);
275

276     return (0);
276 }
```

Enter two integers> 14 3
Arithmetic fault, divide by zero at line 272 of routine main

line 272 causes the divide by zero error shown. Some execution environments would not detect this error, but would run to completion with meaningless results.

## Undetected Errors

Many execution errors may not prevent a C program from running to completion, but they may simply lead to incorrect results. Therefore, it is essential that you predict the results your program should produce and verify that the actual output is correct.

A very common source of incorrect results in C programs is the input of a mixture of character and numeric data. Errors can be avoided if the programmer always keeps in mind scanf’s different treatment of the %c placeholder on the one hand and of the %d and %f placeholders on the other. We noted that scanf first skips any blanks and carriage returns in the input when a numeric value is scanned. In contrast, scanf skips nothing when it scans a character unless the %c placeholder is preceded by a blank.

Figure 2.18 shows what appears to be a minor revision to the start of function main for the supermarket coin value processor from Fig. 2.13. We have added an integer variable year, and we ask for a value of year before getting the user’s initials.

![](img/e2e5ec857f54673e4aa2136a3f11f564_117_0.png)

```c
int
main(void)
{
   char first, middle, last; /* input - 3 initials */
   int pennies, nickels; /* input - count of each coin type */
   int dimes, quarters; /* input - count of each coin type */
   int dollars; /* input - count of each coin type */
   int change; /* output - change amount */
   int total_dollars; /* output - dollar amount */
   int total_cents; /* total cents */
   int year; /* input - year */

   /* Get the current year. */
   printf( "Enter the current year and press return> " );
   scanf( "%d", &year);

   /* Get and display the customer's initials. */
   printf( "Type in 3 initials and press return> " );
   scanf( "%c%c%c", &first, &middle, &last);
   printf( "\n%s%s%s, please enter your coin information for %d.\n",
      first, middle, last, year);
   ...
```

If the user types in 2015 and then the letters `BMC`, we would expect the second call to `printf` to display the message

```
BM, please enter your coin information for 2015.
```

Instead, it displays a blank line followed by

```
BM, please enter your coin information for 2015.
```

To understand why, let's examine the status of memory at the time of the call to `printf`.

| year | first | middle | last |
| :--- | :--- | :--- | :--- |
| 2015 | \n | B | M |

The value of `year` is correct, but the three characters stored are not `'B'`, `'M'`, `'C'`, but `'\n'`, `'B'`, and `'M'`. The `\n` in `first` is the character that results from the user pressing the `<Enter>` key after entering the number 2015. The scan of 2015 stopped at this character, so it was the first character processed by the statement

```
scanf("%c%c%c", &first, &middle, &last);
```

Because the letter `C` was not yet scanned, it will be scanned during the next `scanf` call. This will lead to further problems. The statement

```
scanf("%d", &dollars);
```

does not copy a value into `dollars` because the next character to scan is `c`, which is not a digit character. Consequently, `dollars` will retain whatever value it happens to have. The same is true for variables `quarters`, `dimes`, `nickels`, and `pennies`, and, therefore, the results displayed by the program will be meaningless.

One simple way to repair the program would be to insert a space before the first `%c` placeholder. Then `scanf` will skip spaces (including carriage returns) before scanning a character.

```
scanf(" %c%c%c", &first, &middle, &last);
```

Figure 2.19 shows another error that may or may not cause the program to abort with a run-time error message. The programmer has left out the `&` (address-of) operators on the variables in the call to `scanf`. Because `scanf` does not know where to find `first` and `second`, it is unable to store in them the values entered by the user. In this instance, if the program runs to completion, it will use whatever “garbage” values were originally in the memory locations named `first` and `second`.

## Logic Errors

Logic errors occur when a program follows a faulty algorithm. Because logic errors usually do not cause run-time errors and do not display error messages, they are very difficult to detect. The only sign of a logic error may be incorrect program output. You can detect logic errors by testing the program thoroughly,
