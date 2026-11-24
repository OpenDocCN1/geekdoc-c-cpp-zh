```
return best;
}
```

We have simply added the integer best, to store the index of the first string. For a string to come before another, strcmp must return a negative integer. This triggers the resetting of the variable best, to indicate that a new 'first' string was found. At the end of the for loop, after all strings have been considered, best stores the index of the first string alphabetically (according to strcmp) within list.

# Character Frequency Example with an Array of Strings

In the array chapter, we looked at how to count the frequency of a set of characters. In that example we simply read in each character, one at a time. In this example, we'll do the same task, but get our input from data stored in an array of strings. Also, rather that returning the frequency array, our function will take the frequency array as input. We will assume that this array has been zeroed out before the function is called. (Namely, a pre-condition to calling the function is that the frequency array is of size 26 and stores all zeroes.) Just like the previous example, the macros, isalpha and tolower will be used.

Here is the function:

```
void calcfreq(char words[][20], int freq[], int len) {
    int wordcnt, let;

    for (wordcnt=0; wordcnt<len; wordcnt++) {
        for (let=0; let<strlen(words[wordcnt]); let++) {
            if (isalpha(words[wordcnt][let]))
                freq[tolower(words[wordcnt][let])-'a']++;
        }
    }
}
```

The outer loop simply goes through all the words in the array. Thus, the index wordcnt stores which word we are currently on. The inner loop goes through each letter in the current word. Naturally, this loop starts at 0. But, because different words can be different lengths, this loop may run different numbers of times. The current word can be referred to as words[wordcnt].