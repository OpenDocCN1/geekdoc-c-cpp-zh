# Initializing Arrays

To initialize an array in its definition, you put the initializing values in an initializer list. Here's an example:

```
int engine_size[5] { 200, 250, 300, 350, 400 };
```

The array has the name engine_size and has five elements that each store a value of type int. The values in the initializing list correspond to successive index values, so in this case engine_size[0] has the value 200, engine_size[1] the value 250, engine_size[2] the value 300, and so on.

You must not specify more initializing values than there are elements in the array, but you can include fewer. If there are fewer, the values are assigned to successive elements, starting with the first — which is the one corresponding to index 0. Array elements for which you don't provide a value are initialized with zero. This isn't the same as supplying no initializing list. Without an initializing list, the array elements contain junk values. You can initialize all array elements to zero with an empty initializer list. For example:

```
long data[100] {}; // Initialize all elements to zero
```

You can also omit the dimension of an array, provided you supply initializing values. The number of array elements will be the number of initializing values. For example:

```
int value[] { 2, 3, 4 };
```

This defines an array with three elements that have initial values 2, 3, and 4.

> NOTE The older syntax for initializing arrays has = preceding the initializer list, thus:
> int value[] = { 2, 3, 4 };
> This syntax is still valid so you will come across it from time to time.

# TRY IT OUT Initializing an Array

This example demonstrates that you'll have junk values in arrays that you don't initialize:

```
// Ex4_02.cpp
// Demonstrating array initialization
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;
int main()
{
   int value[5] { 1, 2, 3, 4 };
   cout << endl;
   for(int i {}; i < 5; i++)
```