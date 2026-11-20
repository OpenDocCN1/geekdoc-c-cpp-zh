```
unsigned long int y ;
signed long long int m ;
unsigned long long int n ;
```

In these declarations, **signed** and **int** can be dropped. So, following declarations would have served the same purpose as the ones made above:

```
short a ;
short unsigned b ;
int i ;
unsigned j ;
long x ;
unsigned long y ;
long long m ;
unsigned long long n ;
```

Depending upon the programming situation, we should use the appropriate type of integer. For example, if a variable is going to only count things, then we can declare it as,

```
unsigned int num_students ;
```

With this, the range of permissible integer values (for a 32-bit compiler) will shift from the range –2147483648 to +2147483647 to the range 0 to 4294967295. This doubles the size of the largest possible value that it can take, since in an **unsigned int**, the left-most bit is not used to store the sign of the number and is free to store the value of the number.

# Chars—signed, unsigned

Parallel to integers, **chars** also can be **signed** or **unsigned**. Both occupy one byte each, but have different ranges. To begin with, it might appear strange as to how a **char** can have a sign. Consider the statement

```
signed char ch = 'A' ;
```

Here binary equivalent of the ASCII/Unicode value of 'A' (i.e., binary of 65) gets stored in **ch**. And if 65's binary can be stored, then -54's binary can also be stored.