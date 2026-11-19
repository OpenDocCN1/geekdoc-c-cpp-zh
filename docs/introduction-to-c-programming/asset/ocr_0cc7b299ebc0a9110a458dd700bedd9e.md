The if-else command produces the code effect called *mutual exclusion*. Mutual exclusion simply means that if there are a series of two or more values that can be chosen from, only one of them will actually be selected. When multiple if-else statements are combined, only one result will occur:

```
if (counter < 0.0)
    cout << "Value is negative." << endl;
else if (counter > 0.0)
    cout << "Value is positive." << endl;
else
    cout << "Value is 0." << endl;
```

In this example, the three cout output statements are said to be *mutually exclusive*, in that only one of them will display their output, no matter what the value of counter is. The if-else-if-else sequence creates this mutually exclusive logic.