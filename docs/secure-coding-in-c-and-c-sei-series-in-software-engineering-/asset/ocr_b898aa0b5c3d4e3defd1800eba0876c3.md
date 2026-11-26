```
01 mytypedef_t x;
02 uintmax_t temp;
03 /* ... */
04 temp = x; /* always secure*/
05
06 /* ... change the value of temp ... */
07
08 if (temp <= MYTYPEDEF_MAX) {
09     x = temp;
10 }
```