# Program outputs:

+   A. 1 1
+   B. 1 0
+   C. 0 1
+   D. 0 0
+   E. compilation error

Answer: A

Explanation:

# QUESTION NO: 182

What happens when you attempt to compile and run the following code?

```
#include <deque>
#include <iostream>
#include <algorithm>
#include <functional>
using namespace std;
class B { int val;
public:
B(int v=0):val(v){}
int getV() const {return val;}
B operator +(const B &b)const { return B(val + b.val);} };
```