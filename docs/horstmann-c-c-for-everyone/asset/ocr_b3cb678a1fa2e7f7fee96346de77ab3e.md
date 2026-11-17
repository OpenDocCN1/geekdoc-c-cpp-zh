Note the set of directives that bracket the header file:

```
#ifndef CASHREGISTER_H
#define CASHREGISTER_H
...
#endif
```

Suppose a file includes two header files: cashregister.h, and another header file that itself includes cashregister.h. The effect of the directives is to skip the file when it is encountered the second time. If we did not have that check, the compiler would complain when it saw the definition for the CashRegister class twice. (Sadly, it doesn't check whether the definitions are identical.)

The source file for the CashRegister class simply contains the definitions of the member functions (including constructors).

Note that the source file cashregister.cpp includes its own header file cashregister.h. The compiler needs to know how the CashRegister class is defined in order to compile the member functions.

# ch09/cashregister.cpp

```
#include "cashregister.h"

CashRegister::CashRegister()
{
   clear();
}

void CashRegister::clear()
{
   item_count = 0;
   total_price = 0;
}

void CashRegister::add_item(double price)
{
   item_count++;
   total_price = total_price + price;
}

double CashRegister::get_total() const
{
   return total_price;
}

int CashRegister::get_count() const
{
   return item_count;
}
```

Note that the function comments are in the header file, because comments are a part of the interface, not the implementation.

The cashregister.cpp file does not contain a main function. There are many potential programs that might make use of the CashRegister class. Each of these programs will need to supply its own main function, as well as other functions and classes.