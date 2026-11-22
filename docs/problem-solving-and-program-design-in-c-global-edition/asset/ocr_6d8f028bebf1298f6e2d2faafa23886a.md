| Statement | i | x[i] | sum | sum_sqr | Effect |
|---|---|---|---|---|---|
| sum = 0; | | | 0.0 | | Initializes sum |
| sum_sqr = 0; | | | | 0.0 | Initializes sum_sqr |
| for (i = 0; i < MAX_ITEM; ++i) | 0 | 16.0 | | | Initializes i to 0 which is less than 8 |
| sum += x[i]; | | | 16.0 | | Adds x[0] to sum |
| sum_sqr += x[i] * x[i]; | | | | 256.0 | Adds 256.0 to sum_sqr |
| increment and test i | 1 | 12.0 | | | 1 < 8 is true |
| sum += x[i]; | | | 28.0 | | Adds x[1] to sum |
| sum_sqr += x[i] * x[i]; | | | | 400.0 | Adds 144.0 to sum_sqr |
| increment and test i | 2 | 6.0 | | | 2 < 8 is true |
| sum += x[i]; | | | 34.0 | | Adds x[2] to sum |
| sum_sqr += x[i] * x[i]; | | | | 436.0 | Adds 36.0 to sum_sqr |

In Fig. 7.2, this formula is implemented by the statement
st_dev = sqrt(sum_sqr / MAX_ITEM - mean * mean);

# Program Style Using Loop Control Variables as Array Subscripts

In Fig. 7.2, the variable i, which is the counter of each indexed for loop, determines which array element is manipulated during each loop repetition. The use of the loop control variable as an array subscript is common, because it allows the programmer to specify easily the sequence in which the elements of an array are to be manipulated. Each time the value of the loop control variable is increased, the next array element is automatically selected. Note that the same loop control variable is used in all three loops. This reuse is not necessary, but is permitted since the loop control variable is always initialized at loop entry. Thus, i is reset to 0 when each loop is entered.

# EXERCISES FOR SECTION 7.3

# Self-Check

+   1. Write an indexed for loop to fill the arrays described in Exercise 3 at the end of Section 7.1. Each array element should be assigned the value specified for it.