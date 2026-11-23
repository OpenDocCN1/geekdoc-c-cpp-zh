# DISPLAY 12.3 Application File Using DigitalTime

```
```cpp
//Application file timedemo.cpp (your system may require some suffix
//other than .cpp): This program demonstrates use of the class DigitalTime.
#include <iostream>
#include "dtime.h"
using namespace std;

int main( )
{
    DigitalTime clock, old_clock;

    cout<< "Enter the time in 24-hour notation: ";
    cin>> clock;
    old_clock = clock;
    clock.advance(15);
    if (clock == old_clock)
        cout << " Something is wrong.";
    cout << "You entered " << old_clock << endl;
    cout << " 15 minutes later the time will be "
         << clock << endl;

    clock.advance(2, 15);
    cout << "2 hours and 15 minutes after that\n"
         << " the time will be "
         << clock << endl;

    return 0;
}
```
```

# Sample Dialogue

![](bbox=[0.1, 0.65, 0.65, 0.75])

only a conceptual copying. The compiler acts as if the contents of dtime.h were copied into each file that has the include directive. However, if you look in that file after it is compiled, you will only find the include directive; you will not find the contents of the file dtime.h.
Once the implementation file and the application file are compiled, you still need to connect these files so that they can work together. This is called