which is equivalently to

```
typedef int* intPointer;
void f(intPointer p1, intPointer& p2)
```

Consider invoking function f(q1, q2) with two pointers q1 and q2:

+   - The pointer q1 is passed to p1 by value. So *p1 and *q1 point to the same contents. If function f changes *p1 (e.g., *p1 = 20), *q1 is changed too. However, if function f changes p1 (e.g., p1 = somePointerVariable), q1 is not changed.
+   - The pointer q2 is passed to p2 by reference. So q2 and p2 are now aliases. They are essentially the same. If function f changes *p2 (e.g., *p2 = 20), *q2 is changed too. If function f changes p2 (e.g., p2 = somePointerVariable), q2 is changed too.

Listing 6.14, SwapByValue.cpp, demonstrated the effect of pass-by-value. Listing 6.17, SwapByReference.cpp, demonstrated the effect of pass-by-reference with reference variables. Both examples used the swap function to demonstrate the effect. We now give an example of passing pointers in Listing 11.4.

# LISTING 11.4 TestPointerArgument.cpp

![](bbox=[0.75, 0.38, 0.8, 0.41])

VideoNote
Pass pointer arguments

```
#include <iostream>
using namespace std;

// Swap two variables using pass-by-value
void swap1(int n1, int n2)
{
    int temp = n1;
    n1 = n2;
    n2 = temp;
}

// Swap two variables using pass-by-reference
void swap2(int& n1, int& n2)
{
    int temp = n1;
    n1 = n2;
    n2 = temp;
}

// Pass two pointers by value
void swap3(int* p1, int* p2)
{
    int temp = *p1;
    *p1 = *p2;
    *p2 = temp;
}

// Pass two pointers by reference
void swap4(int* &p1, int* &p2)
{
    int* temp = p1;
    p1 = p2;
    p2 = temp;
}

int main()
```

pass-by-value

pass-by-reference

pass a pointer by value

pass a pointer by reference