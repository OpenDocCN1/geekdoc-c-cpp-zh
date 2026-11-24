
Suppose we want to extend our code for counting commas on one line, repeating it for all the lines in a file. We put an EOF-controlled loop around it:

```
cin.get(inChar);        // Initialize outer loop
while (cin)             // Outer loop test
{
    commaCount = 0;     // Initialize inner loop
                        // (Priming read is taken care of
                        // by outer loop's priming read)
    while (inChar != '\n')  // Inner loop test
    {
        if (inChar == ',')
            commaCount++;
        cin.get(inChar);    // Update inner termination condition
    }
    cout << commaCount << endl; // Update outer termination condition
    cin.get(inChar);
}
```

In this code, we omitted the priming read for the inner loop. The priming read for the outer loop has already “primed the pump.” It would be a mistake to include another priming read just before the inner loop, because the character read by the outer priming read would be destroyed before we could test it.

Let's examine the general pattern of a simple nested loop. The dots represent places where the processing and update may take place in the outer loop.

![](img/2f70687b46b1c97cd2f65c31b526af4b_298_0.png)

Notice that each loop has its own initialization, test, and update operation. It’s possible for an outer loop to do no processing other than to execute the inner loop repeatedly. Conversely, the inner loop might be just a small part of the processing done by the outer loop; there could be many statements preceding or following the inner loop.

Let's look at another example. For nested count-controlled loops, the pattern looks like this (where outCount is the counter for the outer loop, inCount is the counter for the inner loop, and limit1 and limit2 are the number of times each loop should be executed):

```
outCount = 1;
while (outCount <= limit1)
{
    :
    inCount = 1;    // Initialize inner loop counter
    while (inCount <= limit2)
    {
        :
        inCount++;    // Increment inner loop counter
    }
    :
    outCount++;    // Increment outer loop counter
}
```

Here, both the inner and outer loops are count-controlled loops, but the pattern can be used with any combination of loops.

The following program shows a count-controlled loop nested within an event-controlled loop. The outer loop inputs an integer value telling how many asterisks to print out across a row of the screen.

![](img/2f70687b46b1c97cd2f65c31b526af4b_299_0.png)

Output:

```
Enter the number of stars: 'Q' ends the program.
3
***
Enter the number of stars: 'Q' ends the program.
5
*****
Enter the number of stars: 'Q' ends the program.
1
*
Enter the number of stars: 'Q' ends the program.
Q
Goodbye
```

To see how this code works, let's trace its execution with the data values shown in the sample session. Notice that the event that controls the loop is the keying of a letter when cin expects a number. This puts the input stream into the fail state, returning false when tested.

We'll keep track of the variables starCount and loopCount, as well as the logical expressions. To do so, we've numbered each line within the loops (except those containing only a left or right brace). As we trace the program, we indicate the first execution of line 3 by 3.1, the second by 3.2, and so on. Each loop iteration is enclosed by a large brace, and true and false are abbreviated as T and F (see TABLE 6.1).

Because starCount and loopCount are variables, their values remain the same until they are explicitly changed, as indicated by the repeating values in Table 6.1. The values of the logical expressions cin and loopCount <= starCount exist only when the test is made. We indicate this fact with dashes in those columns at all other times.

## Designing Nested Loops

To design a nested loop, we begin with the outer loop. The process being repeated includes the nested loop as one of its steps. Because that step is more complex than a single statement, our functional decomposition methodology tells us to make it a separate module. We can come back to it later and design the nested loop just as we would any other loop.

For example, here's the design process for the preceding code segment:

- 1. What is the condition that ends the loop? 'Q' entered.
- 2. How should the condition be initialized? A priming read should be performed before the loop starts.
- 3. How should the condition be updated? An input statement should occur at the end of each iteration.
- 4. What is the process being repeated? Using the value of the current input integer, the code should print that many asterisks across one output line.
- 5. How should the process be initialized? No initialization is necessary.
- 6. How should the process be updated? A sequence of asterisks is output and then a newline character is output. There are no counter variables or sums to update.
- 7. What is the state of the program on exiting the loop? The cin stream is in the fail state (because the program encountered a letter when an integer was expected), starCount contains the last integer read from the input stream, and the rows of asterisks have been printed along with a concluding message.

From the answers to these questions, we can write this much of the algorithm:

```
Read starCount
WHILE Stream okay
    Print starCount asterisks
    Output newline
    Prompt
    Read starCount
Print "Goodbye"
```

TABLE 6.1 Code Trace

| Statement | starCount | loopCount | cin | loopCount <= starCount | Output |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.1 | 3 | — | — | — | — |
| 2.1 | 3 | — | T | — | — |
| 3.1 | 3 | 1 | — | — | — |
| 4.1 | 3 | 1 | — | T | — |
| 5.1 | 3 | 1 | — | — | * |
| 6.1 | 3 | 2 | — | — | — |
| 4.2 | 3 | 2 | — | T | — |
| 5.2 | 3 | 2 | — | — | * |
| 6.2 | 3 | 3 | — | — | — |
| 4.3 | 3 | 3 | — | T | — |
| 5.3 | 3 | 3 | — | — | * |
| 6.3 | 3 | 4 | — | — | — |
| 4.4 | 3 | 4 | — | F | — |
| 7.1 | 3 | 4 | — | — | \n (newline) |
| 8.1 | 3 | 4 | — | — | (Prompt) |
| 9.1 | 1 | 4 | — | — | — |
| 2.2 | 1 | 4 | T | — | — |
| 3.2 | 1 | 1 | — | — | — |
| 4.5 | 1 | 1 | — | T | — |
| 5.4 | 1 | 1 | — | — | * |
| 6.4 | 1 | 2 | — | — | — |
| 4.6 | 1 | 2 | — | F | — |
| 7.2 | 1 | 2 | — | — | \n (newline) |
| 8.2 | 1 | 2 | — | — | (Prompt) |
| 9.2 | 1 | 2 | — | — | -- (null operation) |
| 2.3 | 1 | 2 | F | — | — |
| 10.1 | 1 | 2 | — | — | Goodbye |

After designing the outer loop, it's obvious that the process in its body (printing a sequence of asterisks) is a complex step that requires us to design an inner loop. So we repeat the methodology for the corresponding lower-level module:

- 1. What is the condition that ends the loop? An iteration counter exceeds the value of starCount.
- 2. How should the condition be initialized? The iteration counter should be initialized to 1.
- 3. How should the condition be updated? The iteration counter is incremented at the end of each iteration.
- 4. What is the process being repeated? The code should print a single asterisk on the standard output device.
- 5. How should the process be initialized? No initialization is needed.
- 6. How should the process be updated? No update is needed.
- 7. What is the state of the program on exiting the loop? A single row of asterisks has been printed, the writing marker is at the end of the current output line, and loopCount contains a value one greater than the current value of starCount.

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
  Print blackRows
  Increment loopCount
```
