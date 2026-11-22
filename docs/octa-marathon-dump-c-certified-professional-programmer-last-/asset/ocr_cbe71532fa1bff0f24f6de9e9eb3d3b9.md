```
cin>>i;
l.push_back(i);
}
for_each(l.begin(), l.end(), Out<int>(cout));
return 0;
}
```

Program will output:

+   A. 1 2 3
+   B. 1 2 3 end
+   C. 1
+   D. compilation error
+   E. program runs forever without output
+   Answer: E
+   Explanation:

QUESTION NO: 22

What happens when you attempt to compile and run the following code?

```
#include <iostream>
#include <set>
#include <vector>
using namespace std;
template<class T> void print(T start, T end) {
while (start != end) {
std::cout << *start << " "; start++;
}
}
```