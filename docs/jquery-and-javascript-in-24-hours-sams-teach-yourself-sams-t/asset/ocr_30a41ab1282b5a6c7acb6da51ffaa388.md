# LISTING 12.4 The Full Text of ValuePasser.cpp

```
#include <iostream>
void swap(int x, int y);
int main()
{
   int x = 5, y = 10;
   std::cout << "Main. Before swap, x: " << x
             << " y: " << y << std::endl;
   swap(x,y);
   std::cout << "Main. After swap, x: " << x
             << " y: " << y << std::endl;
   return 0;
}
void swap (int x, int y)
{
   int temp;
   std::cout << "Swap. Before swap, x: " << x
             << " y: " << y << std::endl;
   temp = x;
   x = y;
   y = temp;
   std::cout << "Swap. After swap, x: " << x
             << " y: " << y << std::endl;
}
```

The following output is displayed:

Main. Before swap, x: 5 y: 10
Swap. Before swap, x: 5 y: 10
Swap. After swap, x: 10 y: 5
Main. After swap, x: 5 y: 10

This program initializes two variables in main() and then passes them to the swap() function, which appears to swap them. But when they are examined again in main(), they are unchanged!