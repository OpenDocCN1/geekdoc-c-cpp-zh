# The C++ Language Tutorial

```
// increaser
#include <iostream>
using namespace std;
void increase (void* data, int psize)
{
  if ( psize == sizeof(char) )
  { char* pchar; pchar=(char*)data; ++
  (*pchar); }
  else if (psize == sizeof(int) )
  { int* pint; pint=(int*)data; ++(*pint); }
}
int main ()
{
  char a = 'x';
  int b = 1602;
  increase (&a,sizeof(a));
  increase (&b,sizeof(b));
  cout << a << ", " << b <<
  endl;
  return 0;
}
```

y, 1603

sizeof is an operator integrated in the C++ language that returns the size in bytes
of its parameter. For non-
dynamic data types this value is a constant. Therefore, for
example, sizeof(char) is 1, because char type is one
byte long.

# Null pointer

A null pointer is a regular pointer of any pointer type which has a special value