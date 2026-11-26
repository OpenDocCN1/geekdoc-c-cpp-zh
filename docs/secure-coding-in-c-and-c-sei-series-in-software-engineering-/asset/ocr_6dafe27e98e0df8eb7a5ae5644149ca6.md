```
01 signed long s11, s12, result;
02
03 /* Initialize s11 and s12 */
04
05 if ( (s12 == 0 ) || ( (s11 == LONG_MIN) && (s12 == -1) ) ) {
06 /* handle error condition */
07 }
08 else {
09 result = s11 % s12;
10 }
```