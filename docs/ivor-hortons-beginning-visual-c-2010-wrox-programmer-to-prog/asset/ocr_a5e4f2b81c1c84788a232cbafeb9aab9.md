elements. This process is repeated until there is a pass through all the elements where no elements are swapped. The elements are then in ascending sequence. The bool variable swapped acts as an indicator for whether swapping occurs on any given pass. It is only set to true when two elements are swapped.

The main() function reads up to 100 words into the strings array in a loop:

```
while (nstrings < maxwords)
{
    cout << "Enter a word or press Enter to end: ";
    getline(cin, strings[nstrings]);
    if (maxwidth < strings[nstrings].length())
        maxwidth = strings[nstrings].length();
    if (strings[nstrings].empty())
        break;
    ++nstrings;
}
```

The getline() function here reads characters from cin until '\n' is read. The input is stored in the string object specified by the second argument strings[nstrings]. Just pressing the Enter key will result in an empty() string, so the loop is terminated when the empty() function for the last string object read returns true. The maxwidth variable is used to record the length of the longest string entered. This will be used later in the output process after the input has been sorted.

Calling the sort() function sorts the contents of the strings array in ascending sequence. The result is output in a loop:

```
cout << endl
    << "In ascending sequence, the words you entered are:"
    << endl
    << setiosflags(ios::left); // Left-justify the output
for(size_t i = 0 ; i < nstrings ; i++)
{
    if(i % 5 == 0)
        cout << endl;
    cout << setw(maxwidth+2) << strings[i];
}
```

This outputs each element in a field width of maxwidth+2 characters. Each word is left-justified in the field because of the call to the setiosflags() manipulator with the argument ios::left. Unlike the setw() manipulator, the setiosflags() manipulator remains in effect until you reset it.

# Searching Strings

You have four versions of the find() function that search a string object for a given character or substring, and they are described in the following table. All the find() functions are defined as being const.