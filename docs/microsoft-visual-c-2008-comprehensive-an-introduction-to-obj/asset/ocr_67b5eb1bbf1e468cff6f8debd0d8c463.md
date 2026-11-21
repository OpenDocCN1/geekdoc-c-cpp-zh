# HANDLING Exceptions

You can handle Exceptions by placing them in a try block and then catching any Exceptions that are thrown from it.

# To add a try . . . catch block to your application:

+   1. Open the ExceptionsOnPurpose.cs file if it is not still open. Change the class name to ExceptionsOnPurpose2 and immediately save the file as ExceptionsOnPurpose2.cs.

+   2. In the Main() method, after the three variable declarations, enclose the next three statements in a try block as follows:

```
try
{
    Console.Write("Enter an integer ");
    answer = Convert.ToInt32(Console.ReadLine());
    result = answer / zero;
}
```

+   3. Following the try block (but before the statement that displays the answer), add a catch block that catches any thrown Exception and displays its Message property.

```
catch(Exception e)
{
    Console.WriteLine(e.Message);
}
```

+   4. Save the program and compile it. You should receive a compiler error that indicates that answer is an unassigned local variable. This error occurs at the last line of the program where answer is displayed. In the first version of this program, no such message appeared. However, now that the assignment to answer is within the try block, the compiler understands that an Exception might be thrown before a valid value is assigned to answer. To eliminate this problem, initialize answer at its declaration.

```
int answer = 0;
```

+   5. Compile and execute the program again. Figure 9-39 shows three executions. The values typed by the user are the same as in Figure 9-38. However, the results are different in several significant ways:
+   » No error message window appears (as in Figure 9-37).
+   » The error messages displayed are cleaner and “friendlier” than the automatically generated versions in Figure 9-38.
+   » The program ends normally in each case, with the answer value displayed in a user-friendly manner.