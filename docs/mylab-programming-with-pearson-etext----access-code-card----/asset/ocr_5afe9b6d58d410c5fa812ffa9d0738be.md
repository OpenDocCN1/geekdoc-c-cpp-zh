```
```cpp
// function to retrieve the course name
string GradeBook::getCourseName() const
{
   return courseName; // return courseName's value
} // end function getCourseName

// display a welcome message to the GradeBook user
void GradeBook::displayMessage() const
{
   cout << "Welcome to the grade book for\n" << getCourseName()
      << "!\n";
} // end function displayMessage

// determine class average based on 10 grades entered by user
void GradeBook::determineClassAverage() const
{
   // initialization phase
   int total = 0; // sum of grades entered by user
   unsigned int gradeCounter = 0; // number of grades entered

   // processing phase
   // prompt for input and read grade from user
   cout << "Enter grade or -1 to quit: "; // input grade or sentinel value
   int grade = 0; // grade value
   cin >> grade; // input grade or sentinel value

   // loop until sentinel value read from user
   while ( grade != -1 ) // while grade is not -1
   {
      total = total + grade; // add grade to total
      gradeCounter = gradeCounter + 1; // increment counter

      // prompt for input and read next grade from user
      cout << "Enter grade or -1 to quit: "; // input grade or sentinel value
      cin >> grade; // input grade or sentinel value
   } // end while

   // termination phase
   if ( gradeCounter != 0 ) // if user entered at least one grade...
   {
      // calculate average of all grades entered
      double average = static_cast< double >( total ) / gradeCounter;

      // display total and average (with two digits of precision)
      cout << "\nTotal of all " << gradeCounter << " grades entered is "
         << total << endl;
      cout << setprecision( 2 ) << fixed;
      cout << "Class average is " << average << endl;
   } // end if
}
```
```