
EXPLANATION : The program demonstrates the second method of converting an object of one class type to another class type. Again the source class is first and destination class is second. Here in the constructor conversion method, constructor has to be defined in the destination class. When s = f statement executes, constructor of second(first obj) is called and f is assigned to obj through call by value mechanism. As constructor is in class second we cannot access the private member fx. For that we have written public member function getfx in class first which return the value of fx. The square of fx indirectly through getfx is assigned to sx.

```cpp
/* PROG 8.37 DEMO OF TYPE CONVERSION ONE CLASS TYPE TO ANOTHER CLASS TYPE */
#include <iostream.h>
#include <conio.h>
class first
{
int fx;
public :
first() {}
first(int x)
{
fx=x;
}
int getfx( )
{
return fx;
}
void showf( )
{
cout << "fx=" << fx << endl;
}
};
class second
{
int sx;
public :
second() {}
second(int x)
{
sx=x;
}
void operator = (first obj)
{
sx = obj.getfx() * obj.getfx();
}
void shows( )
{
cout << "sx=" << sx << endl;
}
};
void main( )
{
clrscr( );
first f(100);
second s(200);
cout << "Before Conversion" << endl;
f.showf( );
s.shows( );
cout << "After Conversion" << endl;
f.showf( );
s.shows( );
getch( );
}
```

OUTPUT :
Before Conversion
fx=100
sx=200
After Conversion
fx=100
sx=200

![](img/c847567204fa5bd1eb37c1263c328704_407_0.png)

Figure 8.4. Output screen of the program 8.37

EXPLANATION : The program demonstrate third way of doing converting an object of one class to another class type. In the destination class second operator = function is written which accepts one argument to type first. When the statement s = f executes it is internally interpreted as s.operator = (f) . Rest is self-explanatory.

```cpp
/* PROG 8.38 TYPE CONVERSION CONVERTING HOUR TO MINUTES AND SECOND */
#include <iostream.h>
#include <conio.h>
class Hour
{
unsigned int hr;
public :
Hour(unsigned int x)
{
hr=x;
}
int gethr( )
{
return hr;
}
void showh( )
{
cout<< "Hour=" << hr<< endl;
}
};
class secmin
{
unsigned int sec, min;
public :
secmin( )
{
}
secmin(Hour obj)
{
min=obj.gethr( )*60;
sec=min*60;
}
void showm( )
{
cout<< "Mins=" << min << endl;
cout << "Secs=" << sec << endl;
}
};
void main( )
{
clrscr( );
Hour H(5);
secmin sm;
sm = H;
H.showh( );
sm.showm( );
getch( );
}
```

OUTPUT :
Hour= 5
Mins= 300
Secs= 18000

![](img/c847567204fa5bd1eb37c1263c328704_409_0.png)

Figure 8.5. Output screen of program 8.38

EXPLANATION : The class Hour contains one data member hr which hold number of hours as input. The class secmin has one constructor which has an object of Hour class. When the statement sm = H executes constructor of secmin class is called and object H is passed which is collected in variable obj. Inside this constructor minutes and seconds are calculated from the Hour class object. Again as hr is private, a public member function which returns hr is written.

### 8.8 PONDERABLE POINTS

- 1. Operator overloading is mechanism of overloading operators to work with varieties of data types including user defined.
- 2. For overloading operators keyword operator is used in C++.
- 3. We can overload only existing operator is used in C++.
- 4. Precedence of operators cannot be changed by operator overloading.
- 5. Friend keyword can be used for overloading the operators. They are indispensable where left operand is not an object of the class. When overloading binary operator using friend both the operands are passed as argument and when overloading unary operator only single argument is passed to function.
- 6. We cannot overload following operators ::, ?:, .*, . and sizeof.
- 7. Friend cannot be used to overload =, ->, and [ ] operator.
- 8. For converting a basic type into class type one argument constructor of that type is created in the class.
- 9. For converting a class type to any basic type, an operator function by the name of the basic type is created in the class.
- 10. For converting an object from one class type to another class type, either constructor or operator method can be used.

