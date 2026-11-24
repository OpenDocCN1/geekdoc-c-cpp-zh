# Flag-Controlled Loops

In flag-controlled loops, the Boolean flag variable must be initialized to true or false and then updated when the condition changes.

+   - Initialize the flag variable to true or false, as appropriate.
+   - Update the flag variable as soon as the condition changes.

In a flag-controlled loop, the flag variable essentially remains unchanged until it is time for the loop to end. Then the code detects some condition within the process being repeated that changes the value of the flag (through an assignment statement). Because the update depends on what the process does, sometimes we may have to design the process before we can decide how to update the condition.

# Designing the Process Within the Loop

Once we’ve selected the type of looping structure, we can fill in the details of the process. In designing the process, we first must decide what we want a single iteration to do. Assume for a moment that the process will execute only once. Which tasks must the process perform?

+   - What is the process being repeated?

To answer this question, we have to take another look at the problem statement. The definition of the problem may require the process to sum up data values or to keep a count of data values that satisfy some test. For example:

Count the number of integers in the file howMany.

This statement tells us that the process to be repeated is a counting operation. Here’s another example:

Read a stock price for each business day in a week and compute the average price.

In this case, part of the process involves reading a data value. We conclude from our knowledge of how an average is computed that this process must also involve summing the data values.

In addition to counting and summing, another common loop process is reading data, performing a calculation, and writing out the result. Many other