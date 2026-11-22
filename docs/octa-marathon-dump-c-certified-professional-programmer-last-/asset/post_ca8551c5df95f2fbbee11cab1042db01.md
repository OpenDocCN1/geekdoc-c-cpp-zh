
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}

```cpp
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() ( const T & val ) { out<<val<<" "; } };
struct Add {
B operator()(B & a, B & b) { return a+b; } };
int main() {
B t[]={1,2,3,4,5,6,7,8,9,10};
vector<B> v1(t, t+10);
vector<B> v2(10);
transform(v1.begin(), v1.end(), v2.begin(), bind2nd(Add(),1));
for_each(v2.rbegin(), v2.rend(), Out<B>(cout));cout<<endl;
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

## QUESTION NO: 134

What happens when you attempt to compile and run the following code?

```cpp
#include <list>
#include <iostream>

using namespace std;
template<class T> void print(T start, T end) {
while (start != end) {
std::cout << *start << " "; start++;
}
}
class A {
int a;
public:
A(int a):a(){}
operator int () const { return a;}int getA() const { return a;}
};
int main() {
int t1[] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
list<A> l1(t1, t1 + 10);
list<A> l2(l1);
l2.reverse(); l1.splice(l1.end(),l2);
l1.pop_back();l1.unique();
print(l1.begin(), l1.end()); cout<<endl;
return 0;
}
```

- A. compilation error
- B. runtime exception
- C. program outputs: 1 2 3 4 5 6 7 8 9 10 9 8 7 6 5 4 3 2
- D. program outputs: 1 2 3 4 5 6 7 8 9 10 10 9 8 7 6 5 4 3 2
- E. program outputs: 1 2 3 4 5 6 7 8 9 10 9 8 7 6 5 4 3 2 1

Answer: C

Explanation:

## QUESTION NO: 135

What will happen when you attempt to compile and run the code below, assuming that you enter
the following sequence: one two three<enter>?

```cpp
#include <iostream>
#include <string>
using namespace std;

int main ()
{
string a;
cin.getline(a);
cout<<a<<endl;
return 0;
}
```

Program will output:

- A. one
- B. one two three
- C. runtime exception
- D. compilation error
- E. the result is unspecified

Answer: D

Explanation:

## QUESTION NO: 136

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <set>
#include <list>
using namespace std;
int main(){
int t[] = { 1, 1, 2, 2, 3, 3, 4, 4, 5, 5 };
list<int>v(t, t+10);
multiset<int> s1(v.begin(),v.end());
if (s1.count(3) == 2) {
s1.erase(3);
}
for(multiset<int>::iterator i=s1.begin();i!= s1.end(); i++) {
cout<<*i<<" ";
}
return 0;
}
```

- A. program outputs: 1 2 3 4 5
- B. program outputs: 1 2 4 5
- C. program outputs: 1 1 2 2 3 3 4 4 5 5
- D. program outputs: 1 1 2 2 3 3 4 4 5 5
- E. compilation error

Answer: D

Explanation:

## QUESTION NO: 137

Which are NOT valid instantiations of priority_queue object:

```cpp
#include <iostream>
#include <deque>
#include <list>
#include <queue>
#include <vector>
using namespace std;

int main()
{
deque<int> mydeck;list<int> mylist; vector<int> myvector;
priority_queue<int> first;//line I
priority_queue<int, deque<int> > second;//line II
priority_queue<int> third(first);//line III
priority_queue<int, list<int> > fourth(third);//line IV
priority_queue<int, vector<int> > fifth(myvector.begin(), myvector.end());//line V
return 0;
}
```

- A. line I
- B. line II
- C. line III
- D. line IV
- E. line V

Answer: D

Explanation:

## QUESTION NO: 138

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
s1.insert(v.begin(),v.end());
s1.erase(s1.lower_bound(2),s1.upper_bound(7));
for(set<int>::iterator i=s1.begin();i!= s1.end(); i++ ) {
cout<<*i<<" ";
}
return 0;
}
```

- A. program outputs: 0 1 8 9
- B. program outputs: 2 3 4 5 6 7
- C. program outputs: 1 6 5 7
- D. program outputs: 3 4 9 8 0

Answer: A

Explanation:

## QUESTION NO: 139

What will happen when you attempt to compile and run the code below, assuming that you enter
the following sequence: 1 2 3 4 quit<enter>?

```cpp
#include <iostream>
#include <string>
#include <list>
#include <algorithm>

