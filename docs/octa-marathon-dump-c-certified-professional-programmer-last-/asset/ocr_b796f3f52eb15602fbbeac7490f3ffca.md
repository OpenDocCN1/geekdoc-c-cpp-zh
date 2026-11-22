```
int t[] = { 1, 1, 2, 2, 3, 3, 4, 4, 5, 5 };
string s[] = { "one", "one", "two", "two", "three", "three", "four", "four", "five", "five"};
map<int, string> m;
for (int i = 0; i < 10; i++) {
m.insert(pair<int, string>(t[i], s[i]));
}
if (m.count(3) == 2) {
m.erase(3);
}
for (map<int, string>::iterator i = m.begin(); i != m.end(); i++) {
cout << i->first << " " ;
}
return 0;
}
```

+   A. program outputs: 1 2 3 4 5
+   B. program outputs: 1 2 4 5
+   C. program outputs: 1 1 2 2 3 3 4 4 5 5
+   D. program outputs: 1 1 2 3 3 4 4 5 5
+   E. program outputs: one two three four five
+   Answer: A
+   Explanation:

# QUESTION NO: 185

What happens when you attempt to compile and run the following code?

```
#include <vector>
#include <iostream>
int main ()
```