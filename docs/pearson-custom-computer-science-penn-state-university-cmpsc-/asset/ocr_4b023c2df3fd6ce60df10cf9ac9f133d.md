+   NOTE: So far you've seen three different uses of the asterisk in C++:
+   * As the multiplication operator, in statements such as `distance = speed * time;`
+   * In the definition of a pointer variable, such as `int *ptr = nullptr;`
+   * As the indirection operator, in statements such as `*ptr = 100;`

# The Relationship Between Arrays and Pointers

**CONCEPT:** Array names can be used as constant pointers, and pointers can be used as array names.

An array name, without brackets and a subscript, actually represents the starting address of the array. This means that an array name is really a pointer. Program 5 illustrates this by showing an array name being used with the indirection operator.

# Program 5.

```
// This program shows an array name being dereferenced with the *
// operator.
#include <iostream>
using namespace std;

int main()
{
   short numbers[] = {10, 20, 30, 40, 50};

   cout << "The first element of the array is ";
   cout << *numbers << endl;
   return 0;
}
```

# Program Output

The first element of the array is 10

Because numbers works like a pointer to the starting address of the array, the first element is retrieved when numbers is dereferenced. So how could the entire contents of an array be retrieved using the indirection operator? Remember, array elements are stored together in memory, as illustrated in Figure 5.

It makes sense that if numbers is the address of numbers[0], values could be added to numbers to get the addresses of the other elements in the array. It's important to know, however, that pointers do not work like regular variables when used in mathematical statements. In C++, when you add a value to a pointer, you are actually adding that value times