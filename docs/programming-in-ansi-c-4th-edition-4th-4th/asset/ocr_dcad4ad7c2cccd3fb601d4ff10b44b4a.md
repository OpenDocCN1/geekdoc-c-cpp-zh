![](bbox=[0.1, 0.08, 0.45, 0.35])

```
struct marks
{
    int sub1;
    int sub2;
    int sub3;
    int total;
};
main()
{
    int i;
    struct marks student[3] = {{45,67,81,0},
                               {75,53,69,0},
                               {57,36,71,0}};
    for(i=0; i <= 2; ++i)
    {
        student[i].total = student[i].sub1 +
                           student[i].sub2 +
                           student[i].sub3;
    }
    total.sub1 = total.sub2 = student[0].sub1;
    total.sub2 = total.sub2 + student[1].sub2;
    total.sub3 = total.sub3 + student[1].sub3;
    total.total = total.total + student[i].total;
    printf("%s", "TOTAL\n");
    for(i=0; i <= 2; ++i)
        printf("%s%d", student[i].total);
    printf("%s", "SUBJECT");
```

```
printf("\nGrand Total = %d\n", total.total);
}
```

```
Output
STUDENT TOTAL
Student[1] 193
Student[2] 197
Student[3] 164
SUBJECT TOTAL
Subject 1 177
Subject 2 156
Subject 3 221
Grand Total = 554
```

Fig. 10.4 Arrays of structures: Illustration of subscripted structure variables

# 10.9 ARRAYS WITHIN STRUCTURES

C permits the use of arrays as structure members. We have already used arrays of characters inside a structure. Similarly, we can use single-dimensional or multi-dimensional arrays of type int or float. For example, the following structure declaration is valid:

```
struct marks
{
    int number;
    float subject[3];
} student[2];
```

Here, the member subject contains three elements, subject[0], subject[1] and subject[2]. These elements can be accessed using appropriate subscripts. For example, the name

```
student[1].subject[2];
```

would refer to the marks obtained in the third subject by the second student.

> Example 10.4
> Rewrite the program of Example 10.3 using an array member to represent the three subjects.

The modified program is shown in Fig. 10.5. You may notice that the use of array name for subjects has simplified in code.