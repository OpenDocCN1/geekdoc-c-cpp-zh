```
table1[TABLE_SIZE];

int
table2[TABLE_SIZE];
```

After the preprocessor has replaced TABLE_SIZE, the code becomes equivalent to:

```
int table1[100];

int table2[100];
```

This use of #define as constant definer is already known by us from previous tutorials, but #define can work also with parameters to define function macros:

```
#define getmax(a,b) a>b?
a:b
```

This would replace any occurrence of getmax followed by two arguments by the replacement expression, but also replacing each argument by its identifier, exactly as you would expect if it was a function:

```
// function macro
#include <iostream>
using namespace std;
#define getmax(a,b) ((a)>(b)?(a):
(b))

int main()
{
 int x=5, y;
 y = getmax(x,2);
 cout << y << endl;
 cout << getmax(7,x) <<
 end1;
 return 0;
}
```

Defined macros are not affected by block structure. A macro lasts until it is undefined with the #undef preprocessor directive:

5

7