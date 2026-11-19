# LISTING 7.4 PassArrayDemo.cpp

```
#include <iostream>
using namespace std;

void printArray(int list[], int arraySize); // Function prototype

int main()
{
    int numbers[5] = { 1, 4, 3, 6, 8 };
    printArray(numbers, 5); // Invoke the function

    return 0;
}

void printArray(int list[], int arraySize)
{
    for (int i = 0; i < arraySize; i++)
        cout << list[i] << " ";
    }
}
```

![](bbox=[0.105, 0.415, 0.73, 0.445])

In the function header (line 14), `int list[]` specifies that the parameter is an integer array of any size. Therefore, you can pass any integer array to invoke this function (line 9). Note that the parameter names in function prototypes can be omitted. So, the function prototype may be declared without the parameter names `list` and `arraySize` as follows:

```
void printArray(int [], int); // Function prototype
```

> **Note**
> Normally when you pass an array to a function, you should also pass its size in another argument, so that the function knows how many elements are in the array. Otherwise, you will have to hard code this into the function or declare it in a global variable. Neither is flexible or robust.

C++ uses pass-by-value to pass array arguments to a function. There are important differences between passing the values of variables of primitive data types and passing arrays.

+   - For an argument of a primitive type, the argument's value is passed.
+   - For an argument of an array type, the value of the argument is the starting memory address to an array; this value is passed to the array parameter in the function. Semantically, it can be best described as pass-by-sharing, that is, the array in the function is the same as the array being passed. Thus, if you change the array in the function, you will see the change outside the function. Listing 7.5 gives an example that demonstrates this effect.

# LISTING 7.5 EffectOfPassArrayDemo.cpp

```
#include <iostream>
using namespace std;

void m(int, int []);
```