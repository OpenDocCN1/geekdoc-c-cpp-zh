
This question usually can be answered through a close examination of the problem statement. The following table lists some examples:

| Key Phrase in Problem Statement | Termination Condition |
|---|---|
| "Sum 365 temperatures" | The loop ends when a counter reaches 365 (count-controlled loop). |
| "Process all the data in the file" | The loop ends when EOF occurs (EOF-controlled loop). |
| "Process until ten odd integers have been read" | The loop ends when ten odd numbers have been input (event counter). |
| "The end of the data is indicated by a negative test score" | The loop ends when a negative input value is encountered (sentinel-controlled loop). |

Now we need statements that make sure the loop gets started correctly and statements that allow the loop to reach the termination condition. At this point, we ask the next two questions:

- How should the condition be initialized?
- How should the condition be updated?

The answers to these questions depend on the type of termination condition.

## Count-Controlled Loops

If the loop is count controlled, we initialize the condition by giving the loop control variable an initial value. For count-controlled loops in which the loop control variable is also an iteration counter, the initial value is usually 1. If the process requires the counter to run through a specific range of values, the initial value should be the lowest value in that range.

The condition is updated by increasing the value of the counter by 1 for each iteration. (Occasionally, you may come across a problem that requires a counter to count from some value down to a lower value. In this case, the initial value is the greater value, and the counter is decremented by 1 for each iteration.) So, for count-controlled loops that use an iteration counter, these are the answers to the key questions:

- Initialize the iteration counter to 1.
- Increment the iteration counter at the end of each iteration.

If the loop is controlled by a variable that is counting an event within the loop, the control variable is usually initialized to 0 and is incremented each time the event occurs. For count-controlled loops that use an event counter, these are the answers to the key questions:

- Initialize the event counter to 0.
- Increment the event counter each time the event occurs.

## Sentinel-Controlled Loops

In sentinel-controlled loops, a priming read may be the only initialization necessary. If the source of input is a file rather than the keyboard, it may also be necessary to open the file in preparation for reading. To update the condition, a new value is read at the end of each iteration. So, for sentinel-controlled loops, we answer our key questions this way:

- Open the file, if necessary, and input a value before entering the loop (priming read).
- Input a new value for processing at the end of each iteration.

## EOF-Controlled Loops

EOF-controlled loops require the same initialization as sentinel-controlled loops. You must open the file, if necessary, and perform a priming read. Updating the loop condition happens implicitly; the stream state is updated to reflect success or failure every time a value is input. However, if the loop doesn't read any data, it can never reach EOF; thus updating the loop condition means the loop must keep reading data.

## Flag-Controlled Loops

In flag-controlled loops, the Boolean flag variable must be initialized to true or false and then updated when the condition changes.

- Initialize the flag variable to true or false, as appropriate.
- Update the flag variable as soon as the condition changes.

In a flag-controlled loop, the flag variable essentially remains unchanged until it is time for the loop to end. Then the code detects some condition within the process being repeated that changes the value of the flag (through an assignment statement). Because the update depends on what the process does, sometimes we may have to design the process before we can decide how to update the condition.

## Designing the Process Within the Loop

Once we've selected the type of looping structure, we can fill in the details of the process. In designing the process, we first must decide what we want a single iteration to do. Assume for a moment that the process will execute only once. Which tasks must the process perform?

- What is the process being repeated?

To answer this question, we have to take another look at the problem statement. The definition of the problem may require the process to sum up data values or to keep a count of data values that satisfy some test. For example:

> Count the number of integers in the file howMany.

This statement tells us that the process to be repeated is a counting operation. Here's another example:

> Read a stock price for each business day in a week and compute the average price.

In this case, part of the process involves reading a data value. We conclude from our knowledge of how an average is computed that this process must also involve summing the data values.

In addition to counting and summing, another common loop process is reading data, performing a calculation, and writing out the result. Many other operations can appear in looping processes. We've mentioned only the simplest here; we look at some other processes later on.

