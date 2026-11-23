```
{
    while (j>=0 && text[i]!=pattern[j])
    j=ShiftArr[j];
    i++;
    j++;
    if (j==m)
    {
        return (i - m);
    }
    }
    return -1;
}
```

# Example 14.5: Use the same KMP algorithm to find the number of
occurrences of the pattern in a text.

```
int KMPFindCount(char *text, char *pattern)
{
int i=0, j=0, count = 0;
const int n = strlen(text);
const int m = strlen(pattern);
int* ShiftArr = (int *)calloc(m+1, sizeof(int));
KMPPreprocess(pattern,ShiftArr);
while (i<n)
{
    while (j>=0 && text[i]!=pattern[j])
    j=ShiftArr[j];
    i++;
    j++;
    if (j==m)
    {
    count++;
    j=ShiftArr[j];
    }
}
```