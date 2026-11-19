+   1. Can the [] operator be defined as a nonmember function?
+   2. What is wrong if the function + is defined as follows: Rational operator+(const Rational& r1, const Rational& r2) const
+   3. If you remove the constructor Rational(int numerator) from both RationalWithOperators.h and RationalWithOperators.cpp, will there be a compile error in line 44 in TestRationalWithOperators.cpp? What will be the error?
+   4. Can the gcd function in the Rational class be defined as a constant function?

# 14.13 Overloading the = Operators

You need to overload the = operator to perform a customized copy operation for an object.

By default, the = operator performs a memberwise copy from one object to the other. For example, the following code copies r2 to r1.

```
Rational r1(1, 2);
Rational r2(4, 5);
r1 = r2;
cout << "r1 is " << r1 << endl;
cout << "r2 is " << r2 << endl;
```

So, the output is

```
r1 is 4/5
r2 is 4/5
```

The behavior of the = operator is the same as that of the default copy constructor. It performs a shallow copy, meaning that if the data field is a pointer to some object, the address of the pointer is copied rather than its contents. In Section 11.15, “Customizing Copy Constructors,” you learned how to customize the copy constructor to perform a deep copy. However, customizing the copy constructor does not change the default behavior of the assignment copy operator. =. For example, the Course class defined in Listing 11.19, CourseWithCustomCopyConstructor.h, has a pointer data field named students which points to an array of string objects. If you run the following using the assignment operator to assign course1 to course2, as shown in line 9 in Listing 14.10, you will see that both course1 and course2 have the same students array.

# Listing 14.10 DefaultAssignmentDemo.cpp

```
#include <iostream>
#include "CourseWithCustomCopyConstructor.h" // See Listing 11.19
using namespace std;
int main()
{
Course course1("Java Programming", 10);
Course course2("C++ Programming", 14);
course2 = course1;
course1.addStudent("Peter Pan"); // Add a student to course1
course2.addStudent("Lisa Ma"); // Add a student to course2
```