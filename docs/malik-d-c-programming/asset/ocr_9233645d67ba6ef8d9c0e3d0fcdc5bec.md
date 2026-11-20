```
else
    cout << "Line 20: " << number
         << " is not in the list." << endl;
    return 0;
}
//Line 19
//Line 20
//Line 21
//Line 22
```

```
//Place the definition of the function seqSearch
//given previously here.
```

Sample Run 1: In this sample run, the user input is shaded.

```
Line 9: Enter 10 integers.
2 56 34 25 73 46 89 10 5 16
Line 13: Enter the number to be searched: 25
Line 18: 25 is found at index 3
```

Sample Run 2:

```
Line 9: Enter 10 integers.
2 56 34 25 73 46 89 10 5 16
Line 13: Enter the number to be searched: 38
Line 20: 38 is not in the list.
```

# Sorting

The previous section discussed a searching algorithm. In this section, we discuss how to sort an array using the algorithm, called selection sort. Additional searching and sorting algorithms are discussed in Chapter 16.

As the name implies, in the selection sort algorithm, we rearrange the list by selecting an element in the list and moving it to its proper position. This algorithm finds the location of the smallest element in the unsorted portion of the list and moves it to the top of the unsorted portion of the list. The first time, we locate the smallest item in the entire list. The second time, we locate the smallest item in the list starting from the second element in the list, and so on.

| | [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] |
|---|---|---|---|---|---|---|---|---|
| list | 36 | 30 | 24 | 7 | 62 | 45 | 5 | 55 |

FIGURE 8-9 List of eight elements