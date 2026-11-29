The program has the following output:

```
0 1 1 2 2 3 3 4 4 5 5 6 6 7 7 8 8 9 9
-1 -1 -1 -1 -1 -1 -1 -1 -1 -1
min(): 0
max(): 9.9
sum(): 49.5
```

0 1 1 2 2 3 3 4 4 5 5 6 6 7 7 8 8 9 9

Since C++11, you can use range-based for loops to process the elements, because valarrays provide global begin() and end() functions (see Section S2.3, page 1139):

```
// print valarray (since C++11):
template <typename T>
void printValarray (const valarray<T>& va)
{
    for (const T& elem : va) {
        cout << elem << ' ';
    }
    cout << endl;
}
```

# Transcendental Functions

The transcendental operations (trigonometric and exponential) are defined as equivalent to the numeric operators. In general, the operations are performed with all elements in the valarrays. For binary operations, one of the operands may be a single value instead, which is used as one operand, with all elements of the valarrays as the other operand.

All these operations are defined as global functions instead of member functions in order to provide automatic type conversion for subsets of valarrays for both operands (subsets of valarrays are covered in Section S2.2, page 1121).

Here is a second example of the use of valarrays. It demonstrates the use of transcendental operations:

```
// num/valarray2.cpp
#include <iostream>
#include <valarray>
using namespace std;

// print valarray
template <typename T>
void printValarray (const valarray<T>& va)
{
    for (int i=0; i<va.size(); i++) {
        cout << va[i] << ' ';
    }
}
```