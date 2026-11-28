# Program 11-17

```
```cpp
// This program demonstrates the use of
// the for_each algorithm function.
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

class PrintSquare
{
public:
   void operator()(int a) { cout << a * a << " "; }
};

int main()
{
   vector<int> vec( 1, 2, 3, 4, 5, 6 );

   // print square of each element in the array
   for_each(begin(vec), end(vec), PrintSquare());

   cout << endl;
   return 0;
}
```
```

# Program Output

1 4 9 16 25 36

# Functional Classes in the C++ Library

Function objects are so useful that the C++ library defines a number of classes that can be instantiated to create function objects you can use in your program. The use of these classes requires the inclusion of the `<functional>` header file. Table 11-2 lists those that can be used to compare objects, but you can find information on many more in various resources online.

# Table 11-2 Library Function Objects

| Function Object | Description |
|---|---|
| less<T> | less<T>()( T a, T b ) is true if and only if a < b |
| less_equal<T> | less_equal<T>()( T a, T b ) is true if an only if a <= b |
| greater<T> | greater<T>()( T a, T b ) is true if and only if a > b |
| greater_equal<T> | greater_equal<T>()( T a, T b ) is true if and only if a >= b |

Program 11-18 shows how to use a greater<T> object to sort arrays of doubles and arrays of strings in descending order.