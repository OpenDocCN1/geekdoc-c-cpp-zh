References as return types are of primary significance in the context of object-oriented programming. As you will see later in the book, they enable you to do things that would be impossible without them. (This particularly applies to “operator overloading,” which I’ll come to in Chapter 8.) Returning an lvalue reference from a function means that you can use the result of the function on the left side of an assignment statement.

# TRY IT OUT Returning a Reference

Let’s look at an example that illustrates the use of reference return types, and also demonstrates how a function can be used on the left of an assignment operation when it returns an lvalue. This example assumes that you have an array containing a mixed set of values. Whenever you want to insert a new value into the array, you want to replace the element with the lowest value.

```
// Ex5_13.cpp
// Returning a reference
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;

double& lowest(double values[], int length); // Function prototype

int main()
{
   double data[] { 3.0, 10.0, 1.5, 15.0, 2.7, 23.0,
                        4.5, 12.0, 6.8, 13.5, 2.1, 14.0 };
   int len { sizeof(data) / sizeof(data[0]) }; // Number of elements
   for(auto value : data)
      cout << setw(6) << value;
   cout << endl;

   lowest(data, len) = 6.9;     // Change lowest to 6.9
   lowest(data, len) = 7.9;     // Change lowest to 7.9

   cout << endl;
   for(auto value : data)
      cout << setw(6) << value;
   cout << endl;

   return 0;
}

// Function returning a reference
double& lowest(double a[], int len)
{
   int j {};                                     // Index of lowest element
   for(int i {1}; i < len; i++)               // Test for a lower value...
      if(a[j] > a[i])                         // ...if so update j
         j = i;

   return a[j];                                  // Return reference to lowest element
}
```