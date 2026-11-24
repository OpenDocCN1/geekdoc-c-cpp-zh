```
case '.':
case ',':
case ';':
case ':':
case '\n': return EOW;
case '!':
}
return IGNORE;
}
```

```
//////////////////////////////////////////////////////////
void OpenFile(ifstream& text)
{
    string inFileName;    // User-specified input file name
    cout << "Enter the name of the file to be processed" << endl;
    cin >> inFileName;
    text.open(inFileName.c_str());
    cout << "Analysis of characters on input file " << inFileName
         << endl << endl;
}
```

```
//////////////////////////////////////////////////////////
void PrintTable(Counters counters)
// Function PrintTable prints the percentages represented by each
// of the five categories
{
    int totalAlphaNum;
    totalAlphaNum = counters.uppercase + counters.lowercase
                    + counters.digit;

    // Print results to file cout
    cout << "Total number of alphanumeric characters: "
         << totalAlphaNum << endl;
    cout << "Number of uppercase letters: " << counters.uppercase
         << endl;
    cout << "Number of lowercase letters: " << counters.lowercase
         << endl;
    cout << "Number of digits: " << counters.digit << endl;
    cout << "Number of characters ignored: " << counters.ignore
         << endl;

    // Add number of end-of-sentence markers to the word count
    counters.word = counters.word + counters.sentence;

    // Write rest of results to file cout
    cout << "Number of words: " << counters.word << endl;
    cout << "Number of sentences: " << counters.sentence << endl;
    cout << "Average word length: " << fixed << setprecision(2)
         << static_cast<float>(totalAlphaNum)/ counters.word << endl;
```