```
int main () {
int t[] = {1,2,3,2,3,5,1,2,7,3,2,1,10, 4,4,5};
set<int> s(t,t+15);

int number = count_if(s.begin(), s.end(), Even()));
cout<< number<<endl;
return 0;
}
```

Program outputs:

+   - A. 4
+   - B. 3
+   - C. 7
+   - D. 8
+   - E. compilation error

Answer: B

Explanation:

QUESTION NO: 153

What happens when you attempt to compile and run the following code?

```
#include <vector>
```