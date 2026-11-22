Another common pitfall with loops is accidentally using the = operator when you intend to use the == operator. The following loop is an infinite loop because the test expression assigns 1 to remainder each time it is evaluated instead of testing whether remainder is equal to 1.

```
while (remainder = 1) // Error: Notice the assignment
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
while (number < 5) { cout << "Hello\n"; number++; }
```

Avoid this style of programming. The programming style you should use with the while loop is similar to that of the if statement:

+   • If there is only one statement repeated by the loop, it should appear on the line after the while statement and be indented one additional level.
+   • If the loop repeats a block, each line inside the braces should be indented.

This programming style should visually set the body of the loop apart from the surrounding code. In general, you'll find a similar style being used with the other types of loops presented in this chapter.

![](bbox=[0.63, 0.53, 0.7, 0.57])

# In the Spotlight:

# Designing a Program with a while Loop

A project currently underway at Chemical Labs, Inc. requires that a substance be continuously heated in a vat. A technician must check the substance's temperature every 15 minutes. If the substance's temperature does not exceed 102.5 degrees Celsius, then the technician does nothing. However, if the temperature is greater than 102.5 degrees Celsius, the technician must turn down the vat's thermostat, wait 5 minutes, and check the temperature again. The technician repeats these steps until the temperature does not exceed 102.5 degrees Celsius. The director of engineering has asked you to write a program that guides the technician through this process.

Here is the algorithm:

+   1. Prompt the user to enter the substance's temperature.
+   2. Repeat the following steps as long as the temperature is greater than 102.5 degrees Celsius:
+      a. Tell the technician to turn down the thermostat, wait 5 minutes, and check the temperature again.
+      b. Prompt the user to enter the substance's temperature.
+   3. After the loop finishes, tell the technician that the temperature is acceptable and to check it again in 15 minutes.