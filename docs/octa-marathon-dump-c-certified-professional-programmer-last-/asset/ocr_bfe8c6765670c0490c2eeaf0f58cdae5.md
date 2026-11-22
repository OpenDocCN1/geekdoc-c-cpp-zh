```
s1.insert(s1.find(7), 3);
for(multiset<int>::iterator i=s1.begin();i!= s1.end(); i++) {
cout<<*i<<" ";
}
return 0;
}
```

+   - A. program outputs: 0 1 2 3 4 5 6 7 8 9
+   - B. program outputs: 0 1 2 3 4 5 6 7 8 9
+   - C. program outputs: 0 1 2 3 4 5 6 7 3 8 9
+   - D. program outputs: 0 1 2 3 4 5 6 3 7 8 9
+   - E. runtime exception
+   - Answer: A
+   - Explanation:

# QUESTION NO: 224

What happens when you attempt to compile and run the following code?

```
#include <iostream>
#include <string>
using namespace std;
```