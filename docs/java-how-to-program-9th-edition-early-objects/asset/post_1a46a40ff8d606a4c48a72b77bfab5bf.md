
gram evaluates the loop-continuation test at the bottom of the loop (line 14). If the condition is true, the loop continues from the first body statement (line 12). If the condition is false, the loop terminates and the program continues with the next statement after the loop.

Figure 5.8 contains the UML activity diagram for the do...while statement. This diagram makes it clear that the loop-continuation condition is not evaluated until after the loop performs the action state at least once. Compare this activity diagram with that of the while statement (Fig. 4.4).

![](img/7bdfb16b216e105fe58410de9f72b932_200_0.png)

Fig. 5.8 | do...while repetition statement UML activity diagram.

It isn't necessary to use braces in the do...while repetition statement if there's only one statement in the body. However, many programmers include the braces, to avoid confusion between the while and do...while statements. For example,

```
while ( condition )
```

is normally the first line of a while statement. A do...while statement with no braces around a single-statement body appears as:

```
do
    statement
while ( condition );
```

which can be confusing. A reader may misinterpret the last line—while ( condition ); —as a while statement containing an empty statement (the semicolon by itself). Thus, the do...while statement with one body statement is usually written as follows:

```
do
{
    statement
} while ( condition );
```

**Good Programming Practice 5.2** Always include braces in a do...while statement. This helps eliminate ambiguity between the while statement and a do...while statement containing only one statement.

## 5.6 switch Multiple-Selection Statement

Chapter 4 discussed the if single-selection statement and the if...else double-selection statement. The switch multiple-selection statement performs different actions based on the possible values of a constant integral expression of type byte, short, int or char.

### GradeBook Class with switch Statement to Count A, B, C, D and F Grades

Figure 5.9 enhances class GradeBook from Chapters 3–4. The new version we now present not only calculates the average of a set of numeric grades entered by the user, but uses a switch statement to determine whether each grade is the equivalent of an A, B, C, D or F and to increment the appropriate grade counter. The class also displays a summary of the number of students who received each grade. Refer to Fig. 5.10 for sample inputs and outputs of the GradeBookTest application that uses class GradeBook to process a set of grades.

```
1 // Fig. 5.9: GradeBook.java
2 // GradeBook class uses switch statement to count letter grades.
3
4 import java.util.Scanner; // program uses class Scanner
5
6 public class GradeBook
7 {
8    // private String courseName; // name of course this GradeBook represents
9    // private int instance variables are initialized to 0 by default
10   private int total; // sum of grades
11   private int gradeCounter; // number of grades entered
12   private int aCount; // count of A grades
13   private int bCount; // count of B grades
14   private int cCount; // count of C grades
15   private int dCount; // count of D grades
16   private int fCount; // count of F grades
17
18   // constructor initializes courseName;
19   public GradeBook( String name )
20   {
21      courseName = name; // initializes courseName
22   } // end constructor
23
24   // method to set the course name
25   public void setCourseName( String name )
26   {
27      courseName = name; // store the course name
28   } // end method setCourseName
29
30   // method to retrieve the course name
31   public String getCourseName()
32 return courseName;
33 } // end method getCourseName
34
35 // display a welcome message to the GradeBook user
36 public void displayMessage()
37 {
38 // getCourseName gets the name of the course
39 System.out.printf( "Welcome to the grade book for\n%s\n!\n",
40 getCourseName() );
41 } // end method displayMessage
42
43 // input arbitrary number of grades from user
44 public void inputGrades()
45 {
46 Scanner input = new Scanner( System.in );
47
48 int grade; // grade entered by user
49
50 System.out.printf( "%s\n%s\n %s\n %s\n",
51 "Enter the integer grades in the range 0-100.",
52 "Type the end-of-file indicator to terminate input:",
53 "On UNIX/Linux/Mac OS X type <Ctrl> d then press Enter",
54 "On Windows type <Ctrl> z then press Enter" );
55
56 // loop until user enters the end-of-file indicator
57 while ( input.hasNext() )
58 {
59 grade = input.nextInt(); // read grade
60 total += grade; // add grade to total
61
62 // call method to increment appropriate counter
63 incrementLetterGradeCounter( grade );
64 } // end while
65
66 } // end method inputGrades
67
68 // add 1 to appropriate counter for specified grade
69 public void incrementLetterGradeCounter( int grade )
70 {
71 // determine which grade was entered
72 switch ( grade / 10 )
73 {
74 case 9: // grade was between 90
75 and 100, inclusive
76 ++aCount; // increment aCount
77 break; // necessary to exit switch
78
79 case 8: // grade was between 80 and 89
80 ++bCount; // increment bCount
81 break; // exit switch
83 case 7: // grade was between 70 and 79
84 ++cCount; // increment cCount
85 break; // exit switch
86
87 case 6: // grade was between 60 and 69
88 ++dCount; // increment dCount
89 break; // exit switch
90
91 default: // grade was less than 60
92 ++fCount; // increment fCount
93 break; // optional; will exit switch anyway
94 } // end switch
95 } // end method incrementLetterGradeCounter
96
97 // display a report based on the grades entered by the user
98 public void displayGradeReport()
99 {
100 System.out.printf( "%s\n", "Grade Report:" );
101
102 // if user entered at least one grade...
103 if ( gradeCounter != 0 )
104 {
105 // calculate average of all grades entered
106 double average = ( double ) total / gradeCounter;
107
108 // output summary of results
109 System.out.printf( "Total of the %d grades entered is %d\n",
110 gradeCounter, total );
111 System.out.printf( "Class average is %.2f\n", average );
112 System.out.printf( "%s\n%s\n%s\n%s\n%s\n%s\n%s\n%s\n",
113     "Number of students who received each grade:",
114     "A: ", aCount, // display number of A grades
115     "B: ", bCount, // display number of B grades
116     "C: ", cCount, // display number of C grades
117     "D: ", dCount, // display number of D grades
118     "F: ", fCount ); // display number of F grades
119 } // end if
120 else // no grades were entered, so output appropriate message
121 System.out.println( "No grades were entered" );
122 } // end method displayGradeReport
123 } // end class GradeBook
```

