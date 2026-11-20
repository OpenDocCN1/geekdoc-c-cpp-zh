```
cout << endl;
return 0;
)
```

code snippet Ex8_13.cpp

Here's some typical output from this example:

```
Enter a word or press Enter to end: loquacious
Enter a word or press Enter to end: transmogrify
Enter a word or press Enter to end: abstemious
Enter a word or press Enter to end: facetious
Enter a word or press Enter to end: xylophone
Enter a word or press Enter to end: megaphone
Enter a word or press Enter to end: chauvinist
Enter a word or press Enter to end:

In ascending sequence, the words you entered are:

abstemious chauvinist facetious loquacious megaphone
transmogrify xylophone
```

# How It Works

The most interesting part is the sort() function that accepts two arguments, the address of a string array and the count of the number of array elements.

The function implements the bubble sort, which works by scanning through the elements in sequences and comparing successive elements. All the work is done in the while loop:

```
bool swapped(false);
while(true)
{
    for(size_t i = 0 ; i < count-1 ; i++)
    {
        if(strings[i] > strings[i+1])
        {
            swapped = true;
            strings[i] = swap(strings[i+1]);
        }
    }
    if(!swapped)
        break;
    swapped = false;
}
```

Successive elements in the strings array are compared using the > operator. If the first element is greater than the second in a pair, the elements are swapped. In this case, the elements are interchanged by calling the swap() function for one string object with the second string object as argument. Comparing successive elements and swapping when necessary continues for the entire array of