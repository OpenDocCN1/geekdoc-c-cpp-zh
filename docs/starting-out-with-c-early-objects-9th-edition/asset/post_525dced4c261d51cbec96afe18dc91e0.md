
## Program 10-15 (continued)

```
// Return a pointer to the array
return array;
}
```

## Program Output with Example Input Shown in Bold

```
2712
9656
24493
12483
7633
```

A function can safely return a pointer to dynamically allocated storage that has not yet been deleted. In contrast, functions should not return pointers to local variables because the storage for such variables is automatically deallocated upon return. Consider the following function, which returns the address of a local array:

```
int *errSquares(int n)
{
// Assume n is less than 100, use local array
int array[100];

// Fill the array with squares
for (int k = 0; k < n; k++)
array[k] = (k+1) * (k+1);

// Return base address of local array
return array;
}
```

A call such as

```
int * arr = errSquares(5);
```

will return the address of an array that has already been deallocated. Trying to access an element of such an array, as in

```
cout << arr[0];
```

will result in a reference to nonexistent storage and cause an error.

![](img/b0fd593dc94af7459b788a558d2ae110_710_0.png)

> NOTE: Storage for a static local variable is not deallocated upon return, so a function returning a pointer to such a variable will not trigger the kind of error we are talking about here. Such a function, however, may cause other types of errors whose discussion is beyond the scope of this book.

## Stopping Memory Leaks

It is important for programs that use dynamically allocated memory to ensure that each call to new is eventually followed by a call to delete that frees the allocated memory and returns it to the heap. A program that fails to do this will suffer from memory leaks, a condition in which the program loses track of dynamically allocated storage and therefore never calls delete to free the memory. There are two rules of thumb that are helpful when trying to avoid memory leaks:

- Whenever possible, the function that invokes new to allocate storage should also be the function that invokes delete to deallocate the storage.
- A class that needs to dynamically allocate storage should invoke new in its constructors and invoke the corresponding delete in its destructor. Because the destructor is automatically called by the system whenever an object is deleted or goes out of scope, a delete statement placed in a destructor will always be called.

By following these rules whenever possible, you will always be able to find the delete operation that corresponds to a given call to new, thereby verifying that a particular call to new does not result in a memory leak. Program 10-16 is an example of a program that follows these rules. Note that the Squares class allocates dynamic memory in its constructor and has a delete statement in its destructor. Also, the allocation of memory for the Squares object (line 57) and its subsequent deletion (Line 61) are in the same function, namely, main. The program is garnished with output statements in strategic places to show when the new and delete operators in constructors and destructors are called.

## Program 10-16

```
1 // This program illustrates the use of constructors
2 // and destructors in the allocation and deallocation of memory.
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 class Squares
8 {
9 private:
10 int length; // How long is the sequence
11 int *sq; // Dynamically allocated array
12 public:
13 // Constructor allocates storage for sequence
14 // of squares and creates the sequence
15 Squares(int len)
16 {
17 length = len;
18 sq = new int[length];
19 for (int k = 0; k < length; k++)
20 {
21 sq[k] = (k+1)*(k+1);
22 }
23 // Trace
24 cout << "Construct an object of size " << length << endl;
25 }
26 // Print the sequence
27 void print()
28 {
29 for (int k = 0; k < length; k++)
30 cout << sq[k] << " ";
31 cout << endl;
32 }
33 // Destructor deallocates storage
```

## Program 10-16 (continued)

```
~Squares()
{
   delete [ ] sq;
   // Trace
   cout << "Destroy object of size " << length << endl;
}
};
//**************************************************************
// Outputs the sequence of squares in a *
// Squares object *
//**************************************************************
//
void outputSquares(Squares *sqPtr)
{
   cout << "The list of squares is: ";
   sqPtr->print();
}
//**************************************************************
//
int main()
{
   // Main allocates a Squares object
   Squares *sqPtr = new Squares(3);
   outputSquares(sqPtr);
   // Main deallocates the Squares object
   delete sqPtr;
   return 0;
}
```

