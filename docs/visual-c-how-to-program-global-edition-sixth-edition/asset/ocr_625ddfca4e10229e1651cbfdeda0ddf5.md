```
// if user entered at least one grade...
if (gradeCounter != 0)
{
   // calculate average of all grades entered
   double average = (double) total / gradeCounter;

   // output summary of results
   Console.Writeline(
      $"Total of the {gradeCounter} grades entered is {total1}");
   Console.Writeline("SClass average is {average:F}");
   Console.Writeline("%nNumber of students who received each grade:");
   Console.Writeline("S{a}: {aCount}"); // display number of A grades
   Console.Writeline("S{b}: {bCount}"); // display number of B grades
   Console.Writeline("S{c}: {cCount}"); // display number of C grades
   Console.Writeline("S{d}: {dCount}"); // display number of D grades
   Console.Writeline("S{f}: {fCount}"); // display number of F grades
}
else // no grades were entered, so output appropriate message
{
   Console.Writeline("No grades were entered");
}
}
```

```
Enter the integer grades in the range 0-100.
Type <Ctrl> z and press Enter to terminate input:
99
92
45
57
63
72
76
85
90
100
^Z
Grade Report:
Total of the 10 grades entered is 778
Class average is 77.80
Number of students who received each grade:
A: 4
A-: 1
B: 4
C: 2
D: 1
F: 2
```

# Fig. 6.9 | Using a switch statement to count letter grades. (Part 3 of 3).

Lines 9 and 10 declare and initialize to 0 local variables total1 and gradeCounter to keep track of the sum of the grades entered by the user and the number of grades entered, respectively. Lines 11–15 declare and initialize to 0 counter variables for each grade category. The Main method has two key parts. Lines 21–52 read an arbitrary number of integer grades from the user using sentinel-controlled iteration, update variables total1 and