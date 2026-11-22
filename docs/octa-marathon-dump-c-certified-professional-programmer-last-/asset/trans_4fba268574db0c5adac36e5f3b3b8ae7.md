

- A. 程序输出 1 1 1 1 1 1 1 1 1 1 1 1
- B. 编译错误
- C. 程序输出 1 1 1 1 1 1 1 1 1 1 1 2 3 4 5
- D. 程序输出 1 2 3 4 5 0 0 0 0 0 1 2 3 4 5 0 0 0 0

答案: A

解释:

## QUESTION NO: 55

当您尝试编译并运行以下代码时会发生什么？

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

- B. 程序将显示：1
- C. 程序将无法编译
- D. 程序将编译通过
- E. 程序将导致运行时异常

答案: B

解释:

## QUESTION NO: 56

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

### 程序输出：

- A. 9 7 5 3 1 -1 -3 -5 -7 -9
- B. -1 -3 -5 -7 -9 9 7 5 3 1
- C. 1 3 5 7 9 -1 -3 -5 -7 -9
- D. 1 3 5 7 9 -1 -3 -5 -7 -9
- E. -9 -7 -5 -3 -1 1 3 5 7 9

答案: A

解释:

## QUESTION NO: 57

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

### 程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. 编译错误

答案: D

解释:

## QUESTION NO: 58

独立引入的哪些更改将允许代码编译并显示 “one” “eight” “nine” “ten”？选择所有适用项。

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

- A. operator int() const { return a;} 插入到位置 1
- B. bool operator < (const A & b) const { return a<b.a;} 插入到位置 1
- C. bool operator < (const A & b) const { return b.a<a;} 插入到位置 1
- D. struct R { bool operator ()(const A &a, const A & b) { return a.getA()<b.getA();} }; 插入到位置 2，将标记为 3 的行替换为 multimap<A, string, R> m；将标记为 4 的行替换为 multimap<A, string, R>::iterator i=m.begin();

答案: A,B,D

解释:

## QUESTION NO: 59

当您尝试编译并运行以下代码时会发生什么？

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

### 程序输出：

- A. 5
- B. 4
- C. 10
- D. 编译错误

答案: D

解释:

## QUESTION NO: 60

当您尝试编译并运行以下代码时会发生什么？选择所有适用项。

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

- A. 文件 test.out 将以写入方式打开
- B. 文件 test.out 将被截断
- C. 文件 test.out 将以读取方式打开
- D. 不会创建或打开任何文件
- E. 程序将显示序列 1 2 3 4 5 6 7 8 9 10

答案: A,B,C,E

解释:

## QUESTION NO: 61

当您尝试编译并运行以下代码时会发生什么？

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

- A. 程序将显示：Hello world!
- B. 编译错误
- C. 程序将显示：world!Hello
- D. 程序将运行但无任何输出

答案: B

解释:

## QUESTION NO: 62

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

### 程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 10 9 8 7 6 5 4 3 2 1
- C. 无输出
- D. 编译错误

答案: A

解释:

## QUESTION NO: 63

当您尝试编译并运行以下代码时会发生什么？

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

### 程序输出：

- A. 12
- B. 4
- C. 2
- D. 0
- E. 编译错误

答案: E

解释:

## QUESTION NO: 64

给定三个文件：class.h、class.cpp 和 main.cpp，包含一个小型 C++ 项目。如果您尝试编译并运行程序，以下哪些陈述为真？假设整个编译环境已正确设置。

// 文件：main.cpp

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

// 文件：class.h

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

// 文件：class.cpp

```cpp
#include "class.h"

template<typename T>
A<T>::A(T v):_v(v) {}

template<class T>
T A<T>::getV() { return _v; }
```

- A. 程序将显示：0
- B. 程序将无法编译
- C. 程序将显示不可预测的数字
- D. 程序将无法链接

答案: D

解释:

