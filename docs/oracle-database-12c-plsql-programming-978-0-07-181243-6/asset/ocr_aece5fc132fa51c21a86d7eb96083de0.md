You can also assign a float or a double by using the respective syntax:

```
```
d := 2.0d; -- This assigns a double of 2.
f := 2.0f; -- This assigns a float of 2.
```
```

These assignments only work with their respective type. A d works with a BINARY_DOUBLE, while an f works with a BINARY_FLOAT.

# Boolean Literals

Boolean literals can be a Boolean variable or expression and can be true, false, or null. This three-valued state of Boolean variables makes it possible that your program can incorrectly handle a not true or not false condition any time the variable is null. Chapter 5 covers how to manage conditional statements to secure expected results.

You can make any of the following assignments to a previously declared BOOLEAN variable:

```
```
b := TRUE; -- This assigns a true state.
b := FALSE; -- This assigns a false state.
b := NULL; -- This assigns a null or default state.
```
```

![](bbox=[0.05, 0.39, 0.7, 0.5])

# Date and Time Literals

Date literals have an implicit conversion from a string literal that maps to the default format mask. The default format masks for dates are DD-MON-RR and DD-MON-YYYY, where DD represents a two-digit day, MON represents a three-character month, RR represents a two-digit relative year, and YYYY represents a four-digit absolute year. Relative years are calculated by counting 50 years forward or backward from the current system clock. You assign a relative or absolute date as follows to previously declared DATE data type variables:

```
```
relative_date := '01-JUN-07'; -- This assigns 01-JUN-2007.
absolute_date := '01-JUN-1907'; -- This assigns 01-JUN-1907.
```
```

Implicit assignment fails when you attempt other format masks, like MON-DD-YYYY. You can explicitly assign date literals by using the TO_DATE or CAST functions. Only the Oracle proprietary TO_DATE function lets you use apply a format mask other than the default. The syntax variations for the TO_DATE function are

```
```
date_1 := TO_DATE('01-JUN-07'); -- Default format mask.
date_2 := TO_DATE('01-JUN-07','MON-DD-YY'); -- Override format mask.
```
```

The CAST function can use either of the default format masks discussed earlier in the section, as shown:

```
```
date_1 := CAST('01-JUN-07' AS DATE); -- Relative format mask.
date_2 := CAST('01-JUN-2007' AS DATE); -- Absolute format mask.
```
```