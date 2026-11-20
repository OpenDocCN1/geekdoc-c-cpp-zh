one-dimensional cluster of characters, with the invalid person '0' toward the end. An invalid-ended string, then again, incorporates the characters that make up the string, trailed by null.

```
char a[5] = {'H', 'e', 'l', 'l', 'o'};
```

# Example:

```
#include <iostream>
using namespace std;
int main () {
 char a[5] = {'H', 'e', 'l', 'l', 'o'};
 cout << "Message: ";
 cout << a << endl;
 return 0;
}
```

# Output:

Message: Hello

# Null-terminated string manipulation functions include:

| Sr. No | Function |
|---|---|
| 1 | strcpy(s1, s2); String s2 is copied into string s1. |
| 2 | strcat(s1, s2); String s2 is appended to the end of string s1. |
| 3 | strlen(s1); The length of string s1 is returned. |
| 4 | strcmp(s1, s2); If s1 and s2 are equal, returns 0; less than 0 if s1<s2; larger than 0 if s1>s2. |