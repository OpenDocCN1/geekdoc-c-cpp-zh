```
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator()(const T & val ) { out<<val<<"" << ", "; }
};
struct Sequence {
int start;
Sequence(int start):start(start){}
int operator()() { return start++; }
};
struct Odd { bool operator()(int v) { return v%2==0; } };
int main() {
vector<int> v1(10);
vector<int> v2(10);
generate(v1.begin(), v1.end(), Sequence(1));
stable_partition(v1.begin(), v1.end(), Odd());
for_each(v1.begin(), v1.end(), Out<int>(cout ));cout<<endl;
return 0;
}
```

Program outputs:

+   - A. 1 2 3 4 5 6 7 8 9 10
+   - B. 5 7 3 9 1 10 2 8 4 6
+   - C. 10 2 8 4 6 5 7 3 9 1