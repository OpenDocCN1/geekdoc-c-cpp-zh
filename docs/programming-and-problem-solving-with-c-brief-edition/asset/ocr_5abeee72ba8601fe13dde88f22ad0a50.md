```
int* ptr1 = new int;
int* ptr2 = new int;

*ptr2 = 44;      // Give *ptr2 the value 44
*ptr1 = *ptr2;   // Copy 44 from *ptr2 into *ptr1
delete ptr1;     // Delete copy of 44, and avoid an inaccessible object
ptr1 = ptr2;     // ptr1 points to same value of 44 as ptr2
delete ptr2;     // The shared value 44 is deleted
ptr1 = NULL;     // Avoid a dangling pointer
```

FIGURE 11.21 shows the results of executing this revised code segment.

![](bbox=[0.252, 0.306, 0.947, 0.933])