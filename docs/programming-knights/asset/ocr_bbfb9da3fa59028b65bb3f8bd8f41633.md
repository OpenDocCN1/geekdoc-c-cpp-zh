many strings are in the array, since the function needs to know when to stop its search. (If you look back to the function that searches for an integer within an integer array, we did pass in the length of the array as a parameter, so this example is consistent with that one.)

Here is the function:

```
int searchForWord(char list[][20], int length, char word[]) {
    int i;

    for (i=0; i<length; i++) {
        if (strcmp(list[i], word) == 0)
            return i;
    }

    return 0;
}
```

Just like the reading example, we access each string, one by one, by indexing the array of strings sequentially, with one index. This time, instead of reading anything in, we compare what is in that string with the string word, using the strcmp function. It's very important to use this function instead of the double equals sign. Note: When we call this function, we simply use the name of the appropriate two dimensional array in the calling function without any brackets for the first parameter.

# Finding the First String Alphabetically in an Array of Strings

This task will be very similar to the previous one. We will want to go through all the strings and we'll want to use the strcmp function. To simplify the matter, let's say our return value will be the index into the two dimensional array of the first string that comes alphabetically. Thus, we'll need to store the index of the "first string seen so far." Here is the function:

```
int firstStringAlpha(char list[][20], int length, char word[]) {
    int i;
    int best = 0;

    for (i=1; i<length; i++) {
        if (strcmp(list[i], list[best]) < 0)
            best = i;
    }
```