> NOTE nullptr was introduced into C++ to remove potential confusion between the literal 0 as an integral value and 0 as a pointer. Having a dual meaning for 0 caused problems in some circumstances. nullptr is of type std::nullptr_t and cannot be confused with a value of any other type. nullptr can be implicitly converted to any pointer type but cannot be implicitly converted to any integral type except type bool.

Because the literal nullptr can be implicitly converted to type bool, you can check the status of the pointer pnumber like this:

```
if (pnumber)
    cout << endl << "pnumber does not point to anything.";
```

nullptr converts the bool value to false, and any other pointer value converts to true. Thus, if pnumber contains nullptr, the if expression will be true and will cause the message to be written to the output stream.

# TRY IT OUT Using Pointers

You can try out various aspects of pointer operations with an example:

```
// Ex4_06.cpp
// Exercising pointers
#include <iostream>
using std::cout;
using std::endl;
using std::hex;
using std::dec;

int main()
{
   long* pnumber {};        // Pointer definition & initialization
   long number1 (55), number2 (99);

   pnumber = &number1;      // Store address in pointer
   *pnumber += 11;          // Increment number1 by 11
   cout << endl
      << "\n number1 = " << number1
      << "\n &number1 = " << hex << pnumber;

   pnumber = &number2;      // Change pointer to address of number2
   number1 = *pnumber*10;   // 10 times number2

   cout << endl
      << "\n number1 = " << dec << number1
      << "\n pnumber = " << hex << pnumber
      << "\n *pnumber = " << dec << *pnumber;

   cout << endl;
   return 0;
}
```