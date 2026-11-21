Line 49 indicates that the while statement should continue looping (also called iterating) as long as gradeCounter’s value is less than or equal to 10. While this condition remains true, the while statement repeatedly executes the statements between the braces that delimit its body (lines 49–56).

Line 51 displays the prompt “Enter grade: ”. This line corresponds to the pseudocode statement “Prompt the user to enter the next grade.” Line 53 reads the grade entered by the user and assigns it to variable grade. This line corresponds to the pseudocode statement “Input the next grade.” Line 54 adds the new grade entered by the user to the total and assigns the result to total, which replaces its previous value.

Line 55 adds 1 to gradeCounter to indicate that the program has processed the current grade and is ready to input the next grade from the user. Incrementing gradeCounter eventually causes gradeCounter to exceed 10. At that point the while loop terminates because its condition (line 49) becomes false.

When the loop terminates, line 59 performs the averaging calculation and assigns its result to the variable average. Line 62 displays the text “Total of all 10 grades is ” followed by variable total’s value. Line 63 then displays the text “Class average is ” followed by variable average’s value. Member function determineClassAverage then returns control to the calling function (i.e., main in Fig. 4.10).

# Demonstrating Class GradeBook

Figure 4.10 contains this application’s main function, which creates an object of class GradeBook and demonstrates its capabilities. Line 9 of Fig. 4.10 creates a new GradeBook object called myGradeBook. The string in line 9 is passed to the GradeBook constructor (lines 9–12 of Fig. 4.9). Line 11 of Fig. 4.10 calls myGradeBook’s member function displayMessage to welcome the user. Line 12 then calls myGradeBook’s member function determineClassAverage to allow the user to enter 10 grades, for which the member function then calculates and prints the average—the member function performs the algorithm shown in the pseudocode of Fig. 4.7.

```
// Fig. 4.10: fig04_10.cpp
// Create a GradeBook object and invoke its determineClassAverage function.
#include "GradeBook.h" // include definition of class GradeBook

int main()
{
   // create GradeBook object myGradeBook and
   // pass course name to constructor
   GradeBook myGradeBook( "CS101 C++ Programming" );

   myGradeBook.displayMessage(); // display welcome message
   myGradeBook.determineClassAverage(); // find average of 10 grades
} // end main
```

![](bbox=[0.11, 0.83, 0.88, 0.89])

Fig. 4.10 | Class average problem using counter-controlled repetition: Creating a GradeBook object (Fig. 4.8–Fig. 4.9) and invoking its determineClassAverage member function. (Part 1 of 2).