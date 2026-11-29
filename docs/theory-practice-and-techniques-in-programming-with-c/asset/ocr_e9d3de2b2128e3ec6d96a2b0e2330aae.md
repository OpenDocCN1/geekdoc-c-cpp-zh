```
```
cin >> n[j];
}
```
`b = average(n, size);`
```
cout << "Average of numbers= " << b << endl;
return 0;
}
```
```

Output

Enter the size of array
4
Value of n[0] :
47
Value of n[1] :
74
Value of n[2] :
45
Value of n[3] :
56
Average of numbers= 55.5

The code is similar to the previous one except that we passed the size of array explicitly - float average(float a[], int size). We can also pass an array to a function using pointers. Let’s see how.

```
```cpp
#include <iostream>
```
```