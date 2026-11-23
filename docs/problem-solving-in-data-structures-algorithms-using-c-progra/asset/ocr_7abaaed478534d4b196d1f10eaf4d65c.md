```
9. return value;
10. }
```

# Unique Characters

Write a function that will take a string as input and return 1 if it contain unique characters else return 0.

# Example 14.12:

```
int isUniqueChar(char* s)
{
    int bitarr = 0;
    int size= strlen(s);
    for (int i = 0; i < size; i++)
    {
        char c = s[i];
        if ('A' <= c && 'Z' >= c)
        {
            c = c - 'A';
        }
        else if ('a' <= c && 'z' >= c)
        {
            c = c - 'a';
        }
        else
        {
            printf("Unknown Char!\n");
            return 0;
        }
    }

    if (bitarr & (1 << c))
    {
        printf("Duplicate detected!\n");
        return 0;
    }

    bitarr |= (1 << c);
```