```
```cpp
sort(words, numWords);
cout << "Enter a word; enter Quit to stop processing" << endl;
cin >> aWord;
while (aWord != "Quit")
{
    if (BinarySearch(words, aWord, 0, numWords))
        cout << aWord << " was found" << endl;
    else
        cout << aWord << " was not found" << endl;
    cout << "Enter a word; enter Quit to stop processing" << endl;
    cin >> aWord;
}
return 0;
}
```
```

```
```cpp
//******************************
void sort(string grades[], int numGrades)
// Post: Straight selection sort has been used to sort the values
{
    string temp;
    int passCount;        // Outer loop control variable
    int searchIndex;      // Inner loop control variable
    int minIndex;         // Index of minimum so far

    for (passCount = 0; passCount < numGrades - 1; passCount++)
    {
        minIndex = passCount;
        // Find the index of the smallest component
        // In grades[passCount..numGrades-1]
        for (searchIndex = passCount + 1; searchIndex < numGrades;
             searchIndex++)
            if (grades[searchIndex] < grades[minIndex])
                // Swap data[minIndex] and data[passCount]
                temp = grades[minIndex];
        grades[minIndex] = grades[passCount];
        grades[passCount] = temp;
    }
}
```
```

```
```cpp
//******************************
bool BinarySearch(string words[], string aWord, int first, int last)
// Binary search is used
{
    int middle;
    if (first > last)
        return false;
```
```