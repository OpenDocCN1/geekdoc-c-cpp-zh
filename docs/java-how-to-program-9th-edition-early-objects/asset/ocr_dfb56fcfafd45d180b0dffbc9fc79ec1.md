```
```java
// perform various operations on the data
public void processGrades()
{
   // output grades array
   outputGrades();

   // call methods getMinimum and getMaximum
   System.out.printf( "%s\n%s\n\n%s\n",
      "Lowest grade in the grade book is", getMinimum(),
      "Highest grade in the grade book is", getMaximum() );
   // output grade distribution chart of all grades on all tests
   outputBarChart();
} // end method processGrades

// find minimum grade

public int getMinimum()
{
   // assume first element of grades array is smallest
   int lowGrade = grades[ 0 ][ 0 ];

   // loop through rows of grades array
   for ( int[] studentGrades : grades )
   {
      // loop through columns of current row
      for ( int grade : studentGrades )
      {
         // if grade less than lowGrade, assign it to lowGrade
         if ( grade < lowGrade )
            lowGrade = grade; // lowGrade = grade;
      } // end inner for
   } // end outer for

   return lowGrade; // return lowest grade
} // end method getMinimum

// find maximum grade

public int getMaximum()
{
   // assume first element of grades array is largest
   int highGrade = grades[ 0 ][ 0 ];

   // loop through rows of grades array
   for ( int[] studentGrades : grades )
   {
      // loop through columns of current row
      for ( int grade : studentGrades )
      {
         // if grade greater than highGrade, assign it to highGrade
         if ( grade > highGrade )
            highGrade = grade; // highGrade = grade;
      } // end inner for
   } // end outer for
```
```