other way of knowing where the string is terminated. In the printf( ) that follows, %s is the format specification for printing a string, and ch gives the base address of the string. Hence starting from the first element, the complete string is printed out.

```
```c
(4) main()
{
char str[] = { 48, 48, 48, 48, 48, 48, 48, 48, 48, 48 };
char *s;
int i;
s = str;
for ( i = 0 ; i <= 9 ; i++ )
{
if ( *s )
printf( "%c", *s );
s++;
}
}
```
```

# Output

0 0 0 0 0 0 0 0 0 0

# Explanation

In all 10 elements of str[ ], an integer, 48 is stored. Wondering whether a char string can hold ints? The answer is yes, as 48 does not get stored literally in the elements. 48 is interpreted as the ASCII value of the character to be stored in the string. The character corresponding to ASCII 48 happens to be 0, which is assigned to all the locations of the string.

s, a character pointer, is assigned the base address of the string str[ ]. Next, in the if condition, the value at address contained in s is checked for truth/falsity. As 0 represents ASCII 48, the

condition evaluates to true every time. Irrespective of whether the condition is satisfied or not, s is incremented so that each time it points to the subsequent array element. This entire logic is repeated in the for loop, printing out 10 zeros in the process.

```
```c
(5) main()
{
char str1[] = "Hello";
char str2[] = "Hello";
if ( str1 == str2 )
printf( "nEqual" );
else
printf( "nUnequal" );
}
```
```

# Output

Unequal

# Explanation

When we mention the name of the array we get its base address. Since str1 and str2 are two different arrays, their base addresses would always be different. Hence, the condition in if is never going to get satisfied. If we are to compare the contents of two char arrays, we should compare them on a character by character basis or use strcmp( ).

```
```c
(6) main()
{
char str10[] = { 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 };
char *s;
int i;
s = str;
for ( i = 0 ; i < 9 ; i++ )
```
```