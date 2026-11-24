
value of (y2 – y1)^2, pow can still help you. The key is that you need to pass the appropriate parameters to a function when you call it, to help you solve whatever problem you have.

Clearly, all of the functions shown in this section can be used in many different contexts to solve many different problems, so long as the programmer calls them appropriately for the task at hand.

## 6.10 Types of Errors

Now that we’ve looked at several example programs, it’s important to know the types of mistakes we can make. We can categorize them in three ways:

- 1) Compile-Time Error: This is when your program doesn’t use the proper syntax, meaning that you have NOT followed the rules of the C programming language. When this occurs, when you attempt to compile, a set of error messages will be produced by the compiler. Here is an example of error messages from a compiler.

| Line | In function 'main' |
| :--- | :--- |
| 11 | missing terminating " character |
| 12 | syntax error before ';' token |

This error message was received for the following line, which was created by deleting the second double quote from the 11th line of the previous program.

```
printf("Enter the coordinates of the first point.\n");
```

Note that the error message indicates on which line the error was detected. Sometimes this line number and the error message are misleading because the error occurred earlier, but because the compiler can’t read your mind, it reports the first spot in the file that definitely has an error. In this particular instance, the error message is spot on: all that is wrong is that a terminating double quote character is missing.

Generally, if a compilation error occurs, the programmer must look at the surrounding lines of the error and see if he can find what he did wrong, using the printed error message as a clue.

- 2) Run-Time Error: Your program compiles, but when it runs, in certain cases it terminates abruptly, which is also known as crashing. An example of this would be a program that attempted to divide by zero while running, or if an ampersand was missing in a scanf.

What is particularly frustrating about run-time errors is that they don’t always occur. Your program may run properly and finish fifty times, and then on the 51st time, it may crash. Once one error is discovered, it's important to remember the input case that caused the run-time error so that it can be reproduced and eventually fixed. Knowing which input case caused the run-time error allows the programmer to determine which lines of code were run and what each variable was equal to when the error occurred.

- 3) Logical Error: Your program compiles and executes without abnormal termination, but does not always produce the desired results. These are the most common errors. Some step in the program is simply incorrect logically, causing the program to produce inaccurate answers in certain cases. These can only be tracked down by finding incorrect cases by hand, working through each step, and determining where in the program the first incorrect step was taken.

As an example, consider the following incorrect line of code that solves for one root in the quadratic equation:

```
double a = 1, b = 4, c = -21;
double x1 = (-b + sqrt(pow(b,2) - 4*a*c)) / 2*a;
printf("One root is %lf.\n", x1);
```

In running this segment of code, we find that the correct answer, 3 does print out.

But, upon trying the following case:

```
double a = 2, b = -5, c = -3;
double x1 = (-b + sqrt(pow(b,2) - 4*a*c)) / 2*a;
printf("One root is %lf.\n", x1);
```

This code prints out

One root is 12.000000.

Working out the problem by hand, you find out that the root that this code is supposed to produce is x = 3.

Upon further analysis, you realize that the numerator, 12 is being calculated correctly, but somehow, the denominator, which is supposed to be four, looks like it's actually one. Once you focus on this denominator, you realize that the end of the expression:

/2*a

divides the numerator by 2, but then afterwards, multiplies that result by 2, since the order of operations of division and multiplication are the same and we simply go left to right.

There are two possible corrections:

- (1) /(2*a)
- (2) /2/a

This is an example of a logical error and how to track one down. Notice that as long as you tried cases where a = 1, you would have never found this logical error. In fact, these are the most common cases to try. Typically, most bugs in programs are within the less common cases. It's very very important to create many diverse test cases for all of your programs so that you can catch logical errors that may not appear in typical cases.

## 6.11 Odds and Ends

### Increment and Decrement Operators

Assignment statements of the form

```
<var> = <var> + 1;
<var> = <var> - 1;
```

which add one or subtract one, respectively, from the value of a variable are so common that both have the following short-hand notation:

```
<var>++;
<var>--;
```

For example, to indicate adding one to the variable age, as was previously done, we could simply execute the following statement:

```
age++;
```

It's important to note that these two expressions:

```
age+1
age++
```

are NOT equivalent. The former does NOT change the value of age while the latter does.

To see this difference, consider the two following segments of code:

```
Segment 1
```

```
int age = 20;
printf("Next year I will be %d.\n", age+1);
printf("Now I am %d\n", age);
```

### Segment 2

```
int age = 20;
printf("Next year I will be %d.\n", age++);
printf("Now I am %d.\n", age);
```

The output of Segment 1 is

```
Next year I will be 21.
Now I am 20.
```

while the output of Segment 2 is

```
Next year I will be 20.
Now I am 21.
```

The reason for this difference is that when age++ gets printed out, the first thing that occurs is that age gets evaluated and printed, which is why 20 prints out. At the very end of the statement, age gets set to age+1, making it 21, so that when age is printed in the following statement, 21 is printed.

When age+1 gets printed, age never changes. The value of the variable age stays at 20 for both statements. What changes is that the value of two different expressions are printed.

Finally, it is possible to do increments and decrements BEFORE the full statement executes as in the examples below:

```
++age;
--age;
```

Both of these translate to the same long-hand:

```
age = age + 1;
age = age - 1;
```

The difference is when they are incorporated in a larger statement:

### Segment 3

```
int age = 20;
printf("Next year I will be %d.\n", ++age);
printf("Now I am %d.\n", age);
```

The output of this code segment is

```
Next year I will be 21.
Now I am 21.
```

Here, we increment age BEFORE we print its value, thus age = age+1 executes, changing age to 21, and THEN we print the value of age, which is 21 at this point.

Experienced C programmers enjoy embedding increment and decrement operators into larger statements, but as the previous example suggests, doing so introduces many opportunities for errors and confusion. A good recommendation for beginning programmers would be to use the increment and decrement operators only on single lines of code. These operators should also be used in the for loop, which will be introduced in two chapters.

### Note about the assignment operator

After an assignment statement is executed, the statement itself returns a value that is the exact same as the value the variable in the statement was set. Because of this rule, a cascading set of assignment statements is syntactically valid in C as follows:

```
int x = y = 0;
```

Also, the order in which this statement is executed is right to left, instead of the usual left to right, which is the case for all other operators. Thus, this statement first sets y to 0, after y = 0 executes. The result of this operation is a return value of 0, which is what x then gets set to.

As a second example, the output of the following segment of code

```
int x, y, z = 4;
x = y = z + 3;
printf("%x = %d, y = %d, z = %d\n\r", x, y, z);
is
x = 7, y = 7, z = 4
```

Namely, z+3 evaluates to 7 and y is set to 7. Since the value of the expression (y = z+3) is set at 7 as well, x is then set to 7.

### Character Literals and String Literals

The term literal refers to how to represent a single value of a particular type. Most of the literal values in our programs will either be int literals or double literals, which are simply expressed as regular numbers. Examples of int literals are 3, 9, 1232132323, and -9887. Examples of double literals are 3.14, 9.82321, and 19223.23.

To refer to a character literal, the character in question must be enclosed in single quotes. (Without the quotes, the compiler will think that the expression is the name of a variable.) Thus, a lowercase p is denoted as 'p'. Here are examples of other character literals: '9', '@', 'm', 'Q', '?', '^', and '\n'.
