The semicolon at the end of the first line is interpreted as a null statement and disconnects the while statement from the block that comes after it. To the compiler, this loop looks like this:

```
while (number <= 5);
```

This while loop will continue executing the null statement, which does nothing, forever. The program will appear to have “gone into space” because there is nothing to display screen output or show any activity.

# Don't Forget the Braces

If you write a loop that conditionally executes a block of statements, don't forget to enclose all of the statements in a set of braces. If the braces are accidentally left out, the while statement conditionally executes only the very next statement. For example, look at the following code.

```
int number = 1;
// This loop is missing its braces!
while (number <= 5)
    cout << "Hello ";
number = number + 1;
```

In this code, the body of the while loop ends with the cout statement. The statement that increases the value of number is not in the body of the loop, so the value of number remains 1, and the loop test condition remains true forever. The loop will print “Hello” over and over again, until the user stops the program.

# Don't Confuse = with ==

Another common pitfall with loops is accidentally using the = operator when you intend to use the == operator. The following is an infinite loop because the test expression assigns 1 to remainder each time it is evaluated rather than testing if remainder is equal to 1:

```
while (remainder = 1) // Error: Notice the assignment.
{
    cout << "Enter a number: ";
    cin >> num;
    remainder = num % 2;
}
```

Remember, any nonzero value is evaluated as true.

# Programming Style and the while Loop

It's possible to create loops that look like this:

```
while (number <= 5) { cout << "Hello "; number = number + 1; }
```

Avoid this style of programming, however. The programming layout style you should use with the while loop is similar to that of the if statement:

+   If there is only one statement repeated by the loop, it should appear on the line after the while statement and be indented one level.

+   If the loop repeats a block of statements, the block should begin on the line after the while statement, and each line inside the braces should be indented.

In general, you'll find a similar layout style being used with the other types of loops presented in this chapter.