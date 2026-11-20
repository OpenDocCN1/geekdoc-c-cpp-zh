
The definitions of the functions to implement the member functions are as follows:

```
//Implementation file testAdd.cpp
#include <iostream>
#include "testAdd.h"
using namespace std;
void testAddress::setX(int inX)
{
    x = inX;
}
void testAddress::printX() const
{
    cout << x;
}
int& testAddress::addressOfX()
{
    return x;
}
```

Because the return type of the function addressOfX, which is int&, is an address of an int memory location, the effect of the statement:

return x;

is that the address of x is returned.

Next, let us write a simple program that uses the class testAddress and illustrates what can go wrong. Later, we will show how to fix the problem.

```
//Test program.
#include <iostream>
#include "testAddress.h"
using namespace std;
int main()
{
    testAddress a;
    int &y = a.addressOfX();
    a.setX(50);
    cout << " x in class testAddress = ";
    a.printX();
    cout << endl;
    y = 25;
    cout << "After y = 25, x in class testAddress = ";
    a.printX();
    cout << endl;
    return 0;
}
```

### Sample Run

```
x in class testAddress = 50
After y = 25, x in class testAddress = 25
```

In the preceding program, after the statement:

```
int &y = a.addressOfX();
```

executes, y becomes an alias of the private member variable x of the object a. Thus, the statement:

```
y = 25;
```

changes the value of x without using the member function setX.

Chapter 10 said that private member variables are not accessible outside of the class by default. However, by returning their addresses, the programmer can make them accessible. One way to resolve this problem is to never provide the user of the class with the addresses of the private member variables. Sometimes, however, it is necessary to return the address of a private member variable, as we will see in the next chapter. How can we prevent the program from directly manipulating the private member variables? To fix this problem, we use the word const before the return type of the function. This way, we can still return the addresses of the private member variables, but at the same time prevent the programmer from directly manipulating the private member variables. Let us rewrite the class testAddress using this feature.

```
#ifndef H_testAdd
#define H_testAdd

class testAddress
{
public:
    void setX(int);
    void printX() const;
    const int& addressOfX(); //this function returns the
                             //address of the private data
private:
    int x;
};

#endif
```

The definition of the function addressOfX in the implementation file is:

```
const int& testAddress::addressOfX()
{
    return x;
}
```

The same program will now generate a compile-time error.

## QUICK REVIEW

- Pointer variables contain the addresses of other variables as their values.
- In C++, no name is associated with the pointer data type.
- A pointer variable is declared using an asterisk, *, between the data type and the variable. For example, the statements:
  ```
  int *p;
  char *ch;
  ```
  declare p and ch to be pointer variables. The value of p points to a memory space of type int, and the value of ch points to a memory space of type char. Usually, p is called a pointer variable of type int, and ch is called a pointer variable of type char.
- In C++, & is called the address of operator.
- The address of operator returns the address of its operand. For example, if p is a pointer variable of type int and num is an int variable, the statement:
  ```
  p = &num;
  ```
  sets the value of p to the address of num.
- When used as a unary operator, * is called the dereferencing operator.
- The memory location indicated by the value of a pointer variable is accessed by using the dereferencing operator, *. For example, if p is a pointer variable of type int, the statement:
  ```
  *p = 25;
  ```
  sets the value of the memory location indicated by the value of p to 25.
- You can use the member access operator arrow, ->, to access the component of an object pointed to by a pointer.
- Pointer variables are initialized using either 0 (the integer zero), NULL, nullptr, or the address of a variable of the same type.
- The only number that can be directly assigned to a pointer variable is 0.
- The only arithmetic operations allowed on pointer variables are increment (++), decrement (--), addition of an integer to a pointer variable, subtraction of an integer from a pointer variable, and subtraction of a pointer from another pointer.
- Pointer arithmetic is different than ordinary arithmetic. When an integer is added to a pointer, the value added to the value of the pointer variable is the integer times the size of the object to which the pointer is pointing. Similarly, when an integer is subtracted from a pointer, the value subtracted from the value of the pointer variable is the integer times the size of the object to which the pointer is pointing.
- Pointer variables can be compared using relational operators. (It makes sense to compare pointers of the same type.)
- The value of one pointer variable can be assigned to another pointer variable of the same type.
- A variable created during program execution is called a dynamic variable.
- The operator new is used to create a dynamic variable.
- The operator delete is used to deallocate the memory occupied by a dynamic variable.
- In C++, both new and delete are reserved words.
- The operator new has two forms: one to create a single dynamic variable and another to create an array of dynamic variables.
- If p is a pointer of type int, the statement:
  ```
  p = new int;
  ```
  allocates storage of type int somewhere in memory and stores the address of the allocated storage in p.
- The operator delete has two forms: one to deallocate the memory occupied by a single dynamic variable and another to deallocate the memory occupied by an array of dynamic variables.
- If p is a pointer of type int, the statement:
  ```
  delete p;
  ```
  deallocates the memory pointed to by p.
- The array name is a constant pointer. It always points to the same memory location, which is the location of the first array component.
- To create a dynamic array, the form of the new operator that creates an array of dynamic variables is used. For example, if p is a pointer of type int, the statement:
  ```
  p = new int[10];
  ```
  creates an array of 10 components of type int. The base address of the array is stored in p. We call p a dynamic array.
- Array notation can be used to access the components of a dynamic array. For example, suppose p is a dynamic array of 10 components. Then, p[0] refers to the first array component, p[1] refers to the second array component, and so on. In particular, p[i] refers to the (i + 1)th component of the array.
- An array created during program execution is called a dynamic array.
- If p is a dynamic array, then the statement:
  ```
  delete [] p;
  ```
  deallocates the memory occupied by p—that is, the components of p.
- C++ allows a program to create dynamic multidimensional arrays.
- In the statement int **board;, the variable board is a pointer to a pointer.
- In a shallow copy, two or more pointers of the same type point to the same memory space; that is, they point to the same data.
- In a deep copy, two or more pointers of the same type have their own copies of the data.
- If a class has a destructor, the destructor is automatically executed whenever a class object goes out of scope.
- If a class has pointer member variables, the built-in assignment operators provide a shallow copy of the data.
- A copy constructor executes when an object is declared and initialized by using the value of another object and when an object is passed by value as a parameter.
- C++ allows a user to pass an object of a derived class to a formal parameter of the base class type.
- The binding of virtual functions occurs at execution time, not at compile time, and is called dynamic, or run-time, binding.
- In C++, virtual functions are declared using the reserved word virtual.
- A class is called an abstract class if it contains one or more pure virtual functions.
- Because an abstract class is not a complete class—as it (or its implementation file) does not contain the definitions of certain functions—you cannot create objects of that class.
- In addition to the pure virtual functions, an abstract class can contain instance variables, constructors, and functions that are not pure virtual. However, the abstract class must provide the definitions of constructors and functions that are not pure virtual.
- A list is a collection of elements of the same type.
- The commonly performed operations on a list are as follows: create the list, determine whether the list is empty, determine whether the list is full, find the size of the list, destroy or clear the list, determine whether an item is the same as a given list element, insert an item in the list at the specified location, remove an item from the list at the specified location, replace an item at the specified location with another item, retrieve an item from the list from the specified location, and search the list for a given item.
- The address of operator can be used to return the address of a private member variable of a class.
