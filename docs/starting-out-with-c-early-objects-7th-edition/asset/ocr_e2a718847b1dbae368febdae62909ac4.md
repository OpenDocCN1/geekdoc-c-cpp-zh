```
// This program uses the & operator to determine a
// variable's address.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   short number;
   float amount;
   char ch;

   short *numberPtr;
   float *amountPtr;
   char *chPtr;

   numberPtr = &number; // The cast to long forces addresses print in decimal
   amountPtr = &amount; // rather than in hexadecimal.
   chPtr = &ch;

   cout << "Address of number is " << (long)numberPtr << endl;
   cout << "Address of amount is " << (long)amountPtr << endl;
   cout << "Address of ch is " << (long)chPtr << endl;

   cout << "Address of number is " << &number << endl;
   cout << "Address of amount is " << &amount << endl;
   cout << "Address of ch is " << &ch << endl;

   cout << "Address of numberPtr is " << &numberPtr << endl;
   cout << "Address of amountPtr is " << &amountPtr << endl;
   cout << "Address of chPtr is " << &chPtr << endl;

   return 0;
}
```

**Program Output**
Address of number is 4488792
Address of amount is 4488794
Address of ch is 4488798
Address of number is 4488792
Address of amount is 4488794
Address of ch is 4488798
Address of numberPtr is 4488768
Address of amountPtr is 4488760
Address of chPtr is 4488768

The value amount specifies the location of the variable amount in the computer's memory. In a sense, it points to amount. A value that represents the address of a memory location, or holds the address of some variable, is called a pointer.

# 10.2 Pointer Variables

**CONCEPT:** A pointer variable is a variable that holds addresses of memory locations.