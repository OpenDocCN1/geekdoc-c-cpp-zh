40. A Car structure is declared as follows:

```
struct Car
{
    string make,
           model;
    int    year;
    double cost;
}
Car(string mk, string md, int y, double c)
{
    make = mk; model = md; year = y; cost = c;
}
);
```

Write a definition statement that defines a Car structure variable initialized with the following information:

| Make: Ford | Model: Mustang |
| Year: 2010 | Cost: $22,495 |

41. Declare a structure named TempScale, with the following members:

```
fahrenheit: a double
celsius: a double
```

Next, declare a structure named Reading, with the following members:

```
windSpeed: an int
humidity: a double
temperature: a TempScale structure variable
```

Next, define a Reading structure variable named today.

Now write statements that will store the following data in the Reading variable.

+   - Wind speed: 37 mph
+   - Humidity: 32%
+   - Fahrenheit temperature: 32 degrees
+   - Celsius temperature: 0 degrees

42. Write a function called showReading. It should have a parameter that accepts a Reading structure variable (see question 41) and should display the values of the structure’s member variables on the screen.

43. Write a function called inputReading that has a parameter to accept a Reading structure reference variable (see question 41). The function should ask the user to enter values for each member of the structure.

44. Write a function called getReading, which returns a Reading structure (see question 41). The function should ask the user to enter values for each member of a Reading structure, and then return the structure.

45. Write the declaration of a union called Items with the following members. Then define an Items union variable named anItem.

```
alpha: a character   // 1 byte
num: an integer      // 4 bytes
bignum: a long integer // 4 bytes
real: a double       // 8 bytes
```

46. How many bytes of memory will be allocated for anItem?