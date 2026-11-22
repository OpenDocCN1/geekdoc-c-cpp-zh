
- A. program outputs 1 1 1 1 1 1 1 1 1 1 1 1
- B. compilation error
- C. program outputs 1 1 1 1 1 1 1 1 1 1 1 2 3 4 5
- D. program outputs 1 2 3 4 5 0 0 0 0 0 1 2 3 4 5 0 0 0 0

Answer: A

Explanation:

## QUESTION NO: 55

What will happen when you attempt to compile and run the following code?

```cpp
#include <iostream>
using namespace std;
template <class T>
class A {
T v;
public:
A(T v);
};
```

```cpp
template<class T>
A::A(T v):_v(v) {}
int main()
{
A<int> a(2);
cout<<1<<endl;
return 0;
}
```

- B. program will display: 1
- C. program will not compile
- D. program will compile
- E. program will cause runtime exception

Answer: B

Explanation:

## QUESTION NO: 56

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
int t1[]={1,2,3,4,5,6,7,8,9,10};
int t2[]={1,2,3,4,5,6,7,8,9,10};
vector<int> v1(t1, t1+10);
vector<int> v2(t2, t2+10);
vector<int> v3(10);
transform(v1.begin(), v1.end(), v2.rbegin(), v3.begin(), minus<int>());
for_each(v3.rbegin(), v3.rend(), Out<int>(cout));cout<<endl;
return 0;
}
```

### Program outputs:

- A. 9 7 5 3 1 -1 -3 -5 -7 -9
- B. -1 -3 -5 -7 -9 9 7 5 3 1
- C. 1 3 5 7 9 -1 -3 -5 -7 -9
- D. 1 3 5 7 9 -1 -3 -5 -7 -9
- E. -9 -7 -5 -3 -1 1 3 5 7 9

Answer: A

Explanation:

## QUESTION NO: 57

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
struct Add : public binary_function<int, int, int> {
int operator() (const int & a, const int & b) const {
return a+b;
} };
int main() {
int t[]={1,2,3,4,5,6,7,8,9,10};
vector<int> v1(t, t+10);
vector<int> v2(10);
transform(v1.begin(), v1.end(), v2.begin(), bind1st(Add(), 1));
for_each(v2.rbegin(), v2.rend(), Out<int>(cout));cout<<endl;
return 0;
}
```

### Program outputs:

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. compilation error

Answer: D

Explanation:

## QUESTION NO: 58

Which changes introduced independently will allow the code to compile and display “one” “eight” “nine” “ten”? Choose all that apply.

```cpp
#include <iostream>
#include <map>
#include <string>
using namespace std;
class A {
int a;
public:
A(int a):a(a){}
int getA() const { return a;}
/* Insert Code Here 1 */
};
/* Insert Code Here 2 */
int main(){
int t[] = { 3, 4, 2, 1, 6, 5, 7, 9, 8, 10 };
string s[] = {"three","four","two","one","six","five","seven","nine","eight","ten"};
multimap<A,string> m;/* Replace Code Here 3 */
for(int i=0; i<10; i++) {

m.insert(pair<A,string>(A(t[i]),s[i]));
}
m.erase(m.lower_bound(2),m.upper_bound(7));
multimap<A, string>::iterator i=m.begin();/* Replace Code Here 4 */
for( ; i!= m.end(); i++) {
cout<<i->second<<" ";
}
cout<<endl;
return 0;
}
```

- A. operator int() const { return a;} inserted at Place 1
- B. bool operator < (const A & b) const { return a<b.a;} inserted at Place 1
- C. bool operator < (const A & b) const { return b.a<a;} inserted at Place 1
- D. struct R { bool operator ()(const A &a, const A & b) { return a.getA()<b.getA();} }; inserted at Place 2 replacing line marked 3 with multimap<A, string, R> m; replacing line marked 4 with multimap<A, string, R>::iterator i=m.begin();

Answer: A,B,D

Explanation:

## QUESTION NO: 59

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <algorithm>
#include <map>
using namespace std;

