```
#include <deque>
#include <vector>
#include <iostream>
using namespace std;
int main ()
{
int t[] = {1, 2, 3 ,4 ,5 , 6 , 7 , 8 , 9 , 10};

deque<int>d1(t, t+10);
vector<int>v1(t, t +10);
cout<<v1.size()<<""<<v1.capacity()<<"" ;
cout<<d1.size()<<""<<d1.capacity()<<"" ;
d1.resize(12); v1.resize(12);
cout<<v1.size()<<""<<v1.capacity()<<"" ;
cout<<d1.size()<<""<<d1.capacity()<<"" ;
d1.reserve(20);v1.reserve(20);
cout<<v1.size()<<""<<v1.capacity()<<"" ;
cout<<d1.size()<<""<<d1.capacity()<<endl;
return 0;
}
```

A. the output is 10 10 10 10 12 12 12 20 20

B. reserve and resize means exactly the same

C. there are compilation errors

D. capacity is always smaller then size