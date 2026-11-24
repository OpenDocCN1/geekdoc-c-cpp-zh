enumerators such as MONDAY, TUESDAY, ... are represented internally as the integers 0, 1, 2, ....) If day is of type DayType and week is of type int, the code fragment shown in FIGURE 11.11 sets the entire array to 0. (Notice that by using DayType, the temperature values in the array begin with the first Monday of the year, which is not necessarily January 1.) Another way of looking at a two-dimensional array is to see it as a structure in which each component has two features. Consider the following code:

```
enum Colors {RED, ORANGE, YELLOW, GREEN, BLUE, INDIGO, VIOLET};
enum Makes
{
    FORD, TOYOTA, HYUNDAI, JAGUAR, CITROEN, BMW, FIAT, SAAB
};
const int NUM_COLORS = 7;
const int NUM_MAKES = 8;
float sales[NUM_COLORS][NUM_MAKES]; // Percent of sales by color
:                                     // for each manufacturer
sales[BLUE][JAGUAR] = 0.23;           // Blue cars make up 23% of
sales[RED][FORD] = 0.19;              // Jaguar sales
                                      // Red cars make up 19% of
                                      // Ford sales
```

![](bbox=[0.2, 0.49, 0.8, 0.75])

This data structure uses one dimension to represent the color and the other dimension to represent the make of automobile. In other words, both indexes have semantic content—a concept we discussed in the previous section.

# QUICK CHECK