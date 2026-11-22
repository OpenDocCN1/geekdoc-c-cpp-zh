# QUESTION NO: 89

What happens when you attempt to compile and run the following code?

```
#include <iostream>
#include <algorithm>
#include <map>
using namespace std;
```

```
void myfunction(pair<int, int> i) {
cout << " " << i.first;
}
```

```
int main() {
int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
```

```
map<int, int> m;
for(int i=0; i < 10; i++) {
m[i]=t[i];
}
```

```
for_each(m.begin(), m.end(), myfunction);
return 0;
```