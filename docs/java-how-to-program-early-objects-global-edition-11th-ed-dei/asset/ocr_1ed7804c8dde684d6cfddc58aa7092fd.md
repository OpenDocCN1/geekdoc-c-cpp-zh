lowGrade; if a grade is less than lowGrade, lowGrade is set to that grade. When line 52 executes, lowGrade contains the lowest grade in the array. Method getMaximum (lines 56–68) works similarly to method getMinimum.

Finally, line 37 in method processGrades calls outputBarChart to print a grade-distribution chart using a technique similar to that in Fig. 7.6. In that example, we manually calculated the number of grades in each category (i.e., 0–9, 10–19, …, 90–99 and 100) by simply looking at a set of grades. Here, lines 91–93 use a technique similar to that in Figs. 7.7–7.8 to calculate the frequency of grades in each category. Line 88 declares and creates array frequency of 11 ints to store the frequency of grades in each category. For each grade in array grades, lines 91–93 increment the appropriate frequency array element. To determine which one to increment, line 92 divides the current grade by 10 using integer division—e.g., if grade is 85, line 92 increments frequency [8] to update the count of grades in the range 80–89. Lines 96–111 print the bar chart (as shown in Fig. 7.15) based on the values in array frequency. Lines 106–108 of Fig. 7.14 use a value in array frequency to determine the number of asterisks to display in each bar.

# Class GradeBookTest That Demonstrates Class GradeBook

The application of Fig. 7.15 creates an object of class GradeBook using the int array gradesArray (declared and initialized in line 7). Lines 9–10 pass a course name and gradesArray to the GradeBook constructor. Lines 11–12 display a welcome message that includes the course name stored in the GradeBook object. Line 13 invokes the GradeBook object’s processGrades method. The output summarizes the 10 grades in myGradeBook.

# Software Engineering Observation 7.2

A test harness (or test application) is responsible for creating an object of the class being tested and providing it with data. This data could come from any of several sources. Test data can be placed directly into an array with an array initializer, it can come from a user at the keyboard, from a file (as you’ll see in Chapter 15), from a database (as you’ll see in Chapter 24) or from a network (as you’ll see in online Chapter 28). After passing this data to the class’s constructor to instantiate the object, the test harness should call upon the object to test its methods and manipulate its data. Gathering data in the test harness like this allows the class to be more reusable, able to manipulate data from several sources.

```
```java
// Fig. 7.15: GradeBookTest.java
// GradeBookTest creates a GradeBook object using an array of grades,
// then invokes method processGrades to analyze them.
public class GradeBookTest {
   public static void main(String[] args) {
      // array of student grades
      int[] gradesArray = {87, 68, 94, 100, 83, 78, 85, 91, 76, 87};

      GradeBook myGradeBook = new GradeBook(
         "CS101 Introduction to Java Programming", gradesArray);
      System.out.printf("Welcome to the grade book for%n%s%n",
         myGradeBook.getCourseName());
   }
}
```
```

Fig. 7.15 | GradeBookTest creates a GradeBook object using an array of grades, then invokes method processGrades to analyze them. (Part 1 of 2.)