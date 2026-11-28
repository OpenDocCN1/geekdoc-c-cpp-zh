character is reached. It is assumed that the values in the remaining cells (two in this case) are not used.

The value of the ‘\0’ character is zero. ‘\0’ is simply another way of saying zero. It is used to specify a specific “type” of zero. For example, it is informative to use a different zero for a whole number (0) than for a real number (0.0) to show that they are representing slightly different information. ‘\0’ is a way to say zero for a char representing an ASCII symbol that means end of string. Zero has another alias called NULL. NULL is usually used to indicate a value of zero for an address (discussed further in Chapter 4), but it is sometimes used for the end of string character. Any of these aliases can be used; they all result in the same bit pattern being placed in the cell, which is all zeros. For example, all of the following lines of code are equally valid and do the exact same thing:

```
d[5]='\0';    /* ASCII zero */
d[5]=0;       /* integer zero */
d[5]=(char)NULL; /* address zero */
```

The basic functions for reading string input from the keyboard and for writing string output to the screen are scanf() and printf(), respectively. Just as each basic data type has its own % identifier (char uses %c, int uses %i or %d, float uses %f, double uses %f), a string uses %s. The % identifier makes it simpler for a programmer to print out a string. How does it work? Consider the following code to print out the example from above:

```
printf("%c%c%c%c%c\n",d[0],d[1],d[2],d[3],d[4]);
```

This brute force approach is tedious, code must be written to specifically print out each character, and we must know exactly how many are to be printed. The %s identifier tells printf() to assume the variable is an array of char, ending with a value of zero, and to print each byte using the ASCII bit model. Using this identifier, we can rewrite the printf() as follows:

```
printf("%s\n",d);
```

Notice that there are no indices given for the variable d in the printf() when using the %s identifier. The printf() is given the variable name d, not d[0] through d[4]. We can explain this using the memory map:

| Address label | Label | Address | Value |
|---|---|---|---|
| d | d[0] | 400 | 'H' |
| | d[1] | 401 | 'e' |
| | d[2] | 402 | 'l' |
| | d[3] | 403 | 'l' |