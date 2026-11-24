```
while (inFile)
{
   if (currChar == '=' &&  // Test for !=
       prevChar == '!')
           count++;        // Increment counter
   prevChar = currChar;    // Update previous value to current
   inFile.get(currChar);   // Get next value
}
cout << count << " != operators were found." << endl;
return 0;
}
```

File myfile.dat:

```
<= !!! ==' ]= | =!
```

Output:

![](bbox=[0.058, 0.4, 0.83, 0.46])

Study this loop carefully, because it's going to come in handy. There are many problems in which you must keep track of the last value read in addition to the current value.

# SOFTWARE MAINTENANCE CASE STUDY: Making a Program General

MAINTENANCE TASK: In Chapter 5, we updated program Mortgage to read from the keyboard and take interest rates as either decimals or percentages. Several friends are currently using the program and one has asked if it could be modified to give the total amount of interest paid over the term of the loan. Now that you know about loops, you can enclose the program in a loop. A negative loan amount doesn't make any sense, so let's use a negative value to end the program.

You realize that what started out as a program to help your parents has turned into a general-purpose program to handle loans of many kinds. Rather than modify program Mortgage, you decide to create a new program called LoanPayments based on program Mortgage. The original functionality will remain, the total amount of interest over the period of the loan will be shown, and the user can continue entering values.

CHANGES: Because you worked on the program so recently, you do not need to study a listing. The following changes will be required:

+   - Change the name of the program and update its documentation.
+   - Update the prompt to say that a negative loan amount ends the program.
+   - Calculate the total amount of interest.
+   - Print the total amount of interest.
+   - Enclose the whole program within a loop.