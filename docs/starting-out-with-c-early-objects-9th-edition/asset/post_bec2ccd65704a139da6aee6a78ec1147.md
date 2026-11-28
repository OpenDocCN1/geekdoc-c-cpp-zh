
### Program 11-12

```cpp
// This program demonstrates the use of the [ ] operator.
#include "name.h"
int main()
{
   Name name;
   // Set first name and last name
   name[1] = "Joseph";
   name[2] = "Puff";
   // Access first name and last name
   cout << name[1] << " " << name[2] << " aka Joe Blow\n";
   return 0;
}
```

### Program Output

Joseph Puff aka Joe Blow

The type of the input parameter to the [ ] operator is not limited to int. To illustrate, let us create an object that can translate English words that describe numbers in the range 0..10 to corresponding integers. If we had such an object, say trans, then trans["one"] would have the integer value 1, trans["seven"] would have the value 7, and so on.

The main idea is to have a vector

```cpp
vector<string> numerals
{
   "zero", "one", "two", "three", "four", "five",
   "six", "seven", "eight", "nine", "ten"
};
```

that stores each numerical word at the corresponding integer position in the vector. For example, "zero" is stored at 0 and "seven" is stored at 7. We then write the overloaded operator

```cpp
int operator[] (string num_str)
```

so that when passed a string parameter, it returns the position of its parameter in the vector. We will adopt the convention that the function returns -1 for a string that is not found in the vector. Here we have departed from the convention that the operator [ ] return a reference to a memory location that can be assigned to. The class Trans that implements this operator is demonstrated in Program 11-13.

### Contents of Trans.h

```cpp
#include <string>
#include <vector>
using namespace std;
class Trans
{
   vector<string> numerals
{
    "zero", "one", "two", "three", "four", "five",
    "six", "seven", "eight", "nine", "ten"
};
public:
int operator[] (string num_str)
{
    for (int k = 0; k < numerals.size(); k++)
    {
        if (numerals[k] == num_str)
        {
            return k;
        }
    }
    return -1;
}
```

### Program 11-13

```cpp
// This program demonstrates the array subscript []
// operator for the Trans class.
#include <cstddef>
#include <iostream>
#include "trans.h"
using namespace std;

int main(int argc, char** argv)
{
   Trans trans;
   cout << "seven : " << trans["seven"] << endl;
   cout << "three : " << trans["three"] << endl;
   return 0;
}
```

### Program Output

```
seven : 7
three : 3
```

### Checkpoint

- 11.14 Assume there is a class named Pet. Write the prototype for a member function of Pet that overloads the = operator.
- 11.15 Assume that dog and cat are instances of the Pet class, which has overloaded the = operator. Rewrite the following statement so it appears in function call notation instead of operator notation:
  dog = cat;
- 11.16 What is the disadvantage of an overloaded = operator returning void?
- 11.17 Describe the purpose of the this pointer.
- 11.18 The this pointer is automatically passed to what type of functions?
- 11.19 Assume there is a class named Animal, which overloads the = and + operators. In the following statement, assume cat, tiger, and wildcat are all instances of the Animal class:
  wildcat = cat + tiger;
  Of the three objects, wildcat, cat, and tiger, which is calling the operator+ function? Which object is passed as an argument into the function?
- 11.20 What does the use of a dummy parameter in a unary operator function indicate to the compiler?
- 11.21 Describe the values that should be returned from functions that overload relational operators.
- 11.22 What is the advantage of overloading the << and >> operators?
- 11.23 What type of object should an overloaded << operator function return?
- 11.24 What type of object should an overloaded >> operator function return?
- 11.25 If an overloaded << or >> operator accesses a private member of a class, what must be done in that class's declaration?
- 11.26 Assume the class NumList has overloaded the [] operator. In the expression below, list1 is an instance of the NumList class:
  list1[25]
  Rewrite this expression to explicitly call the function that overloads the [] operator.
- 11.27 When overloading a binary operator such as + or - as an instance member function of a class, what object is passed into the operator function's parameter?
- 11.28 Explain why overloaded prefix and postfix ++ and -- operator functions should return a value.
- 11.29 How does C++ tell the difference between an overloaded prefix and postfix ++ or -- operator function?
- 11.30 Overload the function call operator () (int i, int j) for the Trans class of Program 11-13 to return the string concatenation of all vector entries in positions i through j.

