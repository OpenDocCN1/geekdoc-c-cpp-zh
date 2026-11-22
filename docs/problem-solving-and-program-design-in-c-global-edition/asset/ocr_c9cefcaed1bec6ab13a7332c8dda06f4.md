# FIGURE 5.10 Sentinel-Controlled while Loop

```
```c
/* Compute the sum of a list of exam scores. */

#include <stdio.h>

#define SENTINEL -99

int
main(void)
{
   int sum = 0,      /* output - sum of scores input so far   */
          score;         /* input - current score                  */

   /* Accumulate sum of all scores.                    */
   printf("Enter first score (or %d to quit)> ", SENTINEL);
   scanf("%d", &score);   /* Get first score.                    */
   while (score != SENTINEL) {
      sum += score;
      printf("Enter next score (or %d to quit)> ", SENTINEL);
      scanf("%d", &score); /* Get next score.                     */
   }

   printf("\nSum of exam scores is %d\n", sum);

   return (0);
}
```
```

while loop to implement the sentinel-controlled loop (Fig. 5.10). It also shows that the declaration of a variable may include an initialization.

The following sample dialogue would be used to enter the scores 55, 33, and 77:

```
```
Enter first score (or -99 to quit)> 55
Enter next score (or -99 to quit)> 33
Enter next score (or -99 to quit)> 77
Enter next score (or -99 to quit)> -99
```
```

Sum of exam scores is 165

It is usually instructive (and often necessary) to question what happens when there are no data items to process. In this case, the sentinel value would be entered at the first prompt. Loop exit would occur right after the first and only test of the loop repetition condition, so the loop body would not be executed—that is, it is a loop with zero iterations. The variable sum would correctly retain its initial value of zero.