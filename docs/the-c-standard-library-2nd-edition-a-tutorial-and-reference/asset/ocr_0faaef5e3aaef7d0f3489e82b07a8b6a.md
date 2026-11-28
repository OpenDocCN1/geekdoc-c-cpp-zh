```
```cpp
int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll);

    // process sum of elements
    cout << "sum: "
         << accumulate (coll.cbegin(), coll.cend()), // range
         0) // initial value
         << endl;

    // process sum of elements less 100
    cout << "sum: "
         << accumulate (coll.cbegin(), coll.cend()), // range
         -100) // initial value
         << endl;

    // process product of elements
    cout << "product: "
         << accumulate (coll.cbegin(), coll.cend()), // range
         1, // initial value
         multiplies<int>()) // operation
         << endl;

    // process product of elements (use 0 as initial value)
    cout << "product: "
         << accumulate (coll.cbegin(), coll.cend()), // range
         0, // initial value
         multiplies<int>()) // operation
         << endl;
}
```
```

The program has the following output:

```
```
1 2 3 4 5 6 7 8 9
sum: 45
sum: -55
product: 362880
product: 0
```
```

The last output is 0 because any value multiplied by zero is zero.