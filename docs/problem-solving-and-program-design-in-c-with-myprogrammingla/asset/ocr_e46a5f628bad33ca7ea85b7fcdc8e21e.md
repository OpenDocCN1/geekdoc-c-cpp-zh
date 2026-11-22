# FIGURE 6.10 Function scan_fraction (incomplete)

```
1. /*
2.  * Gets and returns a valid fraction as its result
3.  * A valid fraction is of this form: integer/positive integer
4.  * Pre : none
5.  */
6. void
7. scan_fraction(int *nump, int *denom)
8. {
9.     char slash; /* character between numerator and denominator */
10.   int status; /* status code returned by scanf indicating
11.              number of valid values obtained */
12.   int error; /* flag indicating presence of an error */
13.   char discard; /* unprocessed character from input line */
14.   do { /* No errors detected yet */
15.      error = 0;
16.   /* Get a fraction from the user */
17.   printf("Enter a common fraction as two integers separated ");
18.          printf("by a slash > ");
19.   status = scanf("%d %c%d", ______, ______, ______);
20.  /* Validate the fraction */
21.  /* (status < 3) {
22.      error = 1;
23.      printf("Invalid-please read directions carefully\n");
24.  } else if (slash != '/') {
25.      error = 1;
26.      printf("Invalid-separate numerator and denominator");
27.      printf(" by a slash (/)\n");
28.  } else if (*denom <= 0) {
29.      error = 1;
30.      printf("Invalid-denominator must be positive\n");
31.  }
32. 
33. 
34. 
35. 
36. /* Discard extra input characters */
37. do {
38.     scanf("%c", &discard);
39. } while (discard != '\n');
40. } while (error);
41. }
```