![](bbox=[0.21, 0.11, 0.79, 0.49])

```
float *fPtr;
fPtr = new float;
*fPtr = 2.2; // Goes to address at fPtr & puts 2.2 there
cout << "Data at " << fPtr << ": " << *fPtr << endl;
fPtr = new float; // (4) fPtr now holds address of
                  // a new float object
*fPtr = 3.3; // (5)
cout << "Data now at " << fPtr << ": " << *fPtr << endl;
// This outputs:
// Data at 0x200102b0: 2.2
// Data now at 0x200483c0: 3.3
```

In this example, the `float` containing the value 2.2 still resides in memory, but is no longer reachable. This condition is called a **memory leak**, and results in programs that consume more memory than they require. In order to free up the