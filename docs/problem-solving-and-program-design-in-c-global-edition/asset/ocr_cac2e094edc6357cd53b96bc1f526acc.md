9. What does this program fragment display?

```c
char x[80] = "Divide";
char y[80] = "Question";
printf("%s%s\n", x, y);
strcpy(x, y);
```

+   a. Divide Question
+   b. DivideQuestion
+   c. Divide Divide
+   d. Question Question

10. What does this program fragment display?

```c
char x[80] = "Divide";
char y[80] = "Question";
printf("%s%s\n", x, y);
strcpy(x, y);
printf("%s %s\n", x, y);
int n = strlen(x);
if (strcmp(x, y) == 0)
    printf("STRLEN = %d\n", n);
```

# Programming Projects

1. Write a program that loads from a data file a list of hurricanes making landfall in the U.S. along with the year they occurred and the states affected before the storm was downgraded. Place each hurricane's data on a separate line of the file. Allow the user to select whether the hurricanes should be sorted by year of occurrence or by name. Display the data in the order selected, with the year in the first column, the hurricane name in the second, and the affected states in the third. Be sure to design your sort functions to keep the year list and affected states list parallel with the hurricane names. Allow for a maximum of 30 hurricanes, but use a constant macro for this number to permit easy future expansion of the database. Sample output sorted by year:

U.S. Hurricanes by Year of Occurrence

| Year | Name | States |
|------|------|--------|
| 1960 | Donna | FL, NC |
| 1969 | Camille | MS |
| 1972 | Agnes | FL ... |