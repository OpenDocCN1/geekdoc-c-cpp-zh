# String Matching

Every word processing program has a search function in which you can search all occurrences of any particular word in a long text file. For this, we need string-matching algorithms.

# Brute Force Search

We have a pattern that we want to search in the text. The pattern is of length m and the text is of length n. Where m < n.

The brute force search algorithm will check the pattern at all possible value of “i” in the text where the value of “i” range from 0 to n-m. The pattern is compared with the text, character by character from left to right. When a mismatch is detected, then pattern is compared by shifting the compare window by one character.

# Example 14.1:

```
int BruteForceSearch(char *text, char *pattern)
{
    int i=0, j=0, count = 0;
    const int n = strlen(text);
    const int m = strlen(pattern);

    while (i<=n-m)
    {
        j=0;
        while (j<m && pattern[j]== text[i+j])
        j++;
        if (j==m)
        return(i);
        i++;
    }
    return -1;
}
```

Worst case Time Complexity of the algorithm is O(m*n), we got the pattern