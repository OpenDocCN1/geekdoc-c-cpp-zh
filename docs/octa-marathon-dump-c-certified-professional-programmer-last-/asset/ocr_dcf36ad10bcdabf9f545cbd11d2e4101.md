B. compilation error
C. 1 2 3 4 5 6 7 8 9 10 1 2 3 4 5 6 7 8 9 10
D. 1 2 3 4 5 6 7 8 9 10 10 9 8 7 6 5 4 3 2 1
E. 10 9 8 7 6 5 4 3 2 1 10 9 8 7 6 5 4 3 2 1
Answer: B
Explanation:

# QUESTION NO: 16

What happens when you attempt to compile and run the following code?

```
#include <iostream>
#include <set>
#include <list>
using namespace std;
int main(){
int t[] = { 1, 1, 2, 2, 3, 3, 4, 4, 5, 5 };
list<int>v(t, t+10);
set<int> s1(v.begin(),v.end());
if (s1.count(3) == 2) {
s1.erase(3);
}
for(set<int>::iterator i=s1.begin();i!= s1.end(); i++) {
cout<<*i<<" ";
}
}
```