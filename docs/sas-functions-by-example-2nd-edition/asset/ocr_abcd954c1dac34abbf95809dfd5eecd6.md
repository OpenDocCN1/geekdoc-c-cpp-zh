| Score1 | Score2 | Score3 | Score4 | Score5 | Score6 | Score7 | Score8 | Score9 | Sum | Grade |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 90 | 100 | 89 | 88 | 10 | . | . | 29 | 77 | 444 | 88.8 |
| . | . | . | . | . | 100 | 99 | 98 | 97 | . | . |
| 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 350 | 70. |

# A Macro to Average Test Scores Where One or More of the Lowest Scores Are Dropped

For any teachers reading this book, I have included a macro of my own to average any number of test scores where you drop the lowest grade or grades from the calculation. This program does not give students zeros when they take fewer than the minimum number of quizzes. Rather, it computes the average of the actual number of quizzes taken. You may want to modify this program to penalize students taking fewer than the minimum number of quizzes. I think that the practice of dropping lowest grades helps keep students motivated if they score poorly on one or two tests.

Please note that with SAS 9.2, the CALL SORTN routine makes this problem even simpler (see Program 3.1).

# Program 7.8: Macro to compute an average of n scores where the lowest m scores are dropped

```
***Primary functions: N, MIN, LARGEST;
*
| Macro: DROP_N
| Purpose: Takes the average of "n" scores by dropping the
| lowest "m" scores from the calculation.
| Arguments: Dan Data set variable name holding scores
| Base Base variable name
| N Total number of scores
| n_drop Number of scores to drop
| Vname The name of the variable to hold the
| average
| Note: The average variable is added to the original
| data set.
Example: %macro drop_n(Roster=,
Quiz=,
N=12,
N_drop=2,
Vname=Average);
;
```