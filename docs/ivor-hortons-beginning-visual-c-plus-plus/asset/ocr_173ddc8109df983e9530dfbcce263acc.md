```
```cpp
end = text.find_first_of(separators, offset);       // Find separator
if(string::npos == end)             // If it's the end of the string
{
    offset = end;                     // Current word is last in string
    end = text.length();              // Set end as 1 past last character
}
else
    offset = end + 1;                 // Move past character found

words[nwords] = text.substr(start, end-start);   // Extract the word
// Keep track of longest word
if(maxwidth < words[nwords].length())
    maxwidth = words[nwords].length();

if(string::npos == offset)          // If we reached the end of the string
    break;                            // We are done

if(++nwords == maxwords)          // Check for array full
{
    cout << endl << "Maximum number of words reached.*"
         << endl << "Processing what we have." << endl;
    break;
}

sort(words, nwords);

cout << endl
     << "In ascending sequence, the words in the text are."
     << endl;

size_t count(0);                       // Count of duplicate words
// Output words and number of occurrences
for(size_t i = 0 ; i < nwords ; i++)
{
    if(0 == count)
    {
        if(i < nwords-2 && words[i] == words[i+1])
        {
            ++count;
            continue;
        }
    }
    cout << setiosflags(ios::left)      // Output word left-justified
         << setw(maxwidth+2) << words[i];
    cout << resetiosflags(ios::left) << right;   // and word count right-justified
         << setw(3) << count << endl;
    count = 0;
}
cout << endl;
return 0;
}
```
```