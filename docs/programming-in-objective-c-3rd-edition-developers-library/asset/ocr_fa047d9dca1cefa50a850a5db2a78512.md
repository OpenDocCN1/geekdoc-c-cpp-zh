```
exchange (p1, p2);
NSLog (@"i1 = %i, i2 = %i", i1, i2);

exchange (&i1, &i2);
NSLog (@"i1 = %i, i2 = %i", i1, i2);

[pool drain];
return 0;
}
```

| Program 13.14 Output |
| :--- |
| i1 = -5, i2 = 66 |
| i1 = 66, i2 = -5 |
| i1 = -5, i2 = 66 |

The purpose of the exchange function is to interchange the two integer values that its two arguments point to. The local integer variable temp is used to hold one of the integer values while the exchange is made. Its value is set equal to the integer that pint1 points to. The integer that pint2 points to is then copied into the integer that pint1 points to, and the value of temp is then stored in the integer that pint2 points to, thus making the exchange complete.

The main routine defines integers i1 and i2 with values of -5 and 66, respectively. Two integer pointers, p1 and p2, are then defined and set to point to i1 and i2, respectively. The program next displays the values of i1 and i2 and calls the exchange function, passing the two pointers (p1 and p2) as arguments. The exchange function exchanges the value contained in the integer that p1 points to with the value contained in the integer that p2 points to. Because p1 points to i1, and p2 to i2, the function exchanges the values of i1 and i2. The output from the second NSLog call verifies that the exchange worked properly.

The second call to exchange is a bit more interesting. This time, the arguments passed to the function are pointers to i1 and i2 that are manufactured on the spot by applying the address operator to these two variables. Because the expression &i1 produces a pointer to the integer variable i1, this is in line with the type of argument your function expects for the first argument (a pointer to an integer). The same applies to your second argument. As you can see from the program's output, the exchange function did its job and switched the values of i1 and i2 to their original values.

Study Program 13.14 in detail. It illustrates with a small example the key concepts when dealing with pointers in Objective-C.

# Pointers and Arrays

If you have an array of 100 integers called values, you can define a pointer called valuesPtr, which you can use to access the integers contained in this array with the following statement:

```
int *valuesPtr;
```