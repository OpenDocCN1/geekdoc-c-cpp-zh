Given the finite precision of computers, however, you'll actually see this instead of 73.6 degrees.

At 4 o'clock, the temperature is 73.599998 degrees.

You need to round the floating-point value up, which you can do by using the code §4. If instead of just %f. The code §4.1 tells the program that you want your number to be four total places long with one place after the decimal point. That gives you

At 4 o'clock, the temperature is 73.6 degrees.

which is what you want.

# To show variable values:

+   1. Create a new program named temperature.m.
+   2. In temperature.m, enter the code shown in Listing 1.5.
+   3. Save temperature.m.
+   4. Run the temperature.m program. You should see the following: At 4 o'clock, the temperature is 73.6 degrees.

```
```c
#include <stdio.h>
int main(void)
{
 int time = 4;
 float temperature = 73.6;
 printf ("At %i o'clock, the temperature
 is %4.1f degrees.\n", time,
 temperature);
 return 0;
}
```
```

Listing 1.5 Displaying an int and a float variable.