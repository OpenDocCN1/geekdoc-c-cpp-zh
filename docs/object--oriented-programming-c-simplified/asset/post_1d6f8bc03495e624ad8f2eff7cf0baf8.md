

EXPLANATION: For keeping track of number of objects created and destroyed we are having static data member count. This count is incremented on object creation in constructor and is decremented on object destruction in destructor. Initially In main is displayed. When demo d1 executes it calls default constructor of the class demo and Object Created 1 is displayed. Next In block 1 displayed. For demo d2; Object Created 2 is displayed. Next In block 2 inside block 1 is displayed. For demo d3; calls the default constructor Object Created 3 is displayed. Block 2 ends here so destructor for object d3 will be called which will result in displaying Object Destroyed 2. Next In block 3 is printed. The statement demo d4; again causes default constructor to be called which displays Object Destroyed 2. In the end Exiting main is displayed and as main is about to terminate, object d1 created earlier will be destroyed so destructor will be called for d1, which will display Object Destroyed 1.

## 7.8 PONDERABLE POINTS

- 1. A constructor is a member function of class whose name is same as the name of the class.
- 2. A constructor is used to construct the objects of the class. Behind every object creation constructor is involved.
- 3. A constructor declared as demo ( ) { } is known as default, do-nothing or empty constructor of the class.
- 4. By default if no constructor is created for the class, C++ provides two default constructors for the class : one is default and second is copy constructor.
- 5. Constructor can be parameterized and they can take even default values.
- 6. A constructor never any type.
- 7. Const and volatile keyword cannot be used with a constructor.
- 8. A copy constructor is a constructor which is used to copy one object to another.
- 9. In a copy constructor an argument of class type is passed by reference.
- 10. When new is used for the allocation of memory for data members of the class in a constructor, the constructor is known as dynamic constructor.
- 11. A destructor is a member function of the class whose name is same as the name of the class but preceded with ~ sign.
- 12. A destructor is used to destroy the object.
- 13. A destructor is called automatically when an object goes out of scope.
- 14. A destructor can be called explicitly by an object.
- 15. Copy constructor is called whenever an object is passed by value to a function or return by value from a function.

![](img/c847567204fa5bd1eb37c1263c328704_351_0.png)

### A. True and False :

- 1. Constructor can be inherited.
- 2. We can make constructor function as inline.
- 3. A constructor that accepts no argument is known as do-nothing constructor.
- 4. A class constructor demo cannot take demo as an argument.
- 5. Constructors can be overloaded.
- 6. A destructor must not have argument.
- 7. Constructor may be private.
- 8. The destructor and constructor are the only member functions that can be called for a const object.
- 9. Each class can have exactly one constructor.
- 10. Declaration of constructor and destructor within a class is mandatory.

### B. Answer the Following Questions :

- 1. What is the difference between constructor overloading and function overloading?
- 2. What is copy constructor? Why we pass an object by reference to the copy constructor?
- 3. Under what condition a copy constructor is called?
- 4. Can we have default argument in the constructors?
- 5. What is dynamic initialization of objects?
- 6. What is dynamic destructor? Do you have dynamic destructor?
- 7. Why an object is passed by reference into the copy constructor?
- 8. What two different types of constructor C++ provides to a class by default?
- 9. What is default constructor or do-nothing constructor?
- 10. What do you understand by an implicit and explicit call to constructor?
- 11. What is destructor?

### C. Brain Drill :

- 1. Define a class called time that has separate int data members for hours, minutes and seconds. One constructor should initialize this data to 0 and another should initialize them to fixed values. Write a member function to display time in the format 12:28:34. Another member function should add two objects of type time passed as arguments.
- 2. Write a program to declare global and local objects with the same name. Access member function using both the objects.
- 3. Define a class named Queue for holding ints and providing function for inserting items at one end and removing items from other end of a queue data structure to be supported by this class. Include a default constructor, a destructor and the usual queue operations: insert ( ), remove ( ), isempty ( ), and isfull ( ). Use array implementation.
- 4. Define a class of square matrix N x N of integers. Define the necessary constructor/ destructor and other members. Write a program to find the trace (sum of diagonal elements) of a matrix.

## WORKING WITH OPERATOR OVERLOADING

### 8.1 INTRODUCTION

Operator overloading refers to overloading of one operator for many different purpose. For example, the binary + can be used to add two integer numbers, two float numbers, two structures variables, two union variables or two class objects. Use of operator overloading permits us to see no difference between built-in data types and user defined data types. It is one of the powerful and fascinating features of the C++ which give additional meaning to built-in standard operators like +, -, *, /,>, <, <=, >= = etc. Let's see first a small example to give you idea of operator overloading and more concepts will be build later on.

```
/*PROG 8.1 DEMO OF OPERATOR OVERLOADING, ADDING INTEGER TO OBJECT*/
#include<iostream.h>

class demo_op1
{
 private :
 int num;
 public :
 void input( )
 {
 cout << "Enter the number" << endl;
 cin >> num;
 }
 void operator +(int x)
{
   num = num + x;
}
void show( )
{
   cout << "The num is " << num << endl;
}
};
void main ()
{
   demo_op1 d1;
   d1.input ();
   d1.show ();
   int x;
   cout << "Enter the value you want to add\n";
   cin >> x;
   d1 + x;
   d1.show ();
}
```

OUTPUT :
Enter the number
123
The num is 123
Enter the value you want to add
14
The num is 137

EXPLANATION : The syntax of the overloading an operator and writing new overloaded operator function is as follows :

```
return_type operator operator (arguments)
{
   Statements;
   Statements;
   Statements;
}
```

The first word operator is a keyword and must be specified. The second word operator represents the operator which we want to overload i.e., to give a new meaning. It may be +, -, =, ==, >, < etc. Later I will tell you about operators which cannot be overloaded. In the program we have overloaded + operator as given below:

![](img/c847567204fa5bd1eb37c1263c328704_355_0.png)

Which accepts an argument of type int and returns nothing as return type is void. Inside the function we add value of x to the num of the object. Now see how this function is called from main.

The statement d1+x; initially interpreted as d1.operator +(x); whenever compiler sees operator like +, -, *, /, ++, --, etc with variable of user defined data types (here object) it checks whether the operator has been overloaded in the class or not. If not it flashes an error else it calls the appropriate overloaded operator function. As operator function is member function of the class we require some object to call the function so an object is always preceded with the operator which is overloaded and being used in the expression. The argument to be passed is specified as the right operand of the overloaded operator. Here the overall effect of the statement d1+x; is to call the operator function operator + and pass x as argument to it. See how convenient to write d1+x for adding an integer x to object d1 ?

### 8.2 OPERATOR OVERLOADING WITH BINARY OPERATOR

When overloading binary operator using operator function as class member function, the left side operand must be an object of the class and right side operand may be either a built-in type or user defined type. The other method using friend function will be discussed later on. We present numerous program of overloading binary operators.

```
/*PROG 8.2 OVERLOADING BINARY + WITH CLASS OBJECTS AS ARGUMENT VER 1*/
#include <iostream.h>
#include <conio.h>
class demo_sum
{
private :
int num;
static int count;
public :
void input( )
{

