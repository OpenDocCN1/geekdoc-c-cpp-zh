```
return 0;
}
```

+   A. program outputs: 1 2 3 4 5
+   B. program outputs: 1 2 4 5
+   C. program outputs: 1 1 2 2 3 3 4 4 5 5
+   D. program outputs: 1 1 2 2 3 3 4 4 5 5
+   E. compilation error

Answer: A
Explanation:

# QUESTION NO: 17

What happens when you attempt to compile and run the following code?

```
#include <vector>
#include <iostream>
#include <algorithm>
#include <functional>
using namespace std;
template<class T>struct Out {
ostream & out;
```

```
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<“ ,” };
```