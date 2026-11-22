You can also dynamically allocate an array of structures. The following code shows an array of five Circle structures being allocated.

```
Circle *circles = nullptr;
circles = new Circle[5];
for (int count = 0; count < 5; count++)
{
    cout << "Enter the radius for circle "
         << (count + 1) << ": ";
    cin >> circles[count].radius;
}
```

# Focus on Software Engineering: When to Use ., When to Use ->, and When to Use *

Sometimes structures contain pointers as members. For example, the following structure declaration has an int pointer member:

```
struct GradeInfo
{
    string name;        // Student names
    int *testScores;    // Dynamically allocated array
    float average;      // Test average
};
```

It is important to remember that the structure pointer operator (->) is used to dereference a pointer to a structure, not a pointer that is a member of a structure. If a program dereferences the testScores pointer in this structure, the indirection operator must be used. For example, assume that the following variable has been defined:

```
GradeInfo student1;
```

The following statement will display the value pointed to by the testScores member:

```
cout << *student1.testScores;
```

It is still possible to define a pointer to a structure that contains a pointer member. For instance, the following statement defines stPtr as a pointer to a GradeInfo structure:

```
GradeInfo *stPtr = nullptr;
```

Assuming that stPtr points to a valid GradeInfo variable, the following statement will display the value pointed to by its testScores member:

```
cout << *stPtr->testScores;
```

In this statement, the * operator dereferences stPtr->testScores, while the -> operator dereferences stPtr. It might help to remember that the following expression:

```
stPtr->testScores
```

is equivalent to

```
(*stPtr).testScores
```