
```cpp
// Sort an array of string objects
string* sort(string* strings, size_t count)
{
    bool swapped {false};
    while(true)
    {
        for(size_t i {}; i < count-1; i++)
        {
            if(strings[i] > strings[i+1])
            {
                swapped = true;
                strings[i].swap(strings[i+1]);
            }
        }
        if(!swapped)
            break;
        swapped = false;
    }
    return strings;
}
```

```cpp
int main()
{
    const size_t maxwords {100};
    string words[maxwords];
    string text;
    string separators { " \n.,;:!?()\n" };
    size_t nwords {};
    size_t maxwidth {};

    cout << "Enter some text on as many lines as you wish."
         << endl << "Terminate the input with an asterisk: *" << endl;

    std::getline(std::cin, text, '*');

    size_t start {}, end {}, offset {}; // Record start & end of word & offset
    while(true)
    {
        // Find first character of a word
        start = text.find_first_not_of(separators, offset); // Find non-separator
        if(string::npos == start) // If we did not find it, we are done
            break;
        offset = start + 1; // Move past character found

        // Find first separator past end of current word
        end = text.find_first_of(separators, offset); // Find separator
        if(string::npos == end) // If it's the end of the string
        {
            offset = end; // current word is last in string
            end = text.length(); // We use offset to end loop later
        }
        else
            offset = end + 1; // Move past character found

        words[nwords] = text.substr(start, end-start); // Extract the word
        // Keep track of longest word
        if (maxwidth < words[nwords].length())
            maxwidth = words[nwords].length();
        if (++nwords == maxwords) // Check for array full
        {
            cout << "Maximum number of words reached."
                 << " Processing what we have." << endl;
            break;
        }
        if (string::npos == offset) // If we reached the end of the string
            break; // We are done
    }
    sort(words, nwords);
    cout << endl << "In ascending sequence, the words in the text are:" << endl;
    size_t count {1}; // Count of duplicate words
    char initial {words[0][0]}; // First word character
    // Output words and number of occurrences
    for (size_t i {}; i < nwords; ++i)
    {
        if (i < nwords-1 && words[i] == words[i+1])
        {
            ++count;
            continue;
        }
        if (initial != words[i][0])
        {
            initial = words[i][0]; // New first character...
            cout << endl; // ...so save it...
            cout << endl; // ...and start a new line
        }
        cout << std::setiosflags(std::ios::left) // Output word left-justified
             << std::setw(maxwidth+2) << words[i];
        cout << std::resetiosflags(std::ios::left) // and word count right-justified
             << std::setw(5) << count;
        count = 1;
        cout << endl;
    }
    return 0;
}
```

Here's an example of output from this program:

Enter some text on as many lines as you wish.
Terminate the input with an asterisk:
I sometimes think I'd rather crow
And be a rooster than to roost
And be a crow. But I dunno.

> A rooster he can roost also,
> Which don't seem fair when crows can't crow
> Which may help some. Still I dunno.*

In ascending sequence, the words in the text are:

```
A 1 And 2
But 1
A I 3
Still 1 I'd 1
Which 2
a 2 also 1
be 2
can 1 can't 1 crow 3 crows 1
don't 1 dunno 2
fair 1
he 1 help 1
may 1
rather 1 roost 2 rooster 2
seem 1 some 1 sometimes 1
than 1 think 1 to 1
when 1
```

## How it Works

The input is read from cin using getline() with the termination character as an asterisk. This allows an arbitrary number of lines of input to be entered. Individual words are extracted from the input in the string object text and stored in the words array. This is done in the indefinite while loop.

The first step in extracting a word from text is to find the index position of the first character of the word:

```
start = text.find_first_not_of(separators, offset); // Find non-separator
if (string::npos == start) // If we did not find it, we are done
    break;
offset = start + 1; // Move past character found
```

The find_first_not_of() function returns the index of the first character that is not one of the characters in separators starting at offset. You could use the find_first_of() function here to search for any of A to Z, a to z, to achieve the same result. When the last word has been extracted, the search will reach the end of the string without finding a character, so you test for this by comparing the value returned with string::npos. If it is the end of the string, all words have been extracted, so you exit the loop. In any other instance, you set offset at one past the character that was found and continue with the next step.

The next search is for any separator character:

```
end = text.find_first_of(separators, offset); // Find separator
if (string::npos == end) // If it's the end of the string
{
    offset = end; // Current word is last in string
    end = text.length(); // We use offset to end loop later
} // Set end as 1 past last character
else
    offset = end + 1; // Move past character found
```

The search is from position offset, which is one past the first character of the word, so usually you will find the separator that is one past the last character of the word. When it's the last word in text and there is no separator following the last character of the word, the function returns string::npos, so you deal with this by setting end to one past the last character in the string and setting offset to string::npos. offset is tested later in the loop after the current word has been extracted to determine whether the loop should end.

### Extracting a word is easy:

```
words[nwords] = text.substr(start, end-start); // Extract the word
```

The substr() function extracts end-start characters from text, starting with the character at start. The length of the string is end-start because start is the first character and end is one past the last character.

The rest of the while loop keeps track of the maximum word length in the way you have seen before, checks for the end-of-string condition, and checks whether the words array is full.

The words are output in a for loop that iterates over all the elements in the words array. Before the loop you define count to record the number of identical words and initial as the first character of the first word. The second index to the words array accesses a character within the string element selected by the first element. You use the latter later in the whole loop to output words with the same initial letter on the same line. The if statements deal with counting duplicate words:

```
if (i < nwords-1 && words[i] == words[i+1])
{
    ++count;
    continue;
}
```

The count variable records the number of duplicate words, so it is always a minimum of 1. count is set to 1 at the end of the loop body when a word and its count are written out.

The second if statement checks if the next word is the same as the current word, and if it is, count is incremented and the rest of the current loop iteration is skipped. This mechanism accumulates the number of times a word is duplicated in count. The loop condition also checks that the index, i, is less than nwords-2, because we don't want to check the next word when the current word is the last in the array. Thus, we only output a word and its count when the next word is different, or the current word is the last in the array.

After a sequence of duplicate words has been counted, the if statement checks whether the initial letter in the current word is different from that recorded in initial. If it is, initial is updated and a newline is written to the output stream.

The last step in the for loop is to output a word and its count:

```
cout << std::setiosflags(std::ios::left) // Output word left-justified
    << std::setw(maxwidth + 2) << words[i];
cout << std::resetiosflags(std::ios::left) // and word count right-justified
    << std::setw(5) << count;
count = 1;
```

A word is left-justified in a field width that is two greater than the longest word. The count is output right-justified in a field width of five.