## 11.7 Rvalue References and Move Operations

**CONCEPT:** An Rvalue reference denotes a temporary object that would otherwise have no name. A move operation transfers resources from a source object to a target object. A move operation is appropriate when the source object is temporary and is about to be destroyed.

### Lvalues and RValues

Earlier in this book, you learned that a reference is a variable that refers to the memory location of another variable. For example, in the code fragment

```cpp
int x = 34;
int &lRef = x;
```

the identifier lRef is a reference. In a declaration, a reference is indicated by the presence of an ampersand (&) between the type and the variable's identifier. This type of reference, which you learned about in Chapter 6, is called an lvalue reference. You can think of an lvalue as a memory location associated with a name that can be used to access it from other parts of the program. Here we interpret “name” to mean any expression that can be used to access a memory location. Thus, if arr is an array, then arr[1] and *(arr + 1) are both considered “names” of the same memory location. In contrast, an rvalue is a temporary value that cannot be accessed from other parts of the program. To illustrate, consider the following program fragment:

```cpp
int square(int a)
{
    return a * a;
}
```

```cpp
int main()
{
    int x = 0;       // 1
    x = 12;          // 2
    cout << x << endl; // 3
    x = square(5);   // 4
    cout << x << endl; // 5

    return 0;
}
```

In this program, x is an lvalue. This is because x represents a memory location that is accessed in several parts of the program, namely, lines 2, 3, 4, and 5. On the other hand, the expression square(5) is an rvalue because it represents a temporary memory location created by the compiler to hold the value returned by the function. That memory location is accessed only once, on the right-hand side of the assignment in line 4. Immediately afterward, it is deallocated and can no longer be accessed. The essence of a memory location containing an rvalue is that it lacks a name that can be used to access it from another part of the program.

C++ 11 introduces the concept of an rvalue reference to refer to a temporary object that would otherwise have no name. An rvalue reference is declared similarly to an lvalue reference, except with a double ampersand (&&). The code below uses an rvalue reference to print the square of 5 two times.

```cpp
int && rRef = square(5);
cout << rRef << endl;
cout << rRef << endl;
```

Interestingly, declaring an rvalue reference assigns a name to a temporary memory location, making it possible to access the location from other parts of the program and transforming the temporary location into an lvalue.

An rvalue reference cannot be bound to an lvalue, so the following code will not compile.

```cpp
int x = 0;
int && rRefX = x;
```

After the initialization statement

```cpp
int && rRef1 = square(5);
```

the memory location containing square(5) has a name, namely, rRef1, so rRef1 itself becomes an lvalue. This means that a subsequent initialization statement

```cpp
int && rRef2 = rRef1;
```

will not compile because the right-hand side rRef1 is no longer an rvalue. The upshot of all this is that a temporary object can have at most one lvalue reference pointing to it. If a function has an lvalue reference to a temporary object, you can be sure no other part of the program has access to the same object. This fact is important in understanding how move operations work. We discuss move operations next.

### Move Constructors and Move Assignment Operators

Consider again the NumberArray class of Program 11-9, which we have modified by adding a default constructor:

```cpp
class NumberArray
{
private:
double *aPtr;
int arraySize;
public:
// Copy assignment and copy constructor
NumberArray& operator=(const NumberArray &right);
NumberArray(const NumberArray &);

// Default constructor and regular constructor
NumberArray();
NumberArray(int size, double value);

// Destructor
~NumberArray() { if (arraySize > 0) delete [] aPtr; }

void print() const;
void setValue(double value);
};
```

Each object of this class owns a resource, namely, a pointer to dynamically allocated memory. Such classes need both a programmer-defined copy constructor and an overloaded copy assignment operator. These are necessary to avoid errors that result from the inadvertent sharing of the resource that results from a memberwise copy operation.

Beginning with C++ 11, a class can define a move constructor and a move assignment operator. To better understand these concepts, we need to take a closer look at the operation of the destructor, copy constructor, and copy assignment operator. To help us monitor when these functions are being called, we modify the NumberArray destructor
