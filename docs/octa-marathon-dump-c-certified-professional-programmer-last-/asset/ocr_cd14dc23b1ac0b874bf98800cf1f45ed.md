```
```cpp
list<int> mylist;
vector<int> myvector;
stack<int> first;// Line I
stack<int> second(mydeck);// Line II
stack<int> third(second);// Line III
stack<int, list<int> > fourth(mylist);// Line IV
stack<int, vector<int> > fifth(myvector);// Line V
return 0;
}
```
```

+   A. line I
+   B. line II
+   C. line III
+   D. line IV
+   E. line V

Answer: A,B,C,D,E
Explanation:

# QUESTION NO: 26

What happens when you attempt to compile and run the following code?

```
```cpp
#include <deque>
#include <iostream>
#include <algorithm>
```
```

```
```cpp
using namespace std;
```
```