# FIGURE 10.10 (continued)

```
78. /*
79.  * Complex output function displays value as (a + bi) or (a – bi),
80.  * dropping a or b if they round to 0 unless both round to 0
81. */
82. void
83. print_complex(complex_t c) /* input – complex number to display */
84. {
85.    double a, b;
86.    char sign;
87.
88.    a = c.real;
89.    b = c.imag;
90.
91.   printf("");
92.
93.   if (fabs(a) < .005  &&  fabs(b) < .005) {
94.      printf("%-2f", 0.0);
95.   } else if (fabs(b) < .005) {
96.      printf("%-2f", a);
97.   } else if (fabs(a) < .005) {
98.      printf("%-2fi", b);
99.   } else {
100.      if (b < 0)
101.         sign = '-';
102.      else
103.         sign = '+';
104.      printf("%-2f %c %-2fi", a, sign, fabs(b));
105.   }
106.
107.   printf("");
108. }
109.
110. /*
111.  * Returns sum of complex values c1 and c2
112. */
113. complex_t
114. add_complex(complex_t c1, complex_t c2) /* input – values to add   */
```