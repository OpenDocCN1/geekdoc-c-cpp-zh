Here is the reverse function:

```
void reverse(char *word) {
    int index, len;
    len = strlen(word);
    for (index=0; index<len/2; index++) {
        swap(&word[index], &word[len-1-index]);
    }
}
```

Let's trace through this function for the following segment of code:

```
char word[20];
strcpy(word, "program");
reverse(word);
```

Our picture after the string copy is

![](bbox=[0.25, 0.43, 0.62, 0.5])

When reverse is first called, the picture is as follows:

![](bbox=[0.25, 0.54, 0.65, 0.7])

Now, we swap gets called the first time around, the picture is as follows:

![](bbox=[0.25, 0.75, 0.65, 0.95])