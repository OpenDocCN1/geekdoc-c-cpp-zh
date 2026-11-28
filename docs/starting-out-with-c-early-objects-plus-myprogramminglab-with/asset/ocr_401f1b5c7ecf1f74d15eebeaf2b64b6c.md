# Program 15-1 (continued)

```
Program Output
Get name through a pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to Faculty: Indiana Jones
Get name through a cast to pointer to TFaculty: Dr. Indiana Jones
Get name through a pointer to TFaculty: Dr. Indiana Jones
```

# 15.2 Polymorphism and Virtual Member Functions

CONCEPT: Virtual functions allow the most specific version of a member function in an inheritance hierarchy to be selected for execution. Virtual functions make polymorphism possible.

![](bbox=[0.053, 0.393, 0.123, 0.453])

A piece of code is said to be *polymorphic* if executing the code with different types of data produces different behavior. For example, a function would be called polymorphic if it executes differently when it is passed different types of parameters.

To illustrate polymorphism, consider the following program. The program creates an array of (pointers to) Person objects of type Student, Faculty, and TFaculty. It then prints the names in all the objects using the same code. Because an array can only hold elements of one type, we must use an array of pointers to the base class.

# Program 15-2

```
1 // This exhibits the default non-polymorphic behavior of C++.
2 #include "inheritance4.h"
3 #include <iostrean>
4 using namespace std;
5
6 int main()
7 {
8 // Create an array of pointers to Person objects
9 const int NUM_PEOPLE = 5;
10 Person *arr[NUM_PEOPLE] =
11 {
12 new TFaculty("Indiana Jones", ARCHEOLOGY, "Dr."),
13 new Student("Thomas Cruise", COMPUTER_SCIENCE, NULL),
14 new Faculty("James Stock", BIOLOGY),
15 new TFaculty("Sharon Rock", BIOLOGY, "Professor"),
16 new TFaculty("Nicole Eweman", ARCHEOLOGY, "Dr.")
17 };
18 // Print the names of the Person objects
19 for (int k = 0; k < NUM_PEOPLE; k++)
20 {
21 cout << arr[k]->getName() << endl;
22 }
23 return 0;
24 }
```