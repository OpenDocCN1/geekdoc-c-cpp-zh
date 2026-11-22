# QUESTION NO: 93

What will happen when you attempt to compile and run the following code?

```
#include <deque>
#include <vector>
#include <iostream>
using namespace std;
int main ()
{
vector<int>v1;
deque<int>d1;
for(int i=0; i<5; i++)

{
v1.push_back(i);v1.push_front(i);
d1.push_back(i);d1.push_front(i);
}
for(int i=0; i<d1.size(); i++)
{
cout<<d1[i]<<“<”<<v1[i]<<“<”;
}
cout<<endl;
return 0;
}
```