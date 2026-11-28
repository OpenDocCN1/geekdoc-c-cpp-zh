

donations 数组的元素，arrPtr 数组的元素被设置为指向 donations 数组的元素。

### The selectSort Member Function

The selectSort function is a modified version of the selection sort algorithm. The only difference is that this function sorts an array of pointers. Instead of sorting on the contents of the array’s elements, the array is sorted on the contents of what its elements point to. Here is the pseudocode.

```
For scan is set to the values 0 up to (but not including) the next-
to-last subscript in arrPtr
    Set minIndex variable to scan
    Set minElem pointer to arrPtr[scan]
    For index variable is set to the values from (scan + 1) through
    the next-to-last subscript in arrPtr
        If *(arrPtr[index]) is less than *minElem
            Set minElem to arrPtr[index]
            Set minIndex to index
        End If
    End For
    Set arrPtr[minIndex] to arrPtr[scan]
    Set arrPtr[scan] to minElem
End For
```

Here is the C++ code for the function:

```
void DonationList::selectSort()
{
    int minIndex;
    double *minElem;

    for (int scan = 0; scan < (numDonations - 1); scan++)
    {
        minIndex = scan;
        minElem = arrPtr[scan];
        for(int index = scan + 1; index < numDonations; index++)
        {
            if (*(arrPtr[index]) < *minElem)
            {
                minElem = arrPtr[index];
                minIndex = index;
            }
        }
        arrPtr[minIndex] = arrPtr[scan];
        arrPtr[scan] = minElem;
    }
}
```

### The show Member Function

The show member function simply displays the contents of the donations array sequentially. Here is its pseudocode:

```
For every element in donations Array
    Display the element's contents
End For
```

Here is the function's actual C++ code:

```
void DonationList::show()
{
    for (int count = 0; count < numDonations; count++)
        cout << donations[count] << " ";
    cout << endl;
}
```

### The showSorted Member Function

The showSorted function displays the values pointed to by the elements of the arrPtr array. Here is its pseudocode:

```
For every element in the arrPtr array
    Dereference the element and display what it points to
End For
```

Here is the function's C++ code:

```
void DonationList::showSorted()
{
    for (int count = 0; count < numDonations; count++)
        cout << *(arrPtr[count]) << " ";
    cout << endl;
}
```

### The Entire Class Listing

The class in its entirety is shown here.

### Contents of donlist.h

```
1 #ifndef DONLIST_H
2 #define DONLIST_H
3
4 class DonationList
5 {
6 private:
7     int numDonations;
8     double *donations;
9     double **arrPtr;
10    void selectSort();
11 public:
12   DonationList(int num, double gifts[]);
13  ~DonationList();
14   void show();
15   void showSorted();
16 };
17 #endif
```

### Contents of donlist.cpp

```
#include <iostream> //needed for cout
#include "donlist.h"
using namespace std;

//***********************************************************************
// Constructor. *
// The argument passed to num indicates the number of *
// elements in array passed to gifts. The gifts array *
// holds the list of donation values. The constructor *
// allocates the donations and arrPtr arrays. The gifts *
// array is copied to the donations array. The elements *
// of the arrPtr array are made to point to the elements *
// of the donations array, and then sorted in ascending *
// order by the selectSort function. *
//***********************************************************************
DonationList::DonationList(int num, double gifts[])
{
 numDonations = num;
 if (num > 0)
 {
 // Allocate an array of doubles
 donations = new double[num];
 // Allocate an array of pointers-to-doubles
 arrPtr = new double*[num];
 // Initialize the arrays
 for (int count = 0; count < numDonations; count++)
 {
 donations[count] = gifts[count];
 arrPtr[count] = &donations[count];
 }
 // Now, sort the array of pointers
 selectSort();
 }
}
//***********************************************************************
// Destructor frees the memory allocated by the constructor*
//***********************************************************************
DonationList::~DonationList()
{
 if (numDonations > 0)
 {
 delete[] donations;
 donations = 0;
 delete[] arrPtr;
 arrPtr = 0;
 }
}
//***********************************************************************
// The selectSort function performs a selection sort on the *
// arrPtr array of pointers. The array is sorted on the *
// values its elements point to. *
//******************************************************************
void DonationList::selectSort()
{
   int minIndex;
   double *minElem;

   for (int scan = 0; scan < (numDonations - 1); scan++)
   {
      minIndex = scan;
      minElem = arrPtr[scan];
      for(int index = scan + 1; index < numDonations; index++)
      {
         if (*(arrPtr[index]) < *minElem)
         {
            minElem = arrPtr[index];
            minIndex = index;
         }
      }
      arrPtr[minIndex] = arrPtr[scan];
      arrPtr[scan] = minElem;
   }
}

//******************************************************************
// The show function uses cout to display the donations *
// array in sequential order. *
//******************************************************************
void DonationList::show()
{
   for (int count = 0; count < numDonations; count++)
      cout << donations[count] << " ";
   cout << endl;
}

//******************************************************************
// The showSorted function uses cout to display the values*
// pointed to by the elements of the arrPtr array. Since *
// arrPtr is sorted, this function displays the elements *
// of the donations array in ascending order. *
//******************************************************************
void DonationList::showSorted()
{
   for (int count = 0; count < numDonations; count++)
      cout << *(arrPtr[count]) << " ";
   cout << endl;
}
```

### Implementing the Class

Program 10-19 shows how the class is used. The funds array is initialized with the 15 donation values.

### Program 10-19

```
// This program shows the donations made to the United Cause
// by the employees of CK Graphics, Inc. It displays
// the donations in order from lowest to highest
// and in the original order they were received.
#include <iostream>
#include "donlist.h"
using namespace std;

int main()
{
   double funds[] = {5, 100, 5, 25, 10,
                     5, 25, 5, 5, 100,
                     10, 15, 10, 5, 10 };
   DonationList ckGraphics(15, funds);
   cout << "The donations sorted in ascending order are:\n";
   ckGraphics.showSorted();
   cout << "The donations in their original order are:\n";
   ckGraphics.show();
   return 0;
}
```

### Program Output

按升序排列的捐款为：
5 5 5 5 5 5 10 10 10 10 15 25 25 100 100
按原始顺序排列的捐款为：
5 100 5 25 10 5 25 5 5 100 10 15 10 5 10

When the ckGraphics object is defined, the value 15 is passed to the constructor's num parameter, and the funds array is passed to the gifts parameter. The showSorted member function is called to display the donation values in ascending order (by using the arrPtr array to display them), and the show member function is called to display the values in their original order.

## 10.14 Tying It All Together: Pardon Me, Do You Have the Time?

Professor Susan Gonzalez wants to have her students take some of their tests online and has asked you to write a program to administer the tests. For each student, the program must record the student's starting time, the student's answer for each question, and the student's ending time. Before you write the program, you want to make sure that you can write code to accurately capture a student's start and end time. You decide to write a short program that experiments with the C++ library functions for telling time.

C++ libraries provide a number of data types and functions that can be used to determine the current calendar time. By convention, many computers mark calendar time by the number of seconds that have elapsed since a point in time that has come to be known among computer scientists as the epoch. In case you want to know, the epoch is midnight January 1, 1970.

