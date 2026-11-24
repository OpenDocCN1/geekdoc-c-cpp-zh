3) We initialize i to 1 to indicate that we've already read in one value. Normally, this loop would have started as 0 and been a 0-based loop. We can see this because the Boolean expression requires i to be strictly less than numtests.

Let's trace through this program, step by step, so that we can discover how it works. For this example, let's assume the user enters the following 5 test scores: 78, 93, 74, 94, and 89.

Right before the loop begins, our picture is as follows:

| numtests | 5 | max | 78 |
| score | ? | i | ? |

As we enter the loop, we set i to 1, check the Boolean condition (which is true), and enter the loop. We read in 93 with the scanf and now our picture is:

| numtests | 5 | max | 78 |
| score | 93 | i | 1 |

Next, we execute the if statement and see that score is greater than max, which means that we must change the value of max to 93. Basically, if the new number we read in is higher than what we've seen so far, we must update the best we've seen so far:

| numtests | 5 | max | 93 |
| score | 93 | i | 1 |

Now, we go to the top of the loop and execute our increment statement, changing i to 2. This is still less than numtests, so we read in 74 to score:

| numtests | 5 | max | 93 |
| score | 74 | i | 2 |

When we compare score to max, it's not bigger, so we don't enter the if statement. Then we go to the top and increment i to 3. Then we read in the next score 94:

| numtests | 5 | max | 93 |
| score | 94 | i | 3 |