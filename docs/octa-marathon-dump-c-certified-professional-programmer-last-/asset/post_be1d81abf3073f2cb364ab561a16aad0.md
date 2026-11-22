
```cpp
struct Sequence {
int start;
Sequence(int start):start(start){}
int operator()() { return start++; } };
int main() {
vector<int> v1(10);
vector<int> v2(10);
generate(v1.begin(), v1.end(), Sequence(1));
random(v1.begin(),v1.end());
for_each(v1.begin(), v1.end(), Output<int>(cout));cout<<endl;
return 0;
}
```

Program outputs:

- A. 1 2 3 4 5 6 7 8 9 10
- B. 10 9 8 7 6 5 4 3 2 1
- C. 8 2 4 9 5 7 10 6 1 3
- D. compilation error

Answer: D

Explanation:

## QUESTION NO: 220

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
using namespace std;
int main()
{
cout.setf(ios::oct, ios::basefield);
cout<<100<<"" << " ";
cout.setf(ios::showbase);
cout<<100<<"" << " ";
return 0;
}
```

Program outputs:

- A. 144 0144
- B. 144 0x64
- C. 0x144 0144
- D. 0144 100
- E. compilation error

Answer: A

Explanation:

## QUESTION NO: 221

What happens when you attempt to compile and run the following code?

```cpp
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
for_each(v1.begin(), v1.end(), Out<int>(cout));cout<<endl;
return 0;
}
```

Program outputs:

- A. 1 2 3 4 5 6 7 8 9 10
- B. 5 7 3 9 1 10 2 8 4 6
- C. 10 2 8 4 6 5 7 3 9 1
- D. 4 6 8 10 2 7 5 3 1 9
- E. 2 4 6 8 10 1 3 5 7 9

Answer: E

Explanation:

## QUESTION NO: 222

What happens when you attempt to compile and run the following code?

```cpp
#include <deque>
#include <vector>
#include <iostream>
using namespace std;
template<typename T>
int calculate(T start, T end)
{
int s = 0;
while (start != end)
s+= *start; start++;return s;
}
int main ()
{
int t[] = {1, 2 ,3 ,4 ,5 ,6 , 7 , 8 , 9 , 10};
vector<int>v1(t, t+5);
deque<int>d1(t+5, t+10);
cout<<calculate(t,t+10)<<"" << " ";
cout<<calculate(v1.begin()+1,v1.end())<<"" << " ";
cout<<calculate(d1.rbegin()+1, d1.rend()) << " ";
cout<<calculate(t[0], t[10]) << " ";

cout<<endl;
return 0;
}
```

Program outputs:

- A. compilation error
- B. runtime exception
- C. program outputs 55 5 17 55
- D. program outputs 55 5 17 0

Answer: A

Explanation:

## QUESTION NO: 223

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <set>
#include <vector>
using namespace std;
int main(){
int t[] = { 3, 4, 2, 1, 6, 5, 7, 9, 8, 0 };
multiset<int> s1(t,t+10);
s1.insert(s1.find(7), 3);
for(multiset<int>::iterator i=s1.begin();i!= s1.end(); i++) {
cout<<*i<<" ";
}
return 0;
}
```

Program outputs:

- A. program outputs: 0 1 2 3 4 5 6 7 8 9
- B. program outputs: 0 1 2 3 4 5 6 7 8 9
- C. program outputs: 0 1 2 3 4 5 6 7 3 8 9
- D. program outputs: 0 1 2 3 4 5 6 3 7 8 9
- E. runtime exception

Answer: A

Explanation:

## QUESTION NO: 224

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <string>
using namespace std;
template <class T>
class A {
T _v;
public:
A() {}
A(T v): _v(v){}
T getV() { return _v; }

void add(T & a);

void add(string & a);

};

template<class T>
void A<T>::add(T & a) { _v+=a; }

void A<string>::add(string & a) {
_v.insert(0, a);
}

int main()
{
A<string>a("Hello");
string s(" world!");
a.add(s);
cout << a.getV() <<endl;
return 0;
}
```

Program outputs:

- A. program will display: Hello world!
- B. compilation error
- C. program will display: world!Hello
- D. program will run without any output

Answer: B

Explanation:

## QUESTION NO: 225

What happens when you attempt to compile and run the following code?

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<""; } };

struct Add {
int operator()(int &a, int &b) {
return a+b;
}
};
int main() {
int t[]={1,2,3,4,5,6,7,8,9,10};
vector<int> v1(t, t+10);
vector<int> v2(10);
transform(v1.begin(), v1.end(), v2.begin(), bind1st(1,Add()));
for_each(v2.rbegin(), v2.rend(), Out<int>(cout));cout<<endl;
return 0;
}
```

Program outputs:

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. compilation error

Answer: E

Explanation:

## QUESTION NO: 226

What happens when you attempt to compile and run the following code?

```cpp
#include <vector>
#include <iostream>
#include <algorithm>

using namespace std;

void print(int v) { cout<<v<<""; }
struct Sequence {
int start;
Sequence(int start):start(start){}
int operator()() {

return 10*(1+(start++ %3));
}
};

int main() {
vector<int> v1(10);
generate_n(v1.begin(), 10, Sequence(1));
remove(v1.begin(), v1.end(), 10);
for_each(v1.begin(), v1.end(), print);cout<<endl;
return 0;
}
```

Program outputs:

- A. 20 30 10 20 30 10 20 30 10 20
- B. 20 30 20 30 20 30 20
- C. 20 30 20 30 20 30 20 30 10 20
- D. compilation error

Answer: C

Explanation:

## QUESTION NO: 227

What will happen when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <set>
#include <vector>
using namespace std;
int main(){
int t[] = { 3, 4, 2, 1, 6, 5, 7, 9, 8, 0 };
vector<int>v(t, t+10);
set<int> s1(v.begin(),v.end());
s1.insert(v.begin(),v.end());
pair<set<int>::iterator,set<int>::iterator> range;
range = s1.equal_range(6);
cout<<*range.first<<" "<<*range.second<<endl;
return 0;
}
```

The output will be:

- A. 6 6
- B. 5 7
- C. 6 7
- D. 1 5
- E. 6 5

Answer: C

Explanation:

## QUESTION NO: 228

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <set>
#include <vector>
using namespace std;
int main(){
int myints[] = { 3, 4, 2, 1, 6, 5, 7, 9, 8, 0 };
vector<int>v(myints, myints+10);
set<int> s1(v.begin(),v.end());
set<int, greater<int> > s2(v.begin(), v.end());
for(set<int>::iterator i=s1.begin();i!= s1.end(); i++) {
cout<<*i<<" ";
}
for(set<int, greater<int> >::iterator i=s2.begin();i!= s2.end(); i++) {
cout<<*i<<" ";
}
cout<<endl;
return 0;
}
```

Program outputs:

- A. program outputs: 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9
- B. program outputs: 9 8 7 6 5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0
- C. program outputs: 0 1 2 3 4 5 6 7 8 9 9 8 7 6 5 4 3 2 1 0
- D. program outputs: 9 8 7 6 5 4 3 2 1 0 0 1 2 3 4 5 6 7 8 9

Answer: C

Explanation:
