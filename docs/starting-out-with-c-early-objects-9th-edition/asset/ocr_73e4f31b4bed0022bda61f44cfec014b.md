# Program 5-25 (continued)

```
for (char letter = 'A'; letter <= 'Z'; letter++)
{
    SetConsoleTextAttribute (screen, color); // Set the color
    cout << letter << " " << endl; // Print the letter

    color +=2; // Choose next color
    if (color > 14)
        color = 10;

    Sleep(280); // Pause between characters to watch them appear
}
// Restore normal text attribute (i.e. white)
SetConsoleTextAttribute(screen, 7);
return 0;
}
```

There are three important things to remember when working with colors:

+   * Include the <windows.h> header file.
+   * Follow each cout statement with an endl.
+   * Always set the text color back to normal (i.e., white) before quitting.

# Review Questions and Exercises

# Fill-in-the-Blank

+   1. To ______ a value means to increase it by one.
+   2. To ______ a value means to decrease it by one.
+   3. When the increment or decrement operator is placed before the operand (or to the operand’s left), the operator is being used in ______ mode.
+   4. When the increment or decrement operator is placed after the operand (or to the operand’s right), the operator is being used in ______ mode.
+   5. The statement or block that is repeated is known as the ______ of the loop.
+   6. Each repetition of a loop is known as a(n) ______.
+   7. A loop that evaluates its test expression before each repetition is a(n) ______ loop.
+   8. A loop that evaluates its test expression after each repetition is a(n) ______ loop.
+   9. A loop that does not have a way of stopping is a(n) ______ loop.
+   10. A(n) ______ is a variable that “counts” the number of times a loop repeats.
+   11. A(n) ______ is a sum of numbers that accumulates with each iteration of a loop.