```
56. void doubleVal(int val)
{
    *val *= 2;
}
```

```
57. int *pint = nullptr;
    new pint;
```

```
58. int *pint = nullptr;
    pint = new int;
    if (pint == nullptr)
        *pint = 100;
    else
        cout << "Memory allocation error\n";
```

```
59. int *pint = nullptr;
    pint = new int[100]; // Allocate memory
    .
    .
    Code that processes the array.
    .
    .
    delete pint; // Free memory
```

```
60. int *getNum()
{
    int wholeNum;
    cout << "Enter a number: ";
    cin >> wholeNum;
    return &wholeNum;
}
```

```
61. const int arr[] = { 1, 2, 3 };
    int *ptr = arr;
```

```
62. void doSomething(int * const ptr)
{
    int localArray() = { 1, 2, 3 };
    ptr = localArray;
}
```

# Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

+   1. Array Allocator
+   Write a function that dynamically allocates an array of integers. The function should accept an integer argument indicating the number of elements to allocate. The function should return a pointer to the array.

+   2. Test Scores #1
+   Write a program that dynamically allocates an array large enough to hold a user-defined number of test scores. Once all the scores are entered, the array should be passed to a function that sorts them in ascending order. Another function should be