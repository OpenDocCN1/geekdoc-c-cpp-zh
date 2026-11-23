at the end of the text or we did not get the pattern at all.
Best case Time Complexity of this algorithm is O(m) , the average Time
Complexity of this algorithm is O(n)

# Robin-Karp algorithm

Robin-Karp algorithm is somewhat similar to the brute force algorithm.
Because the pattern is compared to each textbox. Instead of pattern at each
position a hash code is compared, only one comparison is performed. The
hash code of the pattern is compared with the hash code of the text window.
We try to keep the hash code as unique as possible.

The two features of good hash code are:

+   - The collision should be excluded as much as possible.
+   - The hash code of text must be calculated in constant time.

A collision occurs when hash code matches, but the pattern does not.
Calculation in constant time, one member leaves the window and a new
number enters a window.

Multiplication by 2 is same as left shift operation. Multiplication by 2m-1 is
same as left shift m-1 times. We want this multiple times so just store it in
variable pow(m) = 2m-1

We do not want to do big multiplication operations so modular operation
with a prime number is used.

# Example 14.2:

```
int RobinKarp(char *text, char *pattern)
{
    int n=strlen(text);
    int m=strlen(pattern);
    int i, j;
    int prime = 101;
    int powm=1;
    int TextHash=0, PatternHash=0;
```