using namespace std;

template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator()(const T & val ) {out<<val<<"" ; } ;

int main ()
{
list<string> l;
while(cin.good())
{
string s;
cin>>s;
if (s == "quit") break;
l.push_back(s);
}
for_each(l.begin(), l.end(), Out<string>(cout));
return 0;
}
```

Program will output:

- A. 1 2 3 4
- B. 1 2 3 4 quit
- C. 1
- D. program runs forever without output

Answer: A

Explanation:

## QUESTION NO: 140

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <set>
using namespace std;
void myfunction(int i) {
cout << i << " ";
}
int multiply(int a) {
return a*2;
}

int main() {
int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
vector<int> v1(t, t+10);
set<int> s1(t, t+10);
transform(s1.begin(), s1.end(), v1.begin(), multiply);
transform(v1.begin(), v1.end(), s1.begin(), multiply);
for_each(s1.begin(), s1.end(), myfunction);
return 0;
}
```

Program outputs:

- A. 20 10 18 12 4 8 14 16 6 2
- B. 2 4 6 8 10 12 14 16 18 20
- C. 4 8 12 16 20 24 28 32 36 40
- D. compilation error

Answer: D

Explanation:

## QUESTION NO: 141

What happens when you attempt to compile and run the following code?

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <functional>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<" "; } };
int main() {
int t[]={3,2,4,1,5,6,10,8,7,9};
vector<int> v1(t, t+10);
for_each(v1.begin(), v1.end(), bind1st(plus<int>(), 1));
for_each(v1.rbegin(), v1.rend(), Out<int>(cout));cout<<endl;
return 0;
}
```

Program outputs:

- A. 3 2 4 1 5 6 10 8 7 9
- B. 4 3 5 2 6 7 11 9 8 10
- C. 9 7 8 10 6 5 1 4 2 3
- D. 10 8 9 11 7 6 2 5 3 4
- E. compilation error

Answer: C

Explanation:

## QUESTION NO: 142

What will happen when you attempt to compile and run the following code? Choose all possible answers.

```cpp
#include <iostream>

using namespace std;

class B {};

template <typename T>
class A {
T _v;
public:
A() {}
A(T v): _v(v){}
T getV() { return _v; }
void add(T a) { _v+=a; }
};

int main()
{
A<int> a(1);
A<B>b;
a.add(10);
cout << a.getV() <<endl;
return 0;
}
```

- A. program will display:11
- B. program will not compile
- C. program will compile
- D. program will cause runtime exception

Answer: A,C

Explanation:

## QUESTION NO: 143

What will happen when you attempt to compile and run the following code?

```cpp
#include <deque>
#include <vector>
#include <iostream>
using namespace std;

class A
{
int a;
public:
A(int a) {this->a = a; c++;}
~A() { c--;}
static int c;
};
int A::c(0);
int main ()
{
A t[] = {0, 1, 2, 3, 4, 5, 6, 7, 8 , 9};
vector<A>v1(t, t+10);
deque<A>d1(v1.begin(), v1.end());
deque<A> d2;
d2 = d1;
cout<<A::c<< endl;
return 0;
}
```

How many objects of type A will be created:

- A. 10
- B. 20
- C. 30
- D. 40

Answer: D

Explanation:

## QUESTION NO: 144

What happens when you attempt to compile and run the following code?

```cpp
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

- A. 64.21 64.21
- B. 64.21 0x64.21
- C. 0x64.21 0x64.21
- D. 100.33 100.33
- E. compilation error

Answer: D

Explanation:

## QUESTION NO: 145

What happens when you attempt to compile and run the following code?

```cpp
#include <list>
#include <deque>
#include <iostream>
using namespace std;
template<class T>
void print(T start, T end) {
while (start != end) {
std::cout << *start << " "; start++;
}
}

int main()
{
int t1[] = { 1, 7, 8, 4, 5 };
list<int> l1(t1, t1 + 5);
int t2[] = { 3, 2, 6, 9, 0 };
deque<int> d1(t2, t2 + 5);
```
