+   A. 1 2 3
+   B. 1 2 3 3
+   C. no output
+   D. compilation error
+   E. program runs forever without output

Answer: B

Explanation:

# QUESTION NO: 49

What happens when you attempt to compile and run the following code?

```
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<" "; } };
```

```
int main() {
int t1[]={3,2,4,1,5};
int t2[]={6,10,8,7,9};
vector<int> v1(10);
```