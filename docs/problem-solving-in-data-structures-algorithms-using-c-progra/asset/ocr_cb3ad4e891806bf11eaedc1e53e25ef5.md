# Reverse Case function

Write a function that will convert Lower case letter in a string to upper case and upper case letter to lower case.

# Example 14.19:

```
/* lower to upper */
char LowerUpper(char s)
{
    if(s>=97 && & s<=(97+25))
    s=s-32;
    else if(s==65 && & s<=(65+25))
    s=s+32;
    return s;
}
```

# String Copy function

Write a function to copy string provided as a source in the array provided as destination, including the terminating null character.

# Example 14.20:

```
1. char* myStrcpy(char* dst, char* src)
2. {
3.     char* ptr=dst;
4.     while(*dst++=*src++);
5.     return ptr;
6. }
```

# Power function

Write a function which will calculate x^n, Taking x and n as argument.

# Example 14.21: Power function

```
1. int pow(int x, int n)
2. {
3.     int value;
```