Fig. 5.9 | GradeBook class uses switch statement to count letter grades. (Part 3 of 3.)

Like earlier versions of the class, class GradeBook (Fig. 5.9) declares instance variable courseName (line 7) and contains methods setCourseName (lines 24–27), getCourseName (lines 30–33) and displayMessage (lines 36–41), which set the course name, store the course name and display a welcome message to the user, respectively. The class also contains a constructor (lines 18–21) that initializes the course name.

Class GradeBook also declares instance variables total (line 9) and gradeCounter (line 10), which keep track of the sum of the grades entered by the user and the number of grades entered, respectively. Lines 11–15 declare counter variables for each grade category. Class GradeBook maintains total, gradeCounter and the five letter-grade counters as instance variables so that they can be used or modified in any of the class’s methods. The class’s constructor (lines 18–21) sets only the course name, because the remaining seven instance variables are ints and are initialized to 0 by default.

Class GradeBook (Fig. 5.9) contains three additional methods—inputGrades, incrementLetterGradeCounter and displayGradeReport. Method inputGrades (lines 44–66) reads an arbitrary number of integer grades from the user using sentinel-controlled repetition and updates instance variables total and gradeCounter. This method calls method incrementLetterGradeCounter (lines 69–95) to update the appropriate letter-grade counter for each grade entered. Method displayGradeReport (lines 98–122) outputs a report containing the total of all grades entered, the average of the grades and the number of students who received each letter grade. Let’s examine these methods in more detail.

### Method inputGrades

Line 48 in method inputGrades declares variable grade, which will store the user’s input. Lines 50–54 prompt the user to enter integer grades and to type the end-of-file indicator to terminate the input. The end-of-file indicator is a system-dependent keystroke combination which the user enters to indicate that there’s no more data to input. In Chapter 17, Files, Streams and Object Serialization, we’ll see how the end-of-file indicator is used when a program reads its input from a file.

```
On UNIX/Linux/Mac OS X systems, end-of-file is entered by typing the sequence <Ctrl> d
```

on a line by itself. This notation means to simultaneously press both the Ctrl key and the d key. On Windows systems, end-of-file can be entered by typing

```
<Ctrl> z
```

[Note: On some systems, you must press Enter after typing the end-of-file key sequence. Also, Windows typically displays the characters ^Z on the screen when the end-of-file indicator is typed, as shown in the output of Fig. 5.10]

**Portability Tip 5.1** The keystroke combinations for entering end-of-file are system dependent.

The while statement (lines 57–65) obtains the user input. The condition at line 57 calls Scanner method hasNext to determine whether there’s more data to input. This method returns the boolean value true if there’s more data; otherwise, it returns false. The returned value is then used as the value of the condition in the while statement. Method hasNext returns false once the user types the end-of-file indicator.

Line 59 inputs a grade value from the user. Line 60 adds grade to total. Line 61 increments gradeCounter. The class’s displayGradeReport method uses these values to compute the average of the grades. Line 64 calls the class’s incrementLetterGradeCounter method (declared in lines 69–95) to increment the appropriate letter-grade counter based on the numeric grade entered.

### Method incrementLetterGradeCounter

Method incrementLetterGradeCounter contains a switch statement (lines 72–94) that determines which counter to increment. We assume that the user enters a valid grade in
