
for (int i = 0; i < mWidth; i++) {
    mCells[i] = new SpreadsheetCell[mHeight];
}
}

The resultant memory for a Spreadsheet called s1 on the stack with width four and height three is shown in Figure 7-1.

![](img/54b594caaf7430c479dc1b5dd490a4e6_202_0.png)

## FIGURE 7-1 Spreadsheet s1

The implementations of the set and retrieval methods are straightforward:

```
void Spreadsheet::setCellAt(int x, int y, const SpreadsheetCell& cell)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
        throw std::out_of_range("");
    }
    mCells[x][y] = cell;
}
SpreadsheetCell Spreadsheet::getCellAt(int x, int y)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
        throw std::out_of_range("");
    }
    return mCells[x][y];
}
```

Code snippet from Spreadsheet/Spreadsheet.cpp

Note that these two methods use a helper method inRange() to check that x and y represent valid coordinates in the spreadsheet. Attempting to access an array element at an out-of-range index will cause the program to malfunction. This example uses exceptions which are mentioned in Chapter 1 and described in detail in Chapter 10.

![](img/54b594caaf7430c479dc1b5dd490a4e6_202_1.png)

## Freeing Memory with Destructors

Whenever you are finished with dynamically allocated memory, you should free it. If you dynamically allocate memory in an object, the place to free that memory is in the destructor. The compiler guarantees that the destructor will be called when the object is destroyed. Here is the Spreadsheet class definition from earlier with a destructor:

```cpp
class Spreadsheet
{
public:
    Spreadsheet(int inWidth, int inHeight);
    ~Spreadsheet(); // Code omitted for brevity
};
```

Code snippet from Spreadsheet\Spreadsheet.h

The destructor has the same name as the name of the class (and of the constructors), preceded by a tilde (~). The destructor takes no arguments, and there can only be one of them.

Here is the implementation of the Spreadsheet class destructor:

```cpp
Spreadsheet::~Spreadsheet()
{
    for (int i = 0; i < mWidth; i++) {
        delete [] mCells[i];
    }
    delete [] mCells;
    mCells = nullptr;
}
```

Code snippet from Spreadsheet\Spreadsheet.cpp

This destructor frees the memory that was allocated in the constructor. However, no rule requires you to free memory in the destructor. You can write whatever code you want in the destructor, but it is a good idea to use it only for freeing memory or disposing of other resources.

### Handling Copying and Assignment

Recall from Chapter 6 that, if you don't write a copy constructor and an assignment operator yourself, C++ writes them for you. These compiler-generated methods recursively call the copy constructor or assignment operator on object data members. However, for primitives, such as int, double, and pointers, they provide shallow or bitwise copying or assignment. They just copy or assign the data members from the source object directly to the destination object. That presents problems when you dynamically allocate memory in your object. For example, the following code copies the spreadsheet s1 to initialize s when s1 is passed to the printSpreadsheet() function.

```cpp
#include "Spreadsheet.h"
void printSpreadsheet(Spreadsheet s)
{
    // Code omitted for brevity.
}
int main()
{
    Spreadsheet s1(4, 3);
    printSpreadsheet(s1);
    return 0;
}
```

Code snippet from Spreadsheet/SpreadsheetTest.cpp

The Spreadsheet contains one pointer variable: mCells. A shallow copy of a spreadsheet gives the destination object a copy of the mCells pointer, but not a copy of the underlying data. Thus, you end up with a situation where both s and s1 have a pointer to the same data, as shown in Figure 7-2.

![](img/54b594caaf7430c479dc1b5dd490a4e6_204_0.png)

## FIGURE 7-2

If s were to change something to which mCells points, that change would show up in s1 too. Even worse, when the printSpreadsheet() function exits, s's destructor is called, which frees the memory pointed to by mCells. That leaves the situation shown in Figure 7-3.

![](img/54b594caaf7430c479dc1b5dd490a4e6_205_0.png)

## FIGURE 7-3

Now s1 has a pointer which no longer points to valid memory. This is called a dangling pointer. Unbelievably, the problem is even worse with assignment. Suppose that you had the following code:

Spreadsheet s1(2, 2), s2(4, 3);
s1 = s2;

After both objects are constructed, you would have the memory layout shown in Figure 7-4.

![](img/54b594caaf7430c479dc1b5dd490a4e6_206_0.png)