## Program Output

Construct an object of size 3
The list of squares is: 1 4 9
Destroy object of size 3

## Checkpoint

### 10.9 Assuming array is an array of ints, which of the following program segments will display “True” and which will display “False”?

- A) if (array < array[1])
   cout << "True";
   else
   cout << "False";
- B) if (&array[4] < &array[1])
   cout << "True";
   else
   cout << "False";
- C) if (array != &array[2])
   cout << "True";
   else
   cout << "False";
- D) if (array != &array[0])
    cout << "True";
else
    cout << "False";

### 10.10 Give an example of the proper way to call the following function in order to negate the variable int num = 7;

```
void makeNegative(int *val)
{
    if (*val > 0)
        *val = -(*val);
}
```

### 10.11 Complete the following program skeleton. When finished, the program should ask the user for a length (in inches), convert that value to centimeters, and display the result. You are to write the function convert. (Note: 1 inch = 2.54 cm. Do not modify function main.)

```
#include <iostream>
#include <iomanip>
using namespace std;

// Write your function prototype here.

int main()
{
    double measurement;

    cout << "Enter a length in inches, and I will convert\n";
    cout << "it to centimeters: ";
    cin >> measurement;
    convert(&measurement);
    cout << setprecision(4);
    cout << fixed << showpoint;
    cout << "Value in centimeters: " << measurement << endl;
    return 0;
}

// Write the function convert here.
//
```

### 10.12 Look at the following array definition:
const int numbers[SIZE] = { 18, 17, 12, 14 };
Suppose we want to pass the array to the function processArray in the following manner:
processArray(numbers, SIZE);
Which of the following function headers is the correct one for the processArray function?

- A) void processArray(const int *array, int size)
- B) void processArray(int * const array, int size)

### 10.13 Assume ip is a pointer to an int. Write a statement that will dynamically allocate an integer variable and store its address in ip, then write a statement that will free the memory allocated in the statement you just wrote.

- 10.14 Assume ip is a pointer to an int. Write a statement that will dynamically allocate an array of 500 integers and store its address in ip, then write a statement that will free the memory allocated in the statement you just wrote.
- 10.15 What is a null pointer?
- 10.16 Give an example of a function that correctly returns a pointer.
- 10.17 Give an example of a function that incorrectly returns a pointer.

## 10.11 Pointers to Class Objects and Structures

CONCEPT: Pointers and dynamic memory allocation can be used with class objects and structures.

Declaring a pointer to a class is the same as declaring any other pointer type. For example, if Rectangle is defined as

```
class Rectangle
{
int width, height;
};
```

you can declare a pointer to Rectangle and create a Rectangle object by writing

```
Rectangle *pRect = nullptr; // Pointer to Rectangle
Rectangle rect; // Rectangle object
```

and you can assign the address of rect to pRect as follows:

```
pRect = &rect;
```

Now suppose that you want to access the members of the Rectangle object through the pointer pRect. Because *pRect is just another way of accessing rect, you might think that the expression

```
*pRect.width
```

will access rect.width, but this is not so. The reason is that the dot selector has higher priority than the * operator, so *pRect.width is equivalent to *(pRect.width). This last expression is a type error. To get it right, you must use parentheses to force the indirection operator * to be applied first, as shown here:

```
(*pRect).width
```

The following statements will correctly set the dimensions of the rectangle to 10 and 20.

```
(*pRect).width = 10;
(*pRect).height = 20;
```

The combined use of parentheses, the indirection operator, and the dot selector to access members of class objects via pointers can result in expressions that are hard to read. To solve this problem, C++ provides the structure pointer operator -> to use when you want to access a member of a class object through a pointer. It consists of a hyphen – and a greater-than symbol > written next to each other to look like an arrow. Using this operator, you can set the dimensions of the rectangle with these statements:

```
pRect->width = 10;
pRect->height = 20;
```
