# REMAINDER Function

The REMAINDER function lets you find the remainder of a division operation, like the MOD function. It returns a 0 when there is no remainder and returns the integer of any remainder when one exists. The prototype is

```
REMAINDER (dividend, divisor)
```

The REMAINDER function behaves differently depending on whether the dividend and divisor are NUMBER data types or data types linked to the local math libraries, like BINARY_FLOAT and BINARY_DOUBLE. More or less, the results are slightly more meaningful with BINARY_FLOAT and BINARY_DOUBLE because you get a NaN (not a number) when the divisor is 0. You get a numeric or value error (PLS-06502) when the actual parameters are NUMBER data types. You can use it as follows:

```
SQL> DECLARE
 2   n NUMBER := 16;
 3   m NUMBER := 3;
 4
 5   BEGIN
 6     dbms_output.put_line('Remainder ['||REMAINDER(n,m)||']');
 7   END;
 8   /
```

It prints

Remainder [1]

The difference between the REMAINDER and MOD functions can best be shown by using a real number as the divisor. This program uses both functions:

```
SQL> DECLARE
 2   n NUMBER := 16;
 3   m NUMBER := 3.24;
 4
 5   BEGIN
 6     dbms_output.put_line('Remainder ['||REMAINDER(n,m)||']');
 7     dbms_output.put_line('Remainder ['||MOD(n,m)||']');
 8   END;
 9   /
```

There are two perspectives on this problem. One divides the dividend by the divisor and returns either a positive integer as the remainder or 0. This works when the dividend and divisor are positive integers. The MOD function uses this method; when the divisor is 3.24 and the dividend is 4, there are four whole 3.24 values, or 12.96, in 16. The divisor minus the dividend times 4 yields a remainder of 3.04.

The other perspective approximates the least remainder of the division. This means that when the remainder is greater than half the dividend, it looks for the next whole division value. The remainder in this case is the difference between what the number is and what the next higher number would be without a remainder. The REMAINDER function uses the same divisor but finds the closest possible result, or the world as it should be. From this perspective, there should be five whole 3.24 values, or 16.2, in the dividend, which leaves a remainder of –0.2.