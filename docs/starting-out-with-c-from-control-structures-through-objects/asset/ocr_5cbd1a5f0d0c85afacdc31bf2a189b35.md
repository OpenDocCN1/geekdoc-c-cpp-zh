> > **NOTE:** Notice that C++ allows you to spread the initialization list across multiple lines.
> > Both of the following array definitions are equivalent:
> >
> > ```cpp
> > double coins[5] = {0.05, 0.1, 0.25, 0.5, 1.0};
> > double coins[5] = {0.05,
> >                     0.1,
> >                     0.25,
> >                     0.5,
> >                     1.0};
> > ```

Program 7-7 shows an example with a string array that is initialized with strings.

# Program 7-7

```
```cpp
// This program initializes a string array.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   const int SIZE = 9;
   string planets[SIZE] = { "Mercury", "Venus", "Earth", "Mars",
                            "Jupiter", "Saturn", "Uranus",
                            "Neptune", "Pluto (a dwarf planet)" };

   cout << "Here are the planets:\n";
   for (int count = 0; count < SIZE; count++)
      cout << planets[count] << endl;
   return 0;
}
```
```

# Program Output

```
Here are the planets:
Mercury
Venus
Earth
Mars
Jupiter
Saturn
Uranus
Neptune
Pluto (a dwarf planet)
```

Program 7-8 shows a character array being initialized with the first ten letters of the alphabet. The array is then used to display those characters' ASCII codes.