int main() {

int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
map<int, int> m;
for(int i=0; i < 10; i++ ) {

m[i]=t[i];
}
map<int, int>::iterator it = find(m.begin(), m.end(), 5);
cout<<it->first;
return 0;
}
```

### Program outputs:

- A. 5
- B. 4
- C. 10
- D. compilation error

Answer: D

Explanation:

## QUESTION NO: 60

What happens when you attempt to compile and run the following code? Choose all that apply.

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <list>
#include <algorithm>
#include <iomanip>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) {out<<setw(3)<<hex<<val; };
int main () {
int t[] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
fstream f("test.out", ios::trunc|ios::out);
list<int> l(t, t+10);
for_each(l.begin(), l.end(), Out<int>(f));
f.close(); f.open("test.out");
for( ; f.good(); ) {
int i; f>>i;
cout<<i<<" ";
}
f.close();
return 0;
}
```

- A. file test.out will be opened writing
- B. file test.out will be truncated
- C. file test.out will be opened for reading
- D. no file will be created nor opened
- E. program will display sequence 1 2 3 4 5 6 7 8 9 10

Answer: A,B,C,E

Explanation:

## QUESTION NO: 61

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

void add(T & a) { _v+=a; }

void add(string & a) {
    _v.insert(0, a);
}

};

int main()
{
A<string>a("Hello");
string s(" world!");
a.add(s);
cout << a.getV() << endl;
return 0;
}
```

- A. program will display: Hello world!
- B. compilation error
- C. program will display: world!Hello
- D. program will run without any output

Answer: B

Explanation:

## QUESTION NO: 62

What happens when you attempt to compile and run the following code?

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator()(const T & val ) {
out<<val<<" "; };
};
struct Sequence {
int start;
Sequence(int start):start(start){}
int operator()() {
return start++; } };
int main() {
vector<int> v1(10);

vector<int> v2(10);
generate(v1.begin(), v1.end(), Sequence(1));
reverse_copy(v1.begin(), v1.end(), v2.rbegin());
sort(v2.begin(), v2.end(), less_equal<int>());
for_each(v2.begin(), v2.end(), Out<int>(cout));cout<<endl;
return 0;
}
```

### Program outputs:

- A. 1 2 3 4 5 6 7 8 9 10
- B. 10 9 8 7 6 5 4 3 2 1
- C. no output
- D. compilation error

Answer: A

Explanation:

## QUESTION NO: 63

What happens when you attempt to compile and run the following code?

```cpp
#include <iostream>
#include <algorithm>
#include <set>
using namespace std;
class A {
int a;
public:
A(int a) : a(a) {}
int getA() const { return a; } void setA(int a) { this->a = a; }
bool operator < (const A & b) const { return a<b.a; }
};
struct Compare {
bool operator ()(A & a) {
if (a.getA() < 5) return true;
return false;
}
};

int main () {
int t[] = {1,2,3,2,3,5,1,2,7,3,2,1,10, 4,4,5};
set<A> d (t,t+15);
int number = count_if(d.begin(), d.end(), Compare());
cout<< number<<endl;
return 0;
}
```

### Program outputs:

- A. 12
- B. 4
- C. 2
- D. 0
- E. compilation error

Answer: E

Explanation:

## QUESTION NO: 64

Given three files: class.h, class.cpp and main.cpp containing small C++ project, which sentences are TRUE if you attempt to compile and run the program? Assume that the whole compiling environment is properly set.

// File: main.cpp

```cpp
#include <iostream>
#include "class.h"
using namespace std;

int main()
{
A<int> a;
cout << a.getV() << endl;
return 0;
}
```

//File: class.h

```cpp
#ifndef _CLASS_
#define _CLASS_
template <class T>
class A {
    T _v;
    public:
    A() { }
    A(T v);
    T getV();
    };
#endif
```

//File: class.cpp

```cpp
#include "class.h"

template<typename T>
A<T>::A(T v):_v(v) {}

template<class T>
T A<T>::getV() { return _v; }
```

- A. program will display: 0
- B. program will not compile
- C. program will display unpredictable number
- D. program will be not linked

Answer: D

Explanation:
