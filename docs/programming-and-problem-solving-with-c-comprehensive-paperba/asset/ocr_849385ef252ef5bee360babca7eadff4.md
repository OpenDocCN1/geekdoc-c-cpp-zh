```
for (level = 0; level < 4; level++)
{
    for (rockGroup = 0; rockGroup < 10; rockGroup++)
        cout << setw(4) << votes[rockGroup][level];
    cout << endl;
}
```

If you look closely at the highlighted part of the code, you will see that the output statement specifies the array indexes in the wrong order. The loops march through the array with the first index ranging from 0 through 9 (instead of 0 through 3) and the second index ranging from 0 through 3 (instead of 0 through 9). The effect of executing this code may vary from system to system. The program may output the wrong array components and continue executing, or it may crash with a memory access error.

An example of the second kind of error—an incorrect index range in an otherwise correct loop—can be seen in this code:

```
for (level = 0; level < 10; level++)
{
    for (rockGroup = 0; rockGroup < 4; rockGroup++)
        cout << setw(4) << votes[level][rockGroup];
    cout << endl;
}
```

Here the output statement correctly uses level for the first index and rockGroup for the second index. However, as the highlighting points out, the For statements use the opposite upper limits for the index variables—there are supposed to be four levels and ten groups. As with the preceding example, the effect of executing this code is undefined but is certainly wrong. A valuable way to prevent this kind of error is to use named constants instead of the literals 10 and 4. In the case study, we used NUM_LEVELS and NUM_ROCK_GROUPS. You are much more likely to spot an error (or to avoid making an error in the first place) if you write something like:

```
for (level = 0; level < NUM_LEVELS; level++)
```

than if you use a literal constant as the upper limit for the index variable.

# Testing and Debugging Hints

+   1. When an individual component of a one-dimensional array is accessed, the index must be within the range 0 through the array size minus 1. Attempting to use an index value outside this range will cause the program to access memory locations outside the array.

+   2. The individual components of an array are themselves variables of the component type. When values are stored into an array, they should either be of the component type or be explicitly converted to the component type; otherwise, implicit type coercion occurs.

+   3. C++ does not allow aggregate operations on arrays; that is, it does not support aggregate assignment, aggregate comparison, aggregate I/O, or aggregate arithmetic. You must write code to do all of these operations, one array element at a time.

+   4. Omitting the size of a one-dimensional array in its declaration is permitted only in two cases: (1) when an array is declared as a parameter in a function heading and (2) when an array is initialized in its declaration. In all other declarations, you must specify the size of the array with a constant integer expression.

+   5. If an array parameter is incoming only, declare the parameter as const to prevent the function from accidentally modifying the caller’s argument.