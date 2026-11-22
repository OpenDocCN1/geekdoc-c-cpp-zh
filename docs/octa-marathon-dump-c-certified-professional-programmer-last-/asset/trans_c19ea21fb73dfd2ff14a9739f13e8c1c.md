


```cpp
vector<int> v(t, t + 10);
map<int, string> m;
for (vector<int>::iterator i = v.begin(); i != v.end(); i++) {
stringstream s; s << *i << *i;
m.insert(pair<int, string>(*i, s.str()));
}
pair<map<int, string>::iterator, map<int, string>::iterator> range;
range = m.equal_range(6);
for (map<int, string>::iterator i = range.first; i != range.second; i++) {
cout << i->first << " " ;
}
return 0;
}
```

- A. 程序输出：6
- B. 程序输出：5 7
- C. 程序输出：6 7
- D. 程序输出：1 5
- E. 程序输出：6 5

答案：A
解析：

## 问题编号：209

当您尝试编译并运行以下代码时会发生什么？选择所有可能的答案。

```cpp
#include <iostream>

using namespace std;

class C {

public:
int _c;
C():_c(0){}
C(int c) { _c = c; }
C operator+=(C & b) {
C tmp; tmp._c = _c+b._c;
return tmp;
} };

ostream & operator<<(ostream & c, const C & v) {
c<<v._c; return c; }
```

```cpp
template <class T>
class A {
T _v;
public:
A() {}
A(T v): _v(v){}
T getV() { return _v; }
void add(T & a) { _v+=a; }
};
```

```cpp
int main()
{
A<int> b(2);
A<C>a (5);
a.add(C());
cout << a.getV() <<endl;
return 0;
}
```

- A. 程序将显示：5
- B. 程序无法编译
- C. 程序将编译
- D. 程序将导致运行时异常

答案：A,C
解析：

## 问题编号：210

当您尝试编译并运行以下代码时会发生什么？选择所有适用项。

```cpp
#include <vector>
#include <iostream>
using namespace std;
int main ()
{
vector<int>v1(10, 3);
v1.push_back(3);
cout<<v1.capacity()<<""<< v1.size()<<endl;
return 0;
}
```

- A. 程序显示 4 4
- B. 程序显示 10 3
- C. 向量 v1 的大小为 11
- D. 向量 v1 的所有元素值均相同

答案：C,D
解析：

## 问题编号：211

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <list>
#include <iostream>
using namespace std;
bool mycomparison (int first, int second){return first>second;}
template<class T>
void print(T start, T end) {
while (start != end) {
std::cout << *start << "; "; start++;
}
}
int main()
{
int t1[] = { 1, 7, 8, 4, 5 };
list<int> t1(t1, t1 + 5);
int t2[] = { 3, 2, 6, 9, 0 };
list<int> t2(t2, t2 + 5);
t1.sort(mycomparison);
t2.sort(mycomparison);
t1.merge(t2,mycomparison);
print(t1.begin(), t1.end());
print(t2.begin(), t2.end()); cout<<endl;
return 0;
}
```

- A. 程序输出：9 8 7 6 5 4 3 2 1 0
- B. 程序输出：9 8 7 6 5 4 3 2 1 0 9 8 7 6 5 4 3 2 1 0
- C. 程序输出：9 8 7 6 5 4 3 2 1 0 9 6 3 2 0
- D. 程序输出：0 1 2 3 4 5 6 7 8 9 0 2 3 6 9
- E. 程序输出：0 1 2 3 4 5 6 7 8 9

答案：A
解析：

## 问题编号：212

当您尝试编译并运行以下代码时会发生什么，假设您输入以下序列：true true<enter>？

```cpp
#include <iostream>

#include <string>
using namespace std;
int main ()
{
bool a,b;
cin>>a>>b;
cout<<a<<b<<endl;
return 0;
}
```

程序将输出：

- A. true true
- B. falsefalse
- C. 11
- D. 00
- E. 以上都不是

答案：E
解析：

## 问题编号：213

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>

#include <iostream>

#include <algorithm>

#include <functional>

using namespace std;

class B { int val;

public:
B(int v=0):val(v){}
int getV() const {return val;}
B operator +(const B &b)const { return B(val + b.val);} };
```

```cpp
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<" "; } };
```

```cpp
template<typename A> struct Add : public binary_function<A, A, A> {
A operator() (const A &a, const A &b) const { return a+b; }};
int main() {
int t[]={1,2,3,4,5,6,7,8,9,10};
vector<B> v1(t, t+10);
vector<B> v2(10);
transform(v1.begin(), v1.end(), v2.begin(), bind1st(ptr_fun (Add<B>()), 1));
for_each(v2.rbegin(), v2.rend(), Out<B>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. 编译错误

答案：E
解析：

## 问题编号：214

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
using namespace std;
class C {};
template <class T>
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
A<int> b;
A<C> a;
a.add(C());
cout << b.getV() << endl;
return 0;
}
```

- A. 程序将显示：0
- B. 程序无法编译
- C. 程序将编译
- D. 程序将导致运行时异常

答案：B
解析：

## 问题编号：215

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <functional>
using namespace std;
class B { int val;
public:
B(int v):val(v){}
int getV() const {return val;} bool operator > (const B & v) const { return val>v.val; } };
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
template<class T>struct Out {
ostream & out;
Out(ostream &o): out(o){}
void operator() (const T & val ) { out<<val<<""; } };
```

```cpp
int main() {
B t[]={3,2,4,1,5,10,9,7,8,6};
vector<B> v1(t,t+10);
cout<<*max_element(v1.begin(), v1.end(), greater<B>());
cout<<endl;
return 0;
}
```

程序输出：

- A. 3
- B. 1
- C. 6
- D. 10
- E. 编译错误

答案：B
解析：

## 问题编号：216

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
#include <set>
#include <iostream>
#include <algorithm>
using namespace std;
class B { int val;
public:
B(int v):val(v){}
int getV() const {return val;} bool operator < (const B & v) const { return val<v.val; } };
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}

template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<" "; } };
int main() {
int t[]={8, 10, 5, 1, 4, 6, 2, 7, 9, 3};
deque<B> d1(t, t+10);
sort(d1.begin(), d1.end());
set<B> s1(t,t+10);
cout<<binary_search(s1.begin(),s1.end(), B(4))<<" "<<binary_search(d1.begin(),d1.end(), B(4))<<endl;
return 0;
}
```

程序输出：

- A. 1 0
- B. 1 1
- C. 0 0
- D. 0 1
- E. 编译错误

答案：B
解析：

## 问题编号：217

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
#include <iostream>
#include <algorithm>

#include <functional>
using namespace std;
class B { int val;

public:
B(int v):val(v){}
int getV() const {return val;} bool operator > (const B & v) const { return val>v.val; } };
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
template<class T>struct Out {
ostream & out; Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<" "; } };
int main() {
int t[]={20, 30, 10, 20, 30, 10, 20, 30, 10, 20};
deque<B> d1(t, t+10);
sort(d1.begin(), d1.end(), greater<B>());
pair<deque<B>::iterator, deque<B>::iterator > result = equal_range(d1.begin(), d1.end(),
B(20),

greater<B>());
for_each(result.first, result.second, Out<B>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. 30 30 30 20 20 20 20 10 10 10
- B. 20 20 20 20
- C. 30 20 20 20 10
- D. 20 20 20 20 10
- E. 30 20 20 20 20 10

答案：B
解析：

## 问题编号：218

当您尝试编译并运行以下代码时会发生什么，假设您输入以下序列：one two three<enter>？

```cpp
#include <iostream>
#include <string>
using namespace std;
int main ()
{
string a;
getline(cin, a);
cout<<a<<endl;
return 0;
}
```

程序将输出：

- A. one
- B. one two three
- C. 运行时异常
- D. 编译错误
- E. 结果未指定

答案：B
解析：

## 问题编号：219

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>

#include <algorithm>

using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator()(const T & val ) {
out<<val<<"" ;
}
};
```

