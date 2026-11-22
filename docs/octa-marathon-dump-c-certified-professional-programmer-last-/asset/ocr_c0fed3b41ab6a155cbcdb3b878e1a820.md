D. place 1: bool operator < (const A & b) { return this?>a < b.a;}
friend ostream & operator <<<(ostream & c, const A & a);
place 2: ostream & operator <<<(ostream & c, const A & a) { c<<<a.a; return c;}
E. place 1: bool operator < (const A & b) { return this?>a < b.a;}
place 2: ostream & operator <<<(ostream & c, const A & a) { c<<<a.a; return c;}
Answer: A,B,D
Explanation:

# QUESTION NO: 42

What happens when you attempt to compile and run the following code?

```
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

int main () {
int t[] = {1,2,3,4,5,1,2,3,4,5};
vector<int> v (t,t+10);
vector<int>::iterator it;
int m1[] = {1, 2, 3};
it = search (v.begin(), v.end(), m1, m1+3);
cout <<< "found at position: " << it?v.begin() << endl;
return 0;
}
```