## FIGURE 7-4

After the assignment statement, you would have the layout shown in Figure 7-5.

![](img/54b594caaf7430c479dc1b5dd490a4e6_207_0.png)

## FIGURE 7-5

Now, not only do the mCells pointers in s1 and s2 point to the same memory, but also you have orphaned the memory to which mCells in s1 previously pointed. That is why in assignment operators you must first free the memory referenced by the left-hand side, and then do a deep copy.

As you can see, relying on C++'s default copy constructor or assignment operator is not always a good idea.

> Whenever you have dynamically allocated memory in a class, you should write your own copy constructor and assignment operator to provide a deep copy of the memory.

### The Spreadsheet Copy Constructor

Here is a declaration for a copy constructor in the Spreadsheet class:

```
class Spreadsheet
{
   public:
   Spreadsheet(int inWidth, int inHeight);
   Spreadsheet(const Spreadsheet& src);
   // Code omitted for brevity
};
```

Code snippet from Spreadsheet\Spreadsheet.h

Here is a first definition of the copy constructor:

```
Spreadsheet::Spreadsheet(const Spreadsheet& src)
{
   mWidth = src.mWidth;
   mHeight = src.mHeight;
   mCells = new SpreadsheetCell* [mWidth];
   for (int i = 0; i < mWidth; i++)
   {
      mCells[i] = new SpreadsheetCell[mHeight];
   }
   for (int i = 0; i < mWidth; i++)
   {
      for (int j = 0; j < mHeight; j++)
      {
         mCells[i][j] = src.mCells[i][j];
      }
   }
}
```

Code snippet from Spreadsheet\SpreadsheetNoCopyFrom.cpp

Note that the copy constructor copies all data members, including mWidth and mHeight, not just the pointer data members. The rest of the code in the copy constructor provides a deep copy of the mCells dynamically allocated two-dimensional array. There is no need to delete the existing mCells because this is a copy constructor and therefore there is no existing mCells yet in this object.

### The Spreadsheet Assignment Operator

Here is the definition for the Spreadsheet class with an assignment operator:

```
class Spreadsheet
{
   public:
   // Code omitted for brevity
   Spreadsheet& operator=(const Spreadsheet& rhs);
   // Code omitted for brevity
};
```

Code snippet from Spreadsheet\Spreadsheet.h

Here is the implementation of the assignment operator for the `Spreadsheet` class, with explanations interspersed. Note that when an object is assigned to, it already has been initialized. Thus, you must free any dynamically allocated memory before allocating new memory. You can think of an assignment operator as a combination of a destructor and a copy constructor. You are essentially “reincarnating” the object with new life (or data) when you assign to it.

The first lines of code in any assignment operator checks for self-assignment.

```cpp
Spreadsheet& Spreadsheet::operator=(const Spreadsheet& rhs)
{
    // Check for self-assignment.
    if (this == &rhs) {
        return *this;
    }
}
```

Code snippet from Spreadsheet\SpreadsheetNoCopyFrom.cpp

This self-assignment check is required, not only for efficiency, but also for correctness. If the preceding self-assignment test was removed, the code will most likely crash on self-assignment, because the second step in the code deletes mCells for the left-hand side and afterwards copies mCells from the right-hand side to the left-hand side. In the case of self-assignment, both sides are the same, so during copying you would access dangling pointers.

Because this is an assignment operator, the object being assigned to already has mCells initialized. You need to free these cells up.

```
// Free the old memory.
for (int i = 0; i < mWidth; i++) {
    delete [] mCells[i];
}
delete [] mCells;
mCells = nullptr;
```

Code snippet from Spreadsheet\SpreadsheetNoCopyFrom.cpp

This chunk of code is identical to the destructor. You must free all the memory before reallocating it, or you will create a memory leak. The next step is to copy the memory.

```cpp
// Copy the new memory.
mWidth = rhs.mWidth;
mHeight = rhs.mHeight;
mCells = new SpreadsheetCell* [mWidth];
for (int i = 0; i < mWidth; i++) {
    mCells[i] = new SpreadsheetCell[mHeight];
    for (int j = 0; j < mHeight; j++) {
        mCells[i][j] = rhs.mCells[i][j];
    }
}
return *this;
```

Code snippet from Spreadsheet\SpreadsheetNoCopyFrom.cpp
