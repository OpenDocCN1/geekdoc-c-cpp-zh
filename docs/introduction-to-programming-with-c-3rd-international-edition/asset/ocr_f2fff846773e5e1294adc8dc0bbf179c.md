```
54 numberOfStudents = course.numberOfStudents;
55 capacity = course.capacity;
56 students = new string[capacity];
57 }
```

Listing 11.21 gives a program to test the custom copy constructor. The program is identical to Listing 11.18, ShallowCopyDemo.cpp, except that it uses CourseWithCustomCopyConstructor.h rather than Course.h.

# LISTING 11.21 CustomCopyConstructorDemo.cpp

```
1 #include <iostream>
2 #include "CourseWithCustomCopyConstructor.h"
3 using namespace std;
4
5 int main()
6 {
7   Course course1("C++ Programming", 10);
8   Course course2(course1);
9
10  course1.addStudent("Peter Pan"); // Add a student to course1
11  course2.addStudent("Lisa Ma"); // Add a student to course2
12
13  cout << "students in course1: " <<
14       course1.getStudents()[0] << endl;
15  cout << "students in course2: " <<
16       course2.getStudents()[0] << endl;
17
18  return 0;
19 }
```

students in course1: Peter Pan
students in course2: Lisa Ma

![](bbox=[0.74, 0.51, 0.8, 0.56])

The copy constructor constructs a new array in course2 for storing student names that is independent of the array in course1. The program adds a student "Peter Pan" to course1 (line 10) and a student "Lisa Ma" to course2 (line 11). As you see in the output in this example, the first student in course1 is now "Peter Pan" and in course2 is "Lisa Ma". Figure 11.7 shows the two Course objects and two arrays of strings for students.

![](bbox=[0.15, 0.7, 0.88, 0.82])

FIGURE 11.7 After course1 is copied to course2, the students data fields of course1 and course2 point to two different arrays.

> **Note**
> The custom copy constructor does not change the behavior of the memberwise copy operator = by default. Chapter 14 will introduce how to customize the = operator.