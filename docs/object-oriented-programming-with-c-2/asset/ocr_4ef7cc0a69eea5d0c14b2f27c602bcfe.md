displays 2376 with the zeros after the decimal point truncated.

```
cout.precision(2);
cout << f;
```

In spite of the precision setting, here also, the value is displayed as 2376 with the zeros after the decimal point truncated. Later, we will learn to display the decimal point and the trailing zeros.

The member function fill() is used to pad the unused positions in the specified width for values with a desired character. This is normally used while printing amount in figures on cheques and demand drafts to prevent malicious tampering with the amounts.

```
int a = 2345,
cout.width(8);
cout.fill('*');
cout << a;
```

would display as:

| * | * | * | * | 2 | 3 | 4 | 5 |

Similar to the precision(), the fill() also affects all the values, which are displayed after its call.

When we display a value within a specified width, which is greater than the number of digits or characters of the value, irrespective of whether it is numeric or non-numeric, it occupies the right portion of the width. Normally we would prefer to display the numeric data to the right of the specified width (right justification) and strings to the left of the specified width (left justification) for better appealing of the outputs. When we need to display very small and very big floating point values, we prefer to use the exponential notation. These and many other formatting features are added to the display of outputs with the help of the flags of class ios.

The member function setf() is to set various flags, each of which will play a role in formatting the outputs. Since they are defined in the ios class, they are preceded by ios::. The list of them and their purpose are depicted in Table 17.1.

# EXAMPLE

+   - `cout.setf(ios::left);`
+     enforces left justification.
+   
+   - `cout.setf(ios::showpoint);`
+     enforces the display of the decimal point in the case of floating values.
+   
+   - `cout.setf(ios::showpos);`
+     enforces the display of + sign before a positive number.