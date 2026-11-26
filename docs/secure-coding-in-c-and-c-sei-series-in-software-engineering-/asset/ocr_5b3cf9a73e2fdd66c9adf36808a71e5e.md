```
01 signed int si1, si2, sum;
02
03 /* Initialize si1 and si2 */
04
05 unsigned int usum = (unsigned int)si1 + si2;
06
07 if ((usum ^ si1) & (usum ^ si2) & INT_MIN) {
08 /* handle error condition */
09 } else {
10 sum = si1 + si2;
11 }
```