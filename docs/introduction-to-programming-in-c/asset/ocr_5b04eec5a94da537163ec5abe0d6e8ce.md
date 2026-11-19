```
for (x = 0; x < 9; ++x)
    sum += a[x];
cout << "The sum of the first nine integers is "
    << sum << endl;
return EXIT_SUCCESS;
}
```

The sum of the first nine integers is 45

# C.4 Illustrating Reference i.e. Pointer Bugs

Pointer bugs are the most difficult category of bugs in a programming environment because they are generally more complex to investigate than other programming bugs. Whereas other bugs are concerned with an invalid form of program application data, a pointer bug usually also involves the use of an invalid or incorrect pointer or address value within the program. This means that the pointer bug may exist at either of two levels. On one hand, it may be involved directly with erroneous user data. In this case, it may be reduced to the proportions of the bugs, which are illustrated in the previous two sections. On the other hand, the bug may be involved with using an invalid or incorrect pointer to user data. The main complexity is to determine at which level the pointer bug exists, whereupon the bug can be resolved at the appropriate level.

In the two examples which follow, we shall consider programs which illustrate bugs occurring at the pointer level. The first example will consider a problem of attempting to use dynamic Heap memory, which has not been allocated to the program for its use. The second example will attempt to use a NULL or an invalid pointer value as if it were a live pointer value.