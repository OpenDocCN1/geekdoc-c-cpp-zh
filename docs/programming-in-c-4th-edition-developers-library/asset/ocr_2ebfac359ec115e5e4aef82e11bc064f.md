# Program 10.5 Output
Click here to view code image

```
i1 = 100, *pointers.p1 = 100
i2 = -97, *pointers.p2 = -97
```

After the variables have been defined, the assignment statement

```
pointers.p1 = &i1;
```

sets the p1 member of pointers pointing to the integer variable i1, whereas the next statement

```
pointers.p2 = &i2;
```

sets the p2 member pointing to i2. Next, -97 is assigned to the variable that is pointed to by pointers.p2. Because you just set this to point to i2, -97 is stored in i2. No parentheses are needed in this assignment statement because, as mentioned previously, the structure member operator . has higher precedence than the indirection operator. Therefore, the pointer is correctly referenced from the structure before the indirection operator is applied. Of course, parentheses could have been used just to play it safe, as at times it can be difficult to try to remember which of two operators has higher precedence.

The two printf() calls that follow each other in the preceding program verify that the correct assignments were made.

Figure 10.3 has been provided to help you understand the relationship between the variables i1, i2, and pointers after the assignment statements from Program 10.5 have been executed. As you can see in Figure 10.3, the p1 member points to the variable i1, which contains the value 100, whereas the p2 member points to the variable i2, which contains the value -97.

![](bbox=[0.23, 0.65, 0.8, 0.94])