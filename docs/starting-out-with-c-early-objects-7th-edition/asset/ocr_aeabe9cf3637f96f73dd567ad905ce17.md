41. Declare a structure named TempScale, with the following members:

```
typedef struct {
    double celsius;
    double fahrenheit;
}
```

Next, declare a structure named reading, with the following members:

```
struct reading {
    int id;
    struct TempScale temperature; // a TempScale structure
    variable
```

Next, define a reading structure variable named today.

Now write statements that will store the following data in the reading variable.

+   - Wind speed: 37 mph
+   - Humidity: 32%
+   - Fahrenheit temperature: 32 degrees
+   - Celsius temperature: 0 degrees

42. Write a function called showReading. It should have a parameter that accepts a Reading structure variable (see question 41) and should display the values of the structure's member variables on the screen.

43. Write a function called inputReading that has a parameter to accept a Reading structure reference variable (see question 41). The function should ask the user to enter values for each member of the structure.

44. Write a function called getReading, which returns a Reading structure (see question 41). The function should ask the user to enter