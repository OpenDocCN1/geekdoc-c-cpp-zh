```
set_difference(t1,t1+5,t2,t2+5,v1.begin());
for_each(v1.begin(), v1.end(), Out<int>(cout));cout<<endl;
return 0;
}
```

Program outputs:

+   A. 1 2 3 4 5 6 8 0 0 0
+   B. 3 4 0 0 0 0 0 0 0 0
+   C. 6 8 0 0 0 0 0 0 0 0
+   D. compilation error
+   E. 1 2 5 0 0 0 0 0 0 0

Answer: B

Explanation:

# QUESTION NO: 77

What happens when you attempt to compile and run the following code?

```
#include <list>
#include <iostream>
#include <deque>
using namespace std;
template<class T> void print(T start, T end) {
while (start != end) {
```