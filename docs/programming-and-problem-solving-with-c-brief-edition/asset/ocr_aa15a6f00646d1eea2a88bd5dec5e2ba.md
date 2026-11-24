# # Multidimensional Arrays

Errors with multidimensional arrays usually fall into one of two major categories: index expressions that are out of order and index range errors.

Suppose we were to expand the rock group program to accommodate ten rock groups and four levels. Let's declare the votes array as follows:

```
```cpp
int votes[4][10];
```
```

The first dimension represents the levels, and the second represents the rock groups.

An example of the first kind of error—incorrect order of the index expressions—would be to print out the votes array as follows:

```
```cpp
for (level = 0; level < 4; level++)
{
    for (rockGroup = 0; rockGroup < 10; rockGroup++)
        cout << setw(4) << votes[rockGroup][level];
    cout << endl;
}
```
```

If you look closely at the highlighted part of the code, you can see that the output statement specifies the array indexes in the wrong order. The loops march through the array with the first index ranging from 0 through 9 (instead of 0 through 3) and the second index ranging from 0 through 3 (instead of 0 through 9). The effect of executing this code may vary from system to system. The program may output the wrong array components and continue executing, or the program may crash with a memory access error.

An example of the second kind of error—an incorrect index range in an otherwise correct loop—can be seen in this code:

```
```cpp
for (level = 0; level < 10; level++)
{
    for (rockGroup = 0; rockGroup < 4; rockGroup++)
        cout << setw(4) << votes[level][rockGroup];
    cout << endl;
}
```
```

Here, the output statement correctly uses level for the first index and rockGroup for the second. However, as the highlighting points out, the For statements use the opposite upper limits for the index variables—there are supposed to be four levels and ten groups. As with the preceding example, the effect of executing this code is undefined but is certainly wrong. A good way to prevent this kind of error is to use named constants instead of the literals 10 and 4. In the case study, we used NUM_LEVELS and NUM_ROCK_GROUPS. You are much more likely to spot an error (or to avoid making an error in the first place) if you write something like:

```
```cpp
for (level = 0; level < NUM_LEVELS; level++)
```
```

than if you use a literal constant as the upper limit for the index variable.

# ## Sorting and Searching

Test cases for sorting must be based on the number of valid data values in the array being sorted. Cases should include those where there are no valid data values, where the array is full of valid data values, and where various numbers of data values in between the two extremes are tested.