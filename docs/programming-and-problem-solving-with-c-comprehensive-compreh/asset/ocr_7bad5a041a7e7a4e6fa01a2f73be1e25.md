# SOFTWARE MAINTENANCE CASE STUDY: Debug a Simple Program

MAINTENANCE TASK: Most of our maintenance problems have involved enhancing a program and then testing the changes. This time a friend came to you with a short program that just reads a file and for each line in the file prints a line number and the number of characters on the line—or at least that is what it is supposed to do. How can such a simple program not work? You agree to look at it.

The first step is to look at the input and the results, which your friend supplies. He has counted the number of characters on each line of test data: 61, 62, 60, 61, 59, 63, 54, 62, 29.

![](bbox=[0.15, 0.345, 0.85, 0.5])

![](bbox=[0.15, 0.52, 0.85, 0.7])

The next step is to determine what is correct and what is not. The first line number is correct, and the number of characters on each line seems okay. The rest of the line numbers are way off, and the number of lines at the bottom is off. But you notice what seems to be a pattern: Each incorrect line number is one more than the number of characters on the previous line, except for the last line, which is the same as the number of characters on the previous line. It looks as if the line counter and the letter counter are getting confused. Now we know where to begin our debugging. Let's examine the code line by line and isolate the interaction between the two counters.