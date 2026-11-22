| a[0] | a[1] | a[2] | a[3] | a[4] | a[5] | a[6] | a[7] | a[8] | a[9] |
|---|---|---|---|---|---|---|---|---|---|

Here, the array name `a` gives the base address of the array. That is, the address of the first element `a[0]` of the array. So `a` being equivalent to `a[0]` can be regarded as a pointer to integer but in the capacity of a constant pointer. That is, `a` can not be incremented or decremented.

Since `a` is the address of `a[0]`, `*a` is the element stored in the first location. Since `a` is a constant pointer, it can not be incremented to point to the next location. But the expression `(a + 1)` gives the address of the second element `a[1]` of the array. `*(a + 1)` gives the element itself stored at `a[1]`. Similarly, `(a + 2)` is the address of `a[2]` and `*(a + 2)` is the value at `a[2]`.

```
*a = *(a + 0) = a[0]
 *(a + 1) = a[1]
 *(a + 2) = a[2]
 *(a + 3) = a[3]
 *(a + 4) = a[4]
  .
  .
  .
 *(a + i) = a[i]
```

In general, (a + i) gives the address of ith element in the array `a` and `*(a + i)` is the element stored in the ith location of the array.

# Program 11.4 To Illustrate Processing One-dimensional Arrays Using Pointers

```
#include <iostream.h>
int main(void)
{
   int a[10], n, i;
   cout << "Enter no. of elements \n";
   cin >> n;
   cout << "Enter" << n << "elements \n";
   for(i = 0; i < n; i++)
      cin >> *(a + i);
   cout << "The list if elements \n";
   for(i = 0; i < n; i++)
      cout << *(a + i) << " \n";
   return 0;
}
```

# Input-Output:

Enter no. of elements
5