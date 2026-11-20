constructor, which assigns the array’s reference to instance variable grades (line 11). The grades array’s size is determined by the Length instance variable of the constructor’s array parameter. Thus, a GradeBook object can process a variable number of grades. The grade values in the argument could have been input from a user, read from a file on disk (as discussed in Chapter 15) or come from a variety of other sources. In class GradeBookTest, we initialize an array with grade values (Fig. 7.15, line 7). Once the grades are stored in instance variable grades of class GradeBook, all the class’s methods can access the elements of grades.

```
```java
// Fig. 7.14: GradeBook.java
// GradeBook class using an array to store test grades.

public class GradeBook {
 private String courseName; // name of course this GradeBook represents
 private int[] grades; // array of student grades

 // constructor
 public GradeBook(String courseName, int[] grades) {
 this.courseName = courseName;
 this.grades = grades;
 }

 // method to set the course name
 public void setCourseName(String courseName) {
 this.courseName = courseName;
 }

 // method to retrieve the course name
 public String getCourseName() {
 return courseName;
 }

 // perform various operations on the data
 public void processGrades() {
 // output grades array
 outputGrades();

 // call method getAverage to calculate the average grade
 System.out.printf("%sClass average is %.2f%n", getAverage());

 // call methods getMinimum and getMaximum
 System.out.printf("%sLowest grade is %d%nHighest grade is %d%n%n",
 getMinimum(), getMaximum());

 // call outputBarChart to print grade distribution chart
 outputBarChart();
 }

 // find minimum grade
 public int getMinimum() {
 int lowGrade = grades[0]; // assume grades[0] is smallest
```
```