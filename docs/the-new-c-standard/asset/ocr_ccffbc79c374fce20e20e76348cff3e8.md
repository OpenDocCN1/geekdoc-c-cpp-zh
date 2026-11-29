```
void f(void)
{
  int *p = &(x , x).m[2];

  vp = 1;
  p = &(x,m[2]);
  *p = 1;
}
```

# 1319 EXAMPLE

As indicated by the syntax, the comma operator (as described in this subclause) cannot appear in contexts where a comma is used to separate items in a list (such as arguments to functions or lists of initializers). On the other hand, it can be used within a parenthesized expression or within the second expression of a conditional operator in such contexts. In the function call f(a, (t=3, t+2), c) the function has three arguments, the second of which has the value 5.

# Commentary

Using an assignment operator in contexts other than an expression statement is discussed elsewhere.

# 1320 95) A comma operator does not yield an lvalue.

# Commentary

This is the one significant difference between an occurrence of the right operand on its own and as an operand of a comma operator. The former case could be an lvalue while the latter is not.

# C++

> ... : the result is an lvalue if its right operand is.

```
#include <stdio.h>

void DR_888(void)
{
  char arr[100];

  if (sizeof(0, arr) == sizeof(char >))
    printf("A C translator has been used\n");
  else
    if (sizeof(0, arr) == sizeof(arr))
      printf("A C++ translator has been used\n");
    else
      print("Who knows why we got here\n");
}

void f(void)
{
  int loc;

  (2, loc)=3; /* constraint violation */
  // conforming
}
```