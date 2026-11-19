```
int main()
{
    Course course1("C++", 10);
    Course course2(course1);
    course1.addStudent("Peter Pan"); // Add a student to course1
    course2.addStudent("Lisa Ma"); // Add a student to course2
    cout << "students in course1: " << endl;
    cout << course1.getStudents()[0] << " " << endl;
    cout << "students in course2: " << endl;
    cout << course2.getStudents()[0] << " " << endl;
    return 0;
}
```

students in course1: Lisa Ma
students in course2: Lisa Ma

The Course class was defined in Listing 11.14. The program creates a Course object course1 (line 7) and creates another Course object course2 using the copy constructor (line 8). course2 is a copy of course1. The Course class has four data fields: courseName, numberOfStudents, capacity, and students. The students field is a pointer type. When course1 is copied to course2 (line 8), all the data fields are copied to course2. Since students is a pointer, its value in course2 is copied to course2. Now both students in course1 and course2 point to the same array object, as shown in Figure 11.16.

![](bbox=[0.28, 0.51, 0.87, 0.62])

FIGURE 11.16 After course1 is copied to course2, the students data fields of course1 and course2 point to the same array.

Line 10 adds a student "Peter Pan" to course1, which is to set "Peter Pan" in the first element of the array. Line 11 adds a student "Lisa Ma" to course2 (line 11), which is to set "Lisa Ma" in the first element of the array. This in effect replaces "Peter Pan" with "Lisa Ma" in the first element of the array since both course1 and course2 use the same array to store student names. So, the student in both course1 and course2 is "Lisa Ma" (lines 13–16).

When the program terminates, course1 and course2 are destroyed. course1 and course2's destructors are invoked to delete the array from the heap (line 10 in Listing 11.16). Since both course1 and course2's students pointer point to the same array, the array will be deleted twice. This will cause a runtime error.

To avoid all these problems, you should perform a deep copy so that course1 and course2 have independent arrays to store student names.

11.37 Does every class have a copy constructor? How is a copy constructor named? Can it be overloaded? Can you redefine a copy constructor? How do you invoke one?