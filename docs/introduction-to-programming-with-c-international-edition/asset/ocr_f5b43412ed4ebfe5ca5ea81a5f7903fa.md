```
```cpp
17 cout << "The area of the circle of radius "
18 << circle2.radius << " is " << circle2.getArea() << endl;
19
20 return 0;
21 }
```
```

The area of the circle of radius 1 is 3.14159
The area of the circle of radius 5 is 78.5397
The area of the circle of radius 100 is 31415.9

There are at least two benefits for separating a class definition from implementation.

+   1. It hides implementation from definition. You can feel free to change the implementation. The client program that uses the class does not need to change as long as the definition is not changed.

+   2. As a software vendor, you can just provide the customer with the header file and class object code without revealing the source code for implementing the class. This protects the software vendor's intellectual property.

**Note**
To compile a main program from the command line, you need to add all its supporting files in the command. For example, to compile TestCircleWithDefinition.cpp using a GNU C++ compiler, the command is

g++ Circle.h Circle.cpp TestCircleWithHeader.cpp -o Main

**Note**
If the main program uses other programs, all of these program source files must be present in the project pane in the IDE. Otherwise, you may get linking errors. For example, to run TestCircleWithHeader.cpp, you need to place TestCircleWithHeader.cpp, Circle.cpp, and Circle.h in the project pane in Visual C++, as shown in Figure 9.5.

![](bbox=[0.1, 0.64, 0.66, 0.92])

FIGURE 9.5 For the program to run, you need to place all dependent files in the project pane.