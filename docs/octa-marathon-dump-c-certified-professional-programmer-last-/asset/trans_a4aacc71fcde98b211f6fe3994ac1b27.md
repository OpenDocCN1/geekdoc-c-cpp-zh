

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

程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. compilation error

答案：E

解释：

## 问题编号：134

当您尝试编译并运行以下代码时会发生什么？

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

- A. 编译错误
- B. 运行时异常
- C. 程序输出：1 2 3 4 5 6 7 8 9 10 9 8 7 6 5 4 3 2
- D. 程序输出：1 2 3 4 5 6 7 8 9 10 10 9 8 7 6 5 4 3 2
- E. 程序输出：1 2 3 4 5 6 7 8 9 10 9 8 7 6 5 4 3 2 1

答案：C

解释：

## 问题编号：135

当您尝试编译并运行以下代码时会发生什么，假设您输入以下序列：one two three<enter>？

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

程序将输出：

- A. one
- B. one two three
- C. 运行时异常
- D. 编译错误
- E. 结果未指定

答案：D

解释：

## 问题编号：136

当您尝试编译并运行以下代码时会发生什么？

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

- A. 程序输出：1 2 3 4 5
- B. 程序输出：1 2 4 5
- C. 程序输出：1 1 2 2 3 3 4 4 5 5
- D. 程序输出：1 1 2 2 3 3 4 4 5 5
- E. 编译错误

答案：D

解释：

## 问题编号：137

以下哪些不是 priority_queue 对象的有效实例化：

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

- A. 第 I 行
- B. 第 II 行
- C. 第 III 行
- D. 第 IV 行
- E. 第 V 行

答案：D

解释：

## 问题编号：138

当您尝试编译并运行以下代码时会发生什么？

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

- A. 程序输出：0 1 8 9
- B. 程序输出：2 3 4 5 6 7
- C. 程序输出：1 6 5 7
- D. 程序输出：3 4 9 8 0

答案：A

解释：

## 问题编号：139

当您尝试编译并运行以下代码时会发生什么，假设您输入以下序列：1 2 3 4 quit<enter>？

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

程序将输出：

- A. 1 2 3 4
- B. 1 2 3 4 quit
- C. 1
- D. 程序永远运行且无输出

答案：A

解释：

## 问题编号：140

当您尝试编译并运行以下代码时会发生什么？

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

程序输出：

- A. 20 10 18 12 4 8 14 16 6 2
- B. 2 4 6 8 10 12 14 16 18 20
- C. 4 8 12 16 20 24 28 32 36 40
- D. 编译错误

答案：D

解释：

## 问题编号：141

当您尝试编译并运行以下代码时会发生什么？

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

程序输出：

- A. 3 2 4 1 5 6 10 8 7 9
- B. 4 3 5 2 6 7 11 9 8 10
- C. 9 7 8 10 6 5 1 4 2 3
- D. 10 8 9 11 7 6 2 5 3 4
- E. 编译错误

答案：C

解释：

## 问题编号：142

当您尝试编译并运行以下代码时会发生什么？选择所有可能的答案。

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

- A. 程序将显示：11
- B. 程序无法编译
- C. 程序可编译
- D. 程序将导致运行时异常

答案：A,C

解释：

## 问题编号：143

当您尝试编译并运行以下代码时会发生什么？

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

将创建多少个类型 A 的对象：

- A. 10
- B. 20
- C. 30
- D. 40

答案：D

解释：

## 问题编号：144

当您尝试编译并运行以下代码时会发生什么？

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

程序输出：

- A. 64.21 64.21
- B. 64.21 0x64.21
- C. 0x64.21 0x64.21
- D. 100.33 100.33
- E. 编译错误

答案：D

解释：

## 问题编号：145

当您尝试编译并运行以下代码时会发生什么？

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

