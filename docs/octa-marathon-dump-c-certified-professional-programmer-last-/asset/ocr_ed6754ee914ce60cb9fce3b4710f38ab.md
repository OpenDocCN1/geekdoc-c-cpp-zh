```
return 0;
}
```

A. program outputs: one two three four five six seven eight nine ten 11
B. program outputs: one two three four five six seven eight nine ten 10
C. program outputs: one two three four five six seven eight nine ten 10
D. program outputs: eleven one two three four five six seven eight nine ten 10
E. compilation error
Answer: E

Explanation:

# QUESTION NO: 192

What happens when you attempt to compile and run the following code?

```
#include <vector>
#include <string>
#include <iostream>
#include <algorithm>
#include <ctype.h>
using namespace std;
template<typename T>class B { T val;
public:
B(T v):val(v){}
T getV() const {return val;} };
```