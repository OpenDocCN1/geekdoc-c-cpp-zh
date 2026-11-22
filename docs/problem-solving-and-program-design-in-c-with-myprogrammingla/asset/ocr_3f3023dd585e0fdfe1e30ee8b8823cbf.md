# FIGURE 8.4 Execution of scanf("%s%d%s", dept, &course_num, days, &time); on Entry of Invalid Data

![](bbox=[0.3, 0.17, 0.9, 0.25])

proper data entry format may not be observed or where even an occasional program fault is critical, a more robust string input function should be used. We will write one such function in Section 8.3.

# EXAMPLE 8.1

Earlier in this chapter, we declared an array of strings suitable for holding 30 names (a two-dimensional array of type char values). Let's see how to use scanf and printf to fill this array and echo print it.

You will recall from our study of arrays that no address-of operator is needed when an array is passed as an output argument. Because each element names[i] of an array of strings represents a kind of array, it is passed as an output argument without using the & operator. The following code segment fills parallel arrays names and ages with data. In the call to scanf, note the contrasting application of the & operator to elements of the ages array since these elements are simple output arguments of type int.

```
#define NUM_PEOPLE 30
#define NAME_LEN 25
...
char names[NUM_PEOPLE][NAME_LEN];
for (i = 0; i < NUM_PEOPLE; ++i) {
    scanf("%s%d", names[i], &ages[i]);
    printf("%-25s %3d\n", names[i], ages[i]);
}
```

# EXERCISES FOR SECTION 8.1

# Self-Check

+   1. When the scanf function is scanning a string, if there is more input data (with no blanks) than will fit in the array output argument, scanf ______ (choose one).