After we've determined the operations to be performed if the process is executed only once, we design the parts of the process that are necessary for it to be repeated correctly. We often have to add some steps to account for the fact that the loop executes more than once. This part of the design typically involves initializing certain variables before the loop and then reinitializing or updating them before each subsequent iteration, and it leads to our next two questions:

- How should the process be initialized?
- How should the process be updated?

For example, if the process within a loop requires that several different counts and sums be performed, each must have its own statements to initialize variables, increment counting variables, or add values to sums. Just deal with each counting or summing operation by itself—that is, first write the initialization statement, and then write the incrementing or summing statement. After you've done this for one operation, go on to the next.

## The Loop Exit

When the termination condition occurs and the flow of control passes to the statement following the loop, the variables used in the loop still contain values. If the cin stream has been used, the reading marker has also been left at some position in the stream. Or maybe an output file has new contents. If these variables or files are used later in the program, the loop must leave them in an appropriate state. Thus the final step in designing a loop is answering this question:

- What is the state of the program on exiting the loop?

To answer this question, we have to consider the consequences of our design and double-check its validity. For example, suppose we've used an event counter and that later processing depends on the number of events. It's important to make sure (with an algorithm walk-through) that the value left in the counter is the exact number of events—that it is not off by 1. Off-by-one bugs are sometimes referred to as OBOBs.

Look at this code segment:

```
commaCount = 1; // This code is incorrect
cin.get(inChar);
while (inChar != '\n')
{
    if (inChar == ',')
        commaCount++;
    cin.get(inChar);
}
cout << commaCount << endl;
```

This loop reads characters from an input line and counts the number of commas on the line. However, when the loop terminates, commaCount equals the actual number of commas plus 1 because the loop initializes the event counter to 1 before any events take place. By determining the state of commaCount at loop exit, we've detected a flaw in the initialization. commaCount should be initialized to 0.

Designing correct loops depends as much on experience as it does on the application of design methodology. At this point, you may want to read through the Problem-Solving Case Study at the end of the chapter to see how the loop design process is applied to a real problem.

### QUICK CHECK

- 6.4.1 Which type of loop would you use to read a file of drivers' license numbers until a specific number is input? (pp. 263–264)
- 6.4.2 Write the initialization and update portions for the termination condition of the loop in Question 6.3.5. The variable found becomes true when the int variable inData contains 0. The count starts at 1 and is incremented in each iteration. (pp. 263–264)
- 6.4.3 What are the seven points to consider in designing a loop? (p. 263)
- 6.4.4 Write a loop that will count the number of lines of an input file named inFile. Assume that you have the variable inChar of type char used to store the current character in the file and lineCount of type int to keep track of the number of lines. (pp. 265–266)

## 6.5 Nested Logic

In Chapter 5, we described nested If statements. It's also possible to nest While statements. Both While and If statements contain statements and are themselves statements. As a consequence, the body of a While statement or the branch of an If statement can contain other While and If statements. By nesting, we can create complex control structures.

Suppose we want to extend our code for counting commas on one line, repeating it for all the lines in a file. We want an EOF-controlled loop around it:

```
cin.get(inChar); // Initialize outer loop
while (cin) // Outer loop test
{
    commaCount = 0; // Initialize inner loop
    // (Priming read is taken care of
    // by outer loop's priming read)
    while (inChar != '\n') // Inner loop test
    {
        if (inChar == ',')
            commaCount++;
        cin.get(inChar); // Update inner termination condition
    }
    cout << commaCount << endl;
    cin.get(inChar); // Update outer termination condition
}
```

In this code, we omitted the priming read for the inner loop. The priming read for the outer loop has already “primed the pump.” It would be a mistake to include another priming read just before the inner loop, because the character read by the outer priming read would be destroyed before we could test it.

Let's examine the general pattern of a simple nested loop. The dots represent places where the processing and update may take place in the outer loop.
