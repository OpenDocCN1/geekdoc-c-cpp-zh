```
bool Search(string words[], int numWords, string aWord);
// Post: Returns true if aWord is in words; false otherwise
```

```
main ()
{
    // Declarations and definitions
    while (InFile)
    {
        numWords++;
        InFile >> words[numWords];
    }
    cout << "Enter a word; enter Quit to stop processing" << endl;
    cin >> aWord;
    while (aWord != "Quit")
    {
        if (Search(words, numWords, aWord))
            cout << aWord << " was found" << endl;
        else
            cout << aWord << " was not found" << endl;
        cout << "Enter a word; enter Quit to stop processing" << endl;
        cin >> aWord;
    }
}
```

Are there any other places that require changing? Yes: The words in the array must be sorted if the binary search algorithm is to be used. We can use the selection sort algorithm we coded in Chapter 13. The only change required is to change the data type of the values to be sorted from int to string.

BINARY SEARCH ALGORITHM: Now let's look at the binary search algorithm itself. Think of how you might go about finding a name in a phone book, and you can get an idea of a faster way to search. Let's look for the name "David." We open the phone book to the middle and see that the names there begin with M. M is larger than D, so we search the first half of the phone book, the section that contains A to M. We turn to the middle of the first half and see that the names there begin with G. G is larger than D, so we search the first half of this section, from A to G. We turn to the middle page of this section, and find that the names there begin with C. C is smaller than D, so we search the second half of this section—that is, from D to G—and so on, until we are down to the single page that contains the name "David." This algorithm is illustrated in FIGURE 18.4.

How can we translate this by-hand algorithm into operations on an array? We can define two integer values first and last that bracket where in the array the item for which we are looking might be. We then compute the index of the middle item (middle) in the bracketed portion of the array and compare the value at that place to the one for which we are looking. If the values are the same, we have found what we are looking for. If the value in that place is greater, we then look in the array from first to middle-1.