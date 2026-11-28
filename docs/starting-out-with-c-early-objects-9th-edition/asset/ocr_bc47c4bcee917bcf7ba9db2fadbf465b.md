return (by reference) the object *this on the left side of the assignment. Here is the code for the function:

```
NumberArray& NumberArray::operator=(const NumberArray &right)
{
 if (this != &right)
 {
 if (arraySize > 0)
 {
 delete [] aPtr;
 }
 arraySize = right.arraySize;
 aPtr = new double[arraySize];
 for (int index = 0; index < arraySize; index++)
 {
 aPtr[index] = right.aPtr[index];
 }
 }
 return *this;
}
```

The assignment operator discussed in this section is also called copy assignment to distinguish it from the move assignment operator, which we will study later. In general, classes that allocate dynamic memory (or any kind of resource) in a constructor should always define a destructor, a copy constructor, a move constructor, a copy assignment operator, and a move assignment operator. You will learn about both move assignment and move constructors later in this chapter.

The class NumberArray, with modifications to include both a copy constructor and an overloaded assignment operator, is demonstrated in Program 11-9.

# Program 11-9

# Contents of overload.h

```
#include <iostream>
using namespace std;

class NumberArray
{
 private:
 double *aPtr;
 int arraySize;
 public:
 // Overloaded operator function
 NumberArray& operator=(const NumberArray &right);

 // Constructors and other member functions
 NumberArray(const NumberArray &);
 NumberArray(int size, double value);
 ~NumberArray() { if (arraySize > 0) delete [] aPtr; }
 void print() const;
 void setValue(double value);
};
```