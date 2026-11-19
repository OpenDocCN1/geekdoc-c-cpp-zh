```
printArray(p, 6);

return 0;

}
```

```
6 5 4 3 2 1
```

The reverse function prototype is specified like this:

```
int* reverse(int* list, int size)
```

The return value type is an int pointer. It swaps the first element with the last, second element with the second last, ..., and so on in list, as shown in the following diagram:

![](bbox=[0.3, 0.295, 0.54, 0.335])

The function returns list as a pointer in line 14.

# 11.18 Show the output of the following code.

```
#include <iostream>
using namespace std;

int* f(int list1[], const int list2[], int size)
{
    for (int i = 0; i < size; i++)
        list1[i] += list2[i];

    return list1;
}

int main()
{
    int list1[] = {1, 2, 3, 4};
    int list2[] = {1, 2, 3, 4};
    int* p = f(list1, list2, 4);
    cout << p[0] << endl;
    cout << p[1] << endl;

    return 0;
}
```

# 11.8 Useful Array Functions

The min_element, max_element, sort, random_shuffle, and find functions can be used for arrays.

C++ provides several functions for manipulating arrays. You can use the min_element and max_element functions to return the pointer to the minimal and maximal element in an array, the sort function to sort an array, the random_shuffle function to randomly shuffle an array, and the find function to find an element in an array. All these functions use pointers in the arguments and in the return value. Listing 11.7 gives an example of using these functions.

# LISTING 11.7 UsefulArrayFunctions.cpp

```
#include <iostream>
#include <algorithm>
#include <algorithm>
using namespace std;
void printArray(const int* list, int size)
```