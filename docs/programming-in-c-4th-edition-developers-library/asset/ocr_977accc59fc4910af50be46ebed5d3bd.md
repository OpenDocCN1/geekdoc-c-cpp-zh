```
return 0;
}
```

# Program 9.10 Output

[Click here to view code image]()

```
Enter word: aigrette
an ornamental cluster of feathers
```

# Program 9.10 Output (Rerun)

[Click here to view code image]()

```
Enter word: acerb
Sorry, that word is not in my dictionary.
```

The compareStrings() function is identical to the equalStrings() function up through the end of the while loop. When the while loop is exited, the function analyzes the two characters that resulted in the termination of the while loop. If s1[i] is less than s2[i], s1 must be lexicographically less than s2. In such a case, -1 is returned. If s1[i] is equal to s2[i], the two strings are equal so 0 is returned. If neither is true, s1 must be lexicographically greater than s2, in which case 1 is returned.

The lookup() function defines int variables low and high and assigns them initial values defined by the binary search algorithm. The while loop executes as long as low does not exceed high. Inside the loop, the value mid is calculated by adding low and high and dividing the result by 2. The compareStrings() function is then called with the word contained in dictionary[mid] and the word you are searching for as arguments. The returned value is assigned to the variable result.

If compareStrings() returns a value of -1—indicating that dictionary[mid] is less than search—lookup() sets the value of low to mid + 1. If compareStrings() returns 1—indicating that dictionary[mid].search is greater than search—lookup() sets the value of high to mid - 1. If neither -1 nor 1 is returned, the two strings must be equal, and, in that case, lookup() returns the value of mid, which is the entry number of the word in the dictionary.

If low eventually exceeds high, the word is not in the dictionary. In that case, lookup() returns -1 to indicate this “not found” condition.

# Character Operations