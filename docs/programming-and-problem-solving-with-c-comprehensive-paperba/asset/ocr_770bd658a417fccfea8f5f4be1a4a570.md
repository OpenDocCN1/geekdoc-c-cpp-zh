+   4. What is the process being repeated? The code should print a single asterisk on the standard output device.

+   5. How should the process be initialized? No initialization is needed.

+   6. How should the process be updated? No update is needed.

+   7. What is the state of the program on exiting the loop? A single row of asterisks has been printed, the writing marker is at the end of the current output line, and loopCount contains a value one greater than the current value of starCount.

Now we can write the algorithm:

```
Read starCount
WHILE Stream okay
    Set loopCount = 1
    WHILE loopCount <= starCount
        Print "*"
        Increment loopCount
    Output newline
    Read starCount
Print "Goodbye"
```

Of course, nested loops themselves can contain nested loops (called doubly nested loops), which can also contain nested loops (triply nested loops), and so on. You can use this design process for any number of levels of nesting. The trick is to defer details by using the functional decomposition methodology—that is, focus on the outermost loop first and treat each new level of nested loop as a module within the loop that contains it.

It's also possible for the process within a loop to include more than one loop. For example, we rewrote the chessboard program earlier in this chapter using a loop. Now let's rewrite it again, this time using two loops nested within the outer loop. Here is the algorithm followed by the code.

```
Chessboard program
Set up whiteRow
Set up blackRow
Set loopCount to 0
WHILE loopCount < 4
    Print whiteRows
    Print blackRow
    Increment loopCount
```

```
Print whiteRows
Set loopCount2 to 0
WHILE loopCount2 < 5
    Print whiteRow
    Increment loopCount2
```