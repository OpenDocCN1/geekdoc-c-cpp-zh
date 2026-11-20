```
/* more lines of program */
*pj = j + 5 ;
j = *pj + 5 ;
pj = pj ;
*pi = i + j ;
```

Each integer quantity occupies 2 bytes of memory. The value assigned to i begin at (hexadecimal) address F9C and the value assigned to j begins at address F9E. Match the value represented by left hand side quantities with the right.

| 1. &i | a. 30 |
| --- | --- |
| 2. &j | b. F9E |
| 3. pj | c. 35 |
| 4. *pj | d. FA2 |
| 5. i | e. F9C |
| 6. pi | f. 67 |
| 7. *pi | g. unspecified |
| 8. ( pi + 2 ) | h. 65 |
| 9. (*pi + 2) | i. F9E |
| 10. * ( pi + 2 ) | j. F9E |
| | k. FA0 |
| | l. F9D |

# (c) Match the following with reference to the following program segment:

```
int x[3][5] = {
    { 1, 2, 3, 4, 5 },
    { 6, 7, 8, 9, 10 },
    { 11, 12, 13, 14, 15 }
    }*n = &x;
```

| 1. *(*(x+2)+1) | a. 9 |
| --- | --- |
| 2. *(*x+2)+5 | b. 13 |
| 3. *(*[x+1]) | c. 4 |
| 4. *(*(x)+2)+1 | d. 3 |
| 5. * (*(x+1)+3) | e. 2 |
| 6. *n | f. 12 |
| 7. *(n +2) | g. 14 |
| 8. (*(n +3)+1 | h. 7 |
| 9. *(n+5)+1 | i. 1 |
| | j. |
| | k. |
| | l. |