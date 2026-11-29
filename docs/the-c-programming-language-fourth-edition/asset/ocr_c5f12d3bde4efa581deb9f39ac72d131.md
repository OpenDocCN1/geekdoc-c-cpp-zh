The purpose of transform() is to allow optimization of code in which a string is compared to many others. This is useful when implementing a search among a set of strings.

The compare() function does the basic string comparison according to the rules defined for a particular collate. It returns:

+   1 if the first string is lexicographically greater than the second
+   0 if the strings are identical
+   -1 if the second string is greater than the first

For example:

```
void f(const string& s1, const string& s2, const collate<char>& cmp)
{
const char* cs1 {s1.data()};
// because compare() operates on char[]s
const char* cs2 {s2.data()};
switch (cmp.compare(cs1,cs1+s1.size(),cs2,cs2+s2.size()) {
case 0:
// identical strings according to cmp
// ...
break;
```