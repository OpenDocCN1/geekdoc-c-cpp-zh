```
};

int main()
{
A<int> a(1);
a.add(10);
cout.setf( ios::showpoint );
cout << a.getV() << " " << a.get(1.0)<<endl;
return 0;
}
```

+   - A. program will display: 11 11
+   - B. program will not compile
+   - C. program will display: 11.0000 11
+   - D. program will display: 11 11.000

Answer: D

Explanation:

# QUESTION NO: 75

What happens when you attempt to compile and run the following code?

```
#include <iostream>
using namespace std;
void g(int a)
```