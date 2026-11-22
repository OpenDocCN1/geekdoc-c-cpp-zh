+   A. 1 2 3 4 5 6 7 8 9 10
+   B. 5 7 3 9 1 10 2 8 4 6
+   C. 10 2 8 4 6 5 7 3 9 1
+   D. 4 6 8 10 2 7 5 3 1 9
+   E. 2 4 6 8 10 1 3 5 7 9
+   Answer: C,D,E
+   Explanation:

# QUESTION NO: 150

What happens when you attempt to compile and run the following code?

```
#include <vector>
#include <iostream>
#include <algorithm>
#include <functional>
using namespace std;
class B { int val;
public:
B(int v=0):val(v){}
int getV() const {return val;}
B operator ?(const B &b) const { return B(val ? b.val:));};
```

```
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
```