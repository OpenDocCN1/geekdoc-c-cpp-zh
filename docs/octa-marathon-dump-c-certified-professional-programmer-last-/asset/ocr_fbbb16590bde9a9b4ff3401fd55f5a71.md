```
int main ()
{
vector<A>v;
A a;
a.setA(10); a.setB(11);
v.push_back(a);
A b = v.front(); v.pop_back();
cout<<b.getB()<<“ ”<<b.getA()<<endl;
return 0;
}
```

+   A. program outputs 11 10
+   B. compilation error
+   C. program outputs 0 10
+   D. program outputs 10 0
+   E. program outputs 11 0

Answer: A

Explanation:

# QUESTION NO: 125

What happens when you attempt to compile and run the following code?

```
#include <iostream>
#include <iomanip>
```