# TWO TRUTHS AND A LIE: STORING VALUES IN AN ARRAY

+   1. You most often create an array when you want to store a number of related variable elements.
+   2. If you declare an array without a size, but provide six initialization values, C++ creates an array that can use subscripts 0 through 5.
+   3. If you declare a numeric array with 10 elements, but provide initialization values for only three of them, then the other seven are garbage.

# ACCESSING AND USING ARRAY VALUES

Once an array is filled with useful values, you can access and use an individual array element in the same manner you would access and use any single variable of the same type. For example, consider the program shown in Figure 5-6, and the output shown in Figure 5-7.

```
// Demonstrating single variables
// and array variables
#include<iostream>
using namespace std;
int main()
{
    const int SIZE = 5;
    int singleInt = 52;
    int arrayInt[] = { 12, 76 };
    cout << "SingleInt is " << singleInt << endl;
    cout << "First array element is " << arrayInt[0] <<
    endl;
    ++singleInt;
    ++arrayInt[0];
    cout << "After incrementing, " <<
    "singleInt is " << singleInt << endl;
    cout << "After incrementing, " <<
    "first array element is " <<
    arrayInt[0] << endl;
    singleInt = singleInt * 2;
    arrayInt[0] = arrayInt[0] * 2;
    cout << "After doubling, singleInt is " <<
    singleInt << endl;
    cout << "After doubling, first array element is " <<
    arrayInt[0] << endl;
    return 0;
}
```

Figure 5-6 Program that uses single and array variables