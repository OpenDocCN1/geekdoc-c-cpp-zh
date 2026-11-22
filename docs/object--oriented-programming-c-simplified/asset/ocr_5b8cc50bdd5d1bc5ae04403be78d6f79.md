```
/*PROG 5.5 DEMO OF RECURSION */

#include <iostream.h>
#include <stdlib.h>
#include <conio.h>
void main ( )
{
    static int t;
    clrscr ( );
    if(t == 7)
    {
        cout << "Quitn ";
        exit(0);
    }
    cout << endl << "Hello from main" << < + + t;
    main( );
}
OUTPUT :
Hello from main1
Hello from main2
Hello from main3
Hello from main4
Hello from main5
Hello from main6
Hello from main7
```

EXPLANATION : A static variable persists even when function execution comes to an end and its default initial value is 0. When main ( ) executes for the first time value of t is 0. if condition falls and count after it executes. When control reaches at main ( ) the recursion starts as we are calling main from main. The main starts again for this call with value of t =1. Note static int t; statement is executed only once. cout after if gets executed and main ( ) is called again, this time with value of t=2. This continues until t does not become 5. When t becomes 5, if condition satisfies and recursion stops.

If we do not take t as static in the above program our program will be put into an infinite loop as there will be no condition which stops recursion. As each time main is called a new t will be initialized with a new value, so there will be no effect of incrementing t in the cout statement.