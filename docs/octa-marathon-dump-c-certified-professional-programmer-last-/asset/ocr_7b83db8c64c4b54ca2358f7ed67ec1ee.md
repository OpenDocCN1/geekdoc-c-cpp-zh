```
for(map<int, string>::iterator i=m.begin();i!= m.end(); i++) {
cout<<"<*"<<i->second<<" ";
}
return 0;
}
```

+   A. program outputs: 3 4 2 1 6 5 7 9 8 0
+   B. program outputs: 00 11 22 33 44 55 66 77 88 99
+   C. program outputs: 0 1 2 3 4 5 6 7 8 9
+   D. program outputs: 0 00 1 11 2 22 3 33 4 44 5 55 6 66 7 77 8 88 9 99

+   E. compilation error
+   Answer: E
+   Explanation:

# QUESTION NO: 48

What will happen when you attempt to compile and run the code below, assuming that file
test.in
contains the following sequence: 1 2 3?

```
#include <iostream>
#include <fstream>
#include <string>
#include <list>
#include <algorithm>
using namespace std;
template<class T>struct Out {
```