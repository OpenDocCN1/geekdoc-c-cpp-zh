3) The last loop iteration is when i = 2. Once we get the correct item into array[1], by default, array[0] must store the minimum value of the whole list.

The key point to take away from this analysis is that when dealing with arrays and indexes, a programmer must pay careful attention to details and be consistent in how she indexes an array throughout an entire piece of code. This code can easily be written with i = length -1 at the beginning, but then the rest of the code must be written to be consistent to this initial setting.

Even after writing this code, we have no idea whether or not it works. In order to start verifying its correctness, we must write a main function that calls our sort function. Using our previously written print function, we can run a simple test as follows:

```
#include <stdio.h>

int main() {
    int e[] = {6, 2, 4, 5, 1, 9, 3};
    print(a, 7);
    sort(a, 7);
    print(a, 7);
    return 0;
}
```

When running this main (assuming the rest of the requisite functions are also in the file), we get the following output:

```
6 2 4 5 1 9 3
1 2 3 4 5 6 9
```

# Testing the Sort Function

This indicates that for the specific input array, a our sort function worked correctly. However, this isn't very good proof that the function works in general. If we want more evidence of its correctness, we must test more. But as you can imagine, coming up with enough individual test cases by hand may get tedious. It's important to come up with "corner" cases to test by hand, but when possible, this should be supplemented by randomly generated cases. For the sorting problem, one should test an array with one value, an array with two values in both orders, and an array with three values in all six possible orders. In addition, two good comer cases to try are larger arrays in both ascending and descending order. All of these test can be reasonably run by editing the main shown previously and visually inspecting the out-