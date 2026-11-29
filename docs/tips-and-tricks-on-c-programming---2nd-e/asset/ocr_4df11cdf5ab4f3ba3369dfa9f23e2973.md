P. 46. Write a program to find the largest palindrome of a given string.

# Solution

```
is_palindrom(char *str, int len)
{
    int l=0;
    for(len--; str[l]==str[len];len--,l++);
    if (l < len ) return 0;
    return 1;
}
```

```
int find_larsgest_palindrom(char *source, char *big_buf)
{
    int len = strlen(source);
    int ii;
    int pal_len;
    int j;
    int num_substr;
    for(pal_len = len; pal_len > 0; pal_len--)
    {
        num_substr = len - pal_len + 1;
        for (j=0; j<num_substr; j++)
        {
            if (is_palindrom(source + j, pal_len))
            {
                memcpy(big_buf, source+j, pal_len);
```