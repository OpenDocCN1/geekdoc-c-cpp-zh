```
evens[evensPos++] = arr[i];
}
}
}
```

Code snippet from References\OddsEvensRefs.cpp

In this case, the odds and evens parameters are references to int*s. separateOddsAndEvens() can modify the int*’s that are used as arguments to the function (through the reference), without any explicit dereferencing. The same logic applies to numOdds and numEvens, which are references to ints.

With this version of the function, you no longer need to pass the addresses of the pointers or ints. The reference parameters handle it for you automatically:

```
int unSplit[10] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int *oddNums, *evenNums;
int numOdds, numEvens;
separateOddsAndEvens(unSplit, 10, oddNums, numOdds, evenNums, numEvens);
```

Code snippet from References\OddsEvensRefs.cpp

It’s recommended to avoid dynamically allocated arrays as much as possible to make your life easier. For example, by using the STL vector container, the previous separateOddsAndEvens() can be rewritten much more compactly and elegantly, because all memory allocation and deallocation happens automatically.

```
void separateOddsAndEvens(const vector<int>& arr,
                          vector<int>& odds, vector<int>& evens)
{
    for (auto i : arr)
    {
        if (i % 2 == 1)
            odds.push_back(i);
        else
            evens.push_back(i);
    }
}
```

Code snippet from References\OddsEvensVector.cpp

This version can be used as follows:

```
vector<int> vecUnSplit = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
vector<int> odds, evens;
separateOddsAndEvens(vecUnSplit, odds, evens);
```

Code snippet from References\OddsEvensVector.cpp

The STL vector container is discussed in more detail in Chapter 12.