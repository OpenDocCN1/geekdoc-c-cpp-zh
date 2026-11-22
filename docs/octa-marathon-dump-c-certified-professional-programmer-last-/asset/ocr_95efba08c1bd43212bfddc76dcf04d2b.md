```
}
```

# Program outputs:

+   A. 1 2 3 4 5 6 7 8 9 10
+   B. 10 9 8 7 6 5 4 3 2 1
+   C. no output
+   D. compilation error

Answer: A

# Explanation:

# QUESTION NO: 63

What happens when you attempt to compile and run the following code?

```
#include <iostream>
#include <algorithm>
#include <set>
using namespace std;
class A {
int a;
public:
A(int a) : a(a) {}
int getA() const { return a; } void setA(int a) { this->a = a; }
bool operator < (const A & b) const { return a<b.a; }
```