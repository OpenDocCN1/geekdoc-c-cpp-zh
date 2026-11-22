i gets -1 since the numerical difference between the first non-matching pair 'a' of s1 and 'b' of s2 is -1.

```
char s1[20]={ "abc" }, s2[20]={ "abc" };
int i;
i = strcmp(s1,s2);
```

i gets 0 since both the strings are equal.

# Program 9.12 To Compare Two Strings

```
#include <iostream.h>
#include <string.h>

int main(void)
{
 char str1[20] = { "abc" } , str2[20] = { "aac" }, str3[20] = { "abc" };
 int i, diff;

 cout << " str1 = " << str1 << "\n";
 cout << "str2 = " << str2 << "\n";

 /* comparing str1 and str2 without using strcmp() begins */
 i = 0;
 while ( (str1[i] == str2[i])&& (str1[ i ] != ' \0' )&& (str2[ i ] != ' \0' ) )
 i++;
 diff = str1[i] - str2[i];
 cout << " Difference between" << str1 << " and " << str2 << "=" << diff << "\n";
 /* comparing str1 and str2 without using strcmp() ends */

 /* comparing str1 and str2 using strcmp() begins */
 diff = strcmp(str1, str2); /* comparison using strcmp() */
 cout << " Difference between" << str1 << " and " << str2 << "=" << diff << "\n";

 diff = strcmp(str2, str1);
 cout << " Difference between" << str2 << " and " << str1 << "=" << diff << "\n";

 diff = strcmp(str1, str3);
 cout << " Difference between" << str1 << " and " << str3 << "=" << diff << "\n";

 return 0;
}
```

# Input-Output:

```
str1 = abc
str2 = aac
Difference between abc and aac=1
Difference between b and aac=1
Difference between aac and abc=-1
Difference between abc and abc=0
```