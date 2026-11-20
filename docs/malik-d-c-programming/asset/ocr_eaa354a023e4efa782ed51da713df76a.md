+   8. a. Write a C++ function, `getHouseInput` to read and store data into a variable of `houseType`. (4)
+      b. Write a C++ function, `printHouseInfo` to output data stored into a variable of `houseType`. Use appropriate labels to identify each component. (4)

9. Which aggregate operations allowed on `struct` variables are not allowed on an array variable? (5)

10. Consider the following statements:

```
```cpp
struct nameType
{
   string first;
   string last;
};
struct courseType
{
   string name;
   int callNum;
   int credits;
   char grade;
};
struct studentType
{
   nameType name;
   double gpa;
   courseType course;
};

studentType student;
studentType classList[100];
courseType course;
nameType name;
```
```

Mark the following statements as valid or invalid. If a statement is invalid, explain why. (2, 3, 6, 7, 8)

+   a. `student.course.callNum = "CSC230";`
+   b. `cin >> student.name;`
+   c. `classList[0] = name;`
+   d. `classList[1].gpa = 3.45;`
+   e. `name = classList[15].name;`
+   f. `student.name = name;`
+   g. `cout << classList[10] << endl;`
+   h. `for (int j = 0; j < 100; j++) classList[j].name = name;`
+   i. `classList.course.credits = 3;`
+   j. `course = student.course;`

+   11. Assume the declarations of Exercise 10. Write C++ statements to store the following information in student: (2, 3, 6, 7, 8)
+   
+   name: Linda Brown
+   gpa: 3.78
+   course name: Calculus
+   course call number: 23827
+   course credits: 4
+   course grade: A