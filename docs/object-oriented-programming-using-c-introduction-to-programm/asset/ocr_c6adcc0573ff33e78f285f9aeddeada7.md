> > In the program in Figure 5-11, you could declare the partNum array as a constant array by using the keyword const in the declaration. Then, by convention, you would name the array using all uppercase letters—for example, PART_NUM. If you took this approach, you would guarantee that no part numbers would be changed in the program.

![](bbox=[0.203, 0.236, 0.703, 0.363])

Figure 5-12 Output of the program in Figure 5-11

# PITFALL: ACCESSING LOCATIONS BEYOND THE ARRAY

If you forgot that the highest array element has a subscript that is one less than the size of the array, you can make the error of “going past” the end of the array, or violating the array bounds. For example, in the program in Figure 5-13, the programmer has accessed an extra element when displaying the array contents. The for statement includes a loop when the loop control variable equals the array size (see shading), instead of remaining under the array size. Figure 5-14 shows the output. The first five array elements display correctly, but the last element, partNum[5], is garbage. The last element accessed is not part of the intended array; it is out of bounds.

```
#include<iostream>
using namespace std;
int main()
{
    const int SZ = 5;
    int partNum[SZ] = {1000, 2000, 3000, 4000, 5000};
    cout << endl << "The part numbers are: " << endl;
    for (int sub = 0; sub <= SZ; ++sub)
        cout << "PartNum[sub] = " << partNum[sub] << endl;
    cout << endl;
    return 0;
}
```

> >> DON'T DO IT
> C++ lets you access an out of bounds element, but it is a logical error to do so.

Figure 5-13 Program that accesses an element beyond the array