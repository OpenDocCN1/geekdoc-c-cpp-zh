+   5. When a problem's solution is much easier to conceptualize using recursion but a recursive implementation would be too inefficient.
+   6. One path through the function does not encounter a return statement. Either place a return statement in the else if
+   return (a);
+   or assign each result to a local variable, and place that variable in a return
+   statement at the end of the function.
+   7. Too many recursive calls.
+   8. The recursive step is executed at least once.

# Review Questions

+   1. Why does recursion make it easier to conceptualize a solution to a problem?
+   2. Discuss the efficiency of recursive functions.
+   3. Differentiate between a simple case and a terminating condition.
+   4. Write a recursive C function that accumulates the product of the values in an
+   n-element array.
+   5. Write a recursive C function that counts the number of vowels in a string. You
+   may wish to call the is_element function defined in Section 9.5.
+   6. The sequence 2, 6, 18, 54, 162, ... is geometric because each term divided by
+   its predecessor yields the same result; 3. The number 3 is the common ratio
+   of the sequence. Write the recursive helper function check_geometric that
+   assists function main in carrying out its purpose.

```
/*
* Determines if an input list forms a geometric
* sequence, a sequence in which each term is the
* product of the previous term and the common
* ratio. Displays the message "List forms a geometric
* sequence" if this is the case. Otherwise, stops
* input and prints the messages "Input halted at
* <incorrect term value>. List does not form a
* geometric sequence"
*/
int
main(void)
{
    double term1, term2,
           ratio; /* common ratio of a geometric sequence
                    whose first two terms are term1 and
                    term2 */
```