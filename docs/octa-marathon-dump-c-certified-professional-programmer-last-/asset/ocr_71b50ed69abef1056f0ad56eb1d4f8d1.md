D. 40
Answer: D
Explanation:

# QUESTION NO: 144

What happens when you attempt to compile and run the following code?

```
#include <iostream>
using namespace std;
int main()
{
cout.setf(ios::hex, ios::basefield);
cout<<100.33<<' ';
cout.setf(ios::showbase);
cout<<100.33<<' ';
return 0;
}
```

Program outputs:

+   A. 64.21 64.21
+   B. 64.21 0x64.21
+   C. 0x64.21 0x64.21