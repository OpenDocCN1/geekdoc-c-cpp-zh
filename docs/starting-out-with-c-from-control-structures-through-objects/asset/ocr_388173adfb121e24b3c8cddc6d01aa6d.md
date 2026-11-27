# Comparing Structure Variables

You cannot perform comparison operations directly on structure variables. For example, assume circle1 and circle2 are Circle structure variables. The following statement will cause an error.

```
if (circle1 == circle2) // Error!
```

In order to compare two structures, you must compare the individual members, as shown in the following code.

```
if (circle1.radius == circle2.radius &&
    circle1.diameter == circle2.diameter &&
    circle1.area == circle2.area)
```

# 11.4 Initializing a Structure

CONCEPT: The members of a structure variable may be initialized with starting values when the structure variable is defined.

A structure variable may be initialized when it is defined, in a fashion similar to the initialization of an array. Assume the following structure declaration exists in a program:

```
struct CityInfo
{
    string cityName;
    string state;
    long population;
    int distance;
};
```

A variable may then be defined with an initialization list, as shown in the following:

```
CityInfo location = {"Asheville", "NC", 50000, 28};
```

This statement defines the variable location. The first value in the initialization list is assigned to the first declared member, the second value in the initialization list is assigned to the second member, and so on. The structure variable is initialized in the following manner:

+   - The string “Asheville” is assigned to location.cityName
+   - The string “NC” is assigned to location.state
+   - 50000 is assigned to location.population
+   - 28 is assigned to location.distance

You do not have to provide initializers for all the members of a structure variable. For example, the following statement only initializes the cityName member of location:

```
CityInfo location = {"Tampa"};
```