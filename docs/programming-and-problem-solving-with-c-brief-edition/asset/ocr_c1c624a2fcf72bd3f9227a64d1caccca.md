![](bbox=[0.16, 0.11, 0.86, 0.46])

The only module that is simple enough to code directly is GetHourlyRate. All of the other modules should be coded as functions. However, before we start to code these functions, we need to consider whether any problems might come up in the translation from pseudocode to C++. Two popular places where errors often lurk are complex input and mixed-mode arithmetic; both occur here.

Let's first look at the input, which occurs across several modules. The following table shows the variables in order in which they are read, the function in which the reads occur, the types of input statement to use, and the positions in which the reads leave the file. Recall that the stream input operator (>>) cannot be used with strings that might contain blanks.

| Variable | Module | Operator Used | Position of the Reading Pointer |
| :--- | :--- | :--- | :--- |
| hourlyRate | Main | >> | Only item read from keyboard |
| name | ProcessClients | getline | Pointer left at next line |
| address (two lines) | GetAndPrintAddress | getline | Pointer left at line following address |
| numberOfJobs | ProcessAClient | >> | Pointer left on same line |
| hours, minutes | ProcessAClient | >> | Pointer left on same line |
| name | ProcessClients | getline | Pointer left at next line |

We input hourlyRate from the keyboard, and the remaining input comes from the file. The name and address (two lines) are read, leaving the file pointer positioned at the beginning of the line following the address, ready to read the integer numberOfJobs. The three integer values (numberOfJobs, hours, and minutes) are read, skipping any extra blanks or lines that might be there. There is, however, a problem. Look at where the input operator leaves the file pointer after the last numeric read: at the blank or end of line (eoln) at