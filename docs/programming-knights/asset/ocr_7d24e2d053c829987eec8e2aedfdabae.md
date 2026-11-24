After the loop has run five times (out of ten), the array would look as follows:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| test_scores | 0 | 0 | 0 | 0 | 0 | | | | | |

At the end of the loop, the array would be fully initialized:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| test_scores | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

Three very common tasks with arrays are the following:

+   1) Setting each item in the array to some initial value.
+   2) Reading in values from the user or file directly into an array.
+   3) Adding up the contents of each variable in an array.
+   4) Print out each value in an array.

All four can be handled with for loops. We've already shown how to do the first.

Assuming the variable i is already declared, here is how to do the last three tasks:

```
for (i=0; i<10; i++)
    scanf("%d", &test_scores[i]);
```

```
int sum = 0;
for (i=0; i<10; i++)
    sum += test_scores[i];
```

```
for (i=0; i<10; i++)
    printf("%d ", test_scores[i]);
```

Notice the commonality of structure between all four tasks. In each situation we use a for loop. The looping index starts at 0 and ends at the length of the array minus one. Notice how the looping index naturally acts as an index into the array, going through each item in the array exactly once. In order. For so many tasks involving arrays, we want to process each value in the array once, and doing this processing in order works. Inside the body of each of these loops, we simply process the current element. You can think of it as an assembly line. The for loop automates going from item 0 to item 1 to item 2, etc. Inside the loop we simply specify what must be done to each item, whether it should be set to some value, initialized from user input, accumulated, or printed it out.
Let's take a closer look at the second segment of code above that sums up all 10 values in the array test_scores. Let's assume that we've already initialized the array with the following values (by reading them in from the user): 89, 47, 75, 94, 97, 100, 82, 65, 79, and 61. Also, let's introduce the variable sum and set it to zero. Also, let's