

```cpp
int main ()
{
    float f = 10.126;
    cout.unsetf(ios::floatfield);
    cout << scientific << f << "" << setprecision(3) << f << endl;
    return 0;
}
```

显示的数字的尾数部分将是：

- A. 1.0126 1.013
- B. 1.012600 10.013
- C. 10.01260 10.013
- D. 1.012600 1.013
- E. 1.0126 1.01

答案：D

解释：

## 问题 122

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;
bool compare(int a, int b) { return a == b; }
int main () {
int t[] = {1,2,3,4,5,1,2,3,4,5};
vector<int> v (t,t+10);
vector<int>::iterator it = v.begin();
int m1[] = {1, 2, 3};

while ( (it = find_first_of (it, v.end(), m1, m1+3)) != v.end()) {
cout << *it << " " ;
}
cout << endl;
return 0;
}
```

- A. 程序输出：0 1 2 5 6 7
- B. 程序输出：0 5
- C. 程序输出：0 0
- D. 编译错误
- E. 程序将永久运行

答案：E

### 解释：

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
B operator +(const B &b) const { return B(val + b.val); } ;
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out << val << " "; } };
B Add(B a, B b) { return a+b; }
int main() {
int t[]={1,2,3,4,5,6,7,8,9,10};
vector<B> v1(t, t+10);
vector<B> v2(10);
transform(v1.begin(), v1.end(), v2.begin(), bind2nd(ptr_fun(Add),1));

for_each(v2.rbegin(), v2.rend(), Out<B>(cout));cout<<endl;
return 0;
}
```

### 程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. 编译错误

答案：D

### 解释：

## 问题 124

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
using namespace std;
class A
{
int a,b;
public:
A & operator =(const A & c) { a = c.a; return *this;}
A() :a(0),b(0) {}
void setA(int a) {this->a = a;} void setB(int b) {this->b = b;}
int getA() {return a;} int getB() {return b;}
};

int main ()
{
vector<A>v;
A a;
a.setA(10); a.setB(11);
v.push_back(a);
A b = v.front(); v.pop_back();
cout << b.getB() << " " << b.getA() << endl;
return 0;
}
```

- A. 程序输出 11 10
- B. 编译错误
- C. 程序输出 0 10
- D. 程序输出 10 0
- E. 程序输出 11 0

答案：A

解释：

## 问题 125

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main ()
{


float f = 10.126;
cout << f << "" << setprecision(2) << f << endl;
return 0;
}
```

程序输出：

- A. 10.126 10
- B. 10.126 10.12
- C. 编译错误
- D. 10.126 10.13

答案：A

解释：

## 问题 126

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
using namespace std;

template<int>
void g(int a)
{
cout << a + 1 << endl;
}

template<class A>
void g(A a)
{

cout << a + 1 << endl;
}

int main()
{

int a = 1;

g(a);
return 0;

}
```

- A. 程序显示：1
- B. 程序显示：2
- C. 编译错误
- D. 运行时异常

答案：B

解释：

## 问题 127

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
- B. 程序无法编译
- C. 程序将显示：Hello
- D. 程序将运行但无任何输出

答案：A

解释：

## 问题 128

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

void myfunction(int i) {
cout << " " << i;
}

int main() {
int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
vector<int> v1(t, t + 10);
copy_backward(t, t+10, v1.rend());
for_each(v1.begin(), v1.end(), myfunction);
return 0;
}
```

程序输出：

- A. 10 5 9 6 2 4 7 8 3 1
- B. 1 3 8 7 4 2 6 9 5 10 10 5 9 6 2 4 7 8 3 1
- C. 1 3 8 7 4 2 6 9 5 10
- D. 运行时异常/段错误
- E. 编译错误

答案：C

### 解释：

## 问题 129

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
class B { int val;
public:
B(int v):val(v){}
int getV() const {return val;} bool operator < (const B & v) const { return val<v.val;} };
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
template<class T>struct Out {
ostream & out;
Out(ostream & o):out(o){}
void operator() (const T & val ) { out<<val<<" "; } };

int main() {
B t1[]={3,2,4,1,5};
B t2[]={6,10,8,7,9};
vector<B> v1(10,0);
sort(t1, t1+5); sort(t2, t2+5);
copy(t1,t1+5,v1.begin());
copy(t2,t2+5,v1.begin()+5);
inplace_merge(v1.begin(), v1.begin()+5,v1.end());
for_each(v1.begin(), v1.end(), Out<B>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. 1 2 3 4 5 6 10 8 7 9
- B. 3 2 4 1 5 6 7 8 9 10
- C. 3 2 4 1 5 6 10 8 7 9
- D. 1 2 3 4 5 6 7 8 9 10
- E. 编译错误

答案：D

解释：

## 问题 130

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <set>
#include <vector>
using namespace std;
int main(){
int myints[] = { 3, 4, 2, 1, 6, 5, 7, 9, 8, 0 };
set<int>s(myints, myints+10);
multiset<int> s1(s.begin(),s.end());
s1.insert(s.begin(),s.end());
s1.erase(s1.lower_bound(2),s1.upper_bound(7));
for(multiset<int>::iterator i=s1.begin();i!= s1.end(); i++) {
cout<<*i<<" ";
}
return 0;
}
```

输出将是：

- A. 0 0 1 1 8 8 9 9
- B. 0 1 8 9
- C. 2 3 4 5 6 7
- D. 3 4 9 8 0
- E. 3 3 4 4 9 9 8 8 0 0

答案：A

解释：

## 问题 131

当您尝试编译并运行以下代码时会发生什么？

```cpp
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

- A. 输出为 10 10 10 10 12 12 12 20 20
- B. reserve 和 resize 的含义完全相同
- C. 存在编译错误
- D. capacity 始终小于 size

答案：C

解释：

## 问题 132

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <deque>
#include <list>
#include <stack>
#include <vector>
using namespace std;
int main()
{
deque<int> mydeck;list<int> mylist; vector<int> myvector;
stack<int> first;
stack<int> second(mydeck);
stack<int> third(second);
stack<int, list<int> > fourth(mylist);
fourth.push(10);fourth.push(11);fourth.push(12);
stack<int, vector<int> > fifth(myvector);
fifth.push(10);fifth.push(11);fifth.push(12);
while(!fifth.empty())
{
cout<<fifth.top()<<" ";
fifth.pop();
}
while (!fourth.empty())
{
    cout << fourth.front() << " ";
    fourth.pop();
}
return 0;
}
```

- A. 程序输出：12 11 10 12 11 10
- B. 编译错误
- C. 程序输出：10 11 12 10 11 12
- D. 运行时异常

答案：B

解释：

## 问题 133

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
class B { int val;
public:
B(int v=0):val(v){}
int getV() const {return val;}
operator int () const { return val;} };
```

