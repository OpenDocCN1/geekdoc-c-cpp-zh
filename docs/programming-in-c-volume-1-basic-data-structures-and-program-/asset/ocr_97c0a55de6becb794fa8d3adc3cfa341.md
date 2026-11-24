# (5) [Character processing]

```
char c1, c2;
c1 = 'A'+'*'-'4';
c2 = 'A'+'*'-'15';
printf("%c, %d\n", c1, c2);
```

The ASCII value of character A is 65. What is the output of the program above? ( )

+   A) E, 68
+   B) D, 69
+   C) E, D
+   D) Nondeterministic

# (6) [Forced-type conversion]

Suppose we have the following definition: double x = 5.16894;
The output of statement printf(("%%f\n", (int)(x*1000+0.5)/1000.)) is ( )

+   A) 5.16900
+   B) 5.16800
+   C) 0.00000
+   D) The type specifier is inconsistent with the output value, so an error message is displayed.

# (7) [Logic operations]

Which of the following statements is correct about operands of logic operations? ( )

+   A) They can be any valid expressions.
+   B) They must be integers.
+   C) They can be structure-type data.
+   D) They must be 0 or 1.

# (8) [Range]

Suppose any int type number takes up 2 bytes in the memory. What is the range of unsigned int data? ( )

+   A) 0~255
+   B) 1~32767
+   C) 0~65535
+   D) 0~2147483647

# (9) [Base]

Which of the following bases cannot be used in C source programs? ( )

+   A) Hexadecimal
+   B) Octal
+   C) Decimal
+   D) Binary

# (10) [Conditional operator]

Suppose a=1, b=2, c=3, d=4. What is the result of expression
a < b?a : c<d?d : ( )

+   A) 4
+   B) 3
+   C) 2
+   D) 1