## EXERCISE

### A. True and False :

- 1. Operator in C++ can be overloaded using the function named opt_overload.
- 2. The operator to be overloaded in C++, must already exist in the language.
- 3. All operators may be overloaded using friend functions.
- 4. The assignment operator cannot be overloaded.
- 5. The compiler won't give any error if * operator is overloaded to perform summation.
- 6. A friend function cannot be used to overload the subscript operator [ ].
- 7. The precedence of an operator can be changed by overloading it.

### B. Answer the Following Questions :

- 1. What is operator overloading ?
- 2. Why do need operator overloading ?
- 3. What is the use of friend in operator overloading ?
- 4. What is the difference between postfix++ and prefix ++ ?
- 5. Can we change the precedence of operators using operator overloading ?
- 6. What are the operator overloading rules ?
- 7. Which operator cannot be overloaded by using friend ?
- 8. Which operator we cannot overload ?
- 9. Why we need type conversion ?
- 10. Explain two methods of conversion between objects of two different classes.

### C. Brain Drill :

- 1. Consider a class string where each objects contains an array of characters and the length of string.
  Write member function for
  - (a) Initializing a string object either by a given string constant (e.g.,"dsdf") or by an integer indicating maximum size of string to be accommodated or by another string object.
  - (b) Overloading the assignment operator and comparison operator so that string object may be compared with another string object and constant string may be compared with other string object.
- 2. Write C++ program to overload a function named power( ) to allow the calculation of power of both 'int' and 'float' value.
- 3. Write a program to pass reference of object to operator function and change the contents of object. Use single object as source and destination.
- 4. Write a program to declare two classes Rupees and Dollar. Declare objects of both the classes and perform conversion between Rupees and Dollar using any of the conversion method.
- 5. Write a program using a class to convert square to square root and vice-versa. Write conversion methods between objects of two different class.
- 6. Write a program that substitutes an overloaded += operator for the overloaded + operator. This operator should allow statements like : s1 += s2; Where s2 is added (concatenated) to s1 and the result is left in s1. The operator should also permits the results of the operation to be used in other calculations, as in s3 = s1 += s2;
- 7. For math buff only : Create a class Polar that represents the points on the plane as polar coordinates (radius and angle). Create an overloaded +operator for addition of two polar quantities. 'Adding' two points on the plane can be accomplished by adding their X coordinates and then adding their Y coordinates. This gives the X and Y coordinates of the "answer". Thus you will need to convert two sets of polar coordinates to rectangular coordinates, add them, and then convert the resulting rectangular representation back to polar.
- 8. Write a program that incorporates both the bMoney class and the sterling class. Write conversion operators to convert between bMoney and sterling, assuming that one pound (£10.0) equals fifty dollars ($50.00). This was the approximate exchange rate in the 19th century when British Empire was at its height and the pound-shillings-pence format was in use. Write a main( ) program that allows the user to enter an amount in either currency, and that then converts it to the other currency and displays the result. Minimize any modification to the existing bMoney and sterling classes.

## WORKING WITH INHERITANCE IN C++

### 9.1 INTRODUCTION

Inheritance is the mechanism of deriving a new class from an already existing class. Inheritance provides the idea of reusability i.e., code once written can be used again and again in number of new classes. The old class and new class is called by the name-pair base-derived, parent-child, super-sub etc. The new class can use all or some of the features of the already existing class and can define his own members too.

### 9.2 TYPES OF INHERITANCE

In general inheritance is of five types:

- 1. Single level inheritance
- 2. Multilevel inheritance
- 3. Multiple inheritances
- 4. Hierarchical inheritance
- 5. Hybrid Inheritance

![](img/c847567204fa5bd1eb37c1263c328704_412_0.png)

Figure 9.1. Different types of inheritance
