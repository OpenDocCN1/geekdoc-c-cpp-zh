
![](img/a1a2154f587bd7f1e80b604129fc955b_29_0.png)

In the next chapter, we'll look at some more complex examples of looping and flow control.

### MORE ABOUT SEMICOLONS

Unlike the test in an if statement or a while loop, you need to put a semicolon after the test in a do-while loop. This indicates the end of the loop code; in a while loop, the loop code doesn't end until the last statement inside the curly brackets.

Left A loop executes the same code multiple times until the loop test is false

## CHAPTER FOUR

### MORE ADVANCED FLOW CONTROL

For loops and case statements - more advanced ways of controlling the flow of a program

![](img/a1a2154f587bd7f1e80b604129fc955b_30_0.png)

A for loop allows you to initialise, test, and increment the variables associated with a loop from within the loop definition itself. A switch statement allows you to choose different actions depending on multiple different values of a variable.

The if statement and while loop described in the previous chapter are fairly simple control structures. In this chapter, we're going to look at a few more complex structures that can help to make your code shorter and reduce the amount of typing you need to do...

While the while loop we saw in the previous article is very useful, the for loop tends to be favoured by many programmers, as it puts all the logic controlling the loop in one place. Here's an example:

```
#include <stdio.h>
void main (void) {
int a;
for (a = 0; a < 5; a++)
{
printf ("a is equal to %d\n", a);
}
printf ("a is equal to %d and I've finished\n", a); }
```

### MULTIPLE INITIALISATIONS

You can initialise multiple variables in a for loop - just separate them by commas. So if you want to set two variables at the start of the loop, you can use for (a = 0, b = 1; <test>; <increment>)

This isn't all that different from a while loop, but all of the control for the loop lives in the round brackets after the for keyword. This contains three statements, separated by semicolons: in order, these are the initial condition, the test, and the increment.

a = 0 is the initial condition; the variable a is initialised to 0 at the start of the loop.

a < 5 is the test, just like in a while loop. This is checked on each iteration of the loop, and the loop code is only executed if the test evaluates to true; as soon as the test is false, execution continues after the curly bracket at the end of the loop code.

a++ is the increment; this is code which is executed at the end of each iteration of the loop, before the test is evaluated again. In this case, it adds 1 to a.

So when this for loop runs, what happens? First, a is set to 0. The test is then checked: is a (which is 0) less than 5? Yes it is, so the code inside the curly brackets is executed, and the value of `a` is printed. The output when the for loop runs is identical to that of the while loop in the previous chapter - they both do exactly the same thing. Finally, the increment is applied, meaning 1 is added to `a`.

The test is then repeated. If true, the loop code is executed again, and the increment is again applied; this repeats over and over until the test is false, at which point execution continues after the closing curly bracket.

In terms of what they do, for loops and while loops are pretty much identical; both wrap up a section of code you want to run more than once in some logic that controls how many times it runs. You can use whichever makes the most sense, or whichever looks tidiest to you!

### Switch statements

One thing that you quite often want to do is to test a variable against several values, and do different things based on each of them. You can do this with a set of nested if statements:

```
#include <stdio.h>
void main (void) {
int a = 0;
if (a == 0)
{
printf ("a is equal to 0\n");
}
else if (a == 1)
{
printf ("a is equal to 1\n");
}
else
{
printf ("a is greater than 1\n");
}
}
```

That does start to get pretty long-winded, though, so C provides a neater way of doing this, called a switch statement.

### MULTIPLE INCREMENTS

As with multiple initialisations, you can have multiple increments in a for loop, also separated by commas - for (a = 0; b = 1; <test>; a++, b *= 2). This is useful if there are two or more variables that change consistently while the loop runs.

```
#include <stdio.h>
void main (void) {
int a = 0;
switch (a) {
case 0 : printf ("a is equal to 0\n"); break;
case 1 : printf ("a is equal to 1\n"); break;
default : printf ("a is greater than 1\n");
}
}
```

This does exactly the same as the example above with multiple if statements, but is a lot shorter. So how does it work?

The opening line consists of the keyword switch, with the name of a variable in round brackets. This is the variable which will be tested against the various cases.

The body of the switch statement is a number of case statements. The variable a is compared against each case in turn; if it matches the value immediately after the word case, then the lines of code after the colon are executed.

The final case is just called default - every switch statement should include a default case as the final one in the list, and this is the code which is executed if none of the other cases match.

Notice that the last line in each case section is the word break - this is very important. The keyword break tells the compiler that you want to "break out" of the switch statement at this point; that is, to stop executing code inside the switch and to resume execution after the closing curly bracket. If you forget to include the break statements, every case after the one you wanted will execute as well as the one you wanted. Try it by compiling the code above and running it - you'll see the following in the terminal:

```
a is equal to 0
```

Now remove the two break statements, so the switch looks like:

```
switch (a) {
case 0 : printf ("a is equal to 0\n"); case 1 : printf ("a is equal to 1\n");
default : printf ("a is greater than 1\n");
}
```

and run it again - you'll now see:

```
a is equal to 0
a is equal to 1
a is greater than 1
```

Not what you expected! This is another common bug in C code - forgetting the break statements in your cases can result in very unexpected behaviour. But this can also be useful; programmers will sometimes structure a switch statement with code that they want to execute in multiple different cases, and deliberately leave out the break statements.

![](img/a1a2154f587bd7f1e80b604129fc955b_36_0.png)

### YOUR FAVOURITE LOOP...

All three types of loop in C - while, do-while and for - can be used in pretty much any situation where a loop is needed; choose whichever you like. Some people prefer to use one type of loop for everything; others pick and choose whichever looks tidiest for each circumstance. There are no wrong choices!

Left Don't forget the break statements at the end of each case in your switch statements!

### CONTINUE

The keyword continue can be used in a loop instead of break, but instead of breaking out of the loop, continue skips all the rest of the code in the current iteration, and returns to the test case at the start of the loop. Among other things, this can be useful to speed up your code.

### Leaving a loop early

The break statement has one other use; it can be used inside while and for loops to break out of them. Look at this example:

```
#include <stdio.h>
void main (void) {
int a = 5;

while (1) {
printf( "a is equal to %d\n", a); a++;
if (a == 5)
{
break;
}
}
printf ("a is equal to %d and I've finished", a); }
```

So we have a while loop in which the test is just the value 1; this is a non-zero value, and so is always true. If you enclose code inside curly brackets after a **while (1)** statement, the loop will never end; it will keep running forever. But in this case we have provided an alternative way to end the loop; we test the value of **a** inside the loop itself in an **if** statement, and if **a** is equal to 5, we call **break**. This causes the loop to end and execution to continue with the statement after the loop. A break statement like this can be useful to leave a loop early in the event of an error, for example.

That's about all you need to know about control flow in C; in the next chapter, we'll look at pointers, which are one of C's most useful and powerful features.

### ESSENTIALS

## CHAPTER FIVE

### POINTERS

Pointers - variables have addresses as well as names...

A declaration for a pointer to an integer variable - effectively an address containing an integer
