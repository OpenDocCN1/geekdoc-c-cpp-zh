

return 0;
}

程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. 编译错误

答案：D

解析：

## 问题 88

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <set>
#include <iostream>
#include <algorithm>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator()(const T & val) { out << val << " "; }
};

struct Sequence {
int start;
Sequence(int start): start(start) {}
int operator()() { return start++; }
};

int main() {
vector<int> v1(10);
generate_n(v1.begin(), 10, Sequence(1));
random_shuffle(v1.rbegin(), v1.rend());
sort(v1.begin(), v1.end(), greater<int>());
for_each(v1.begin(), v1.end(), Out<int>(cout)); cout << endl;
return 0;
}
```

程序输出：

- A. 8 10 5 1 4 6 2 7 9 3
- B. 1 2 3 4 5 6 7 8 9 10
- C. 编译错误
- D. 10 9 8 7 6 5 4 3 2 1

答案：C

解析：

## 问题 89

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <map>
using namespace std;

void myfunction(pair<int, int> i) {
cout << " " << i.first;
}

int main() {
int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };

map<int, int> m;
for(int i=0; i < 10; i++) {
m[i]=t[i];
}

for_each(m.begin(), m.end(), myfunction);
return 0;
}
```

程序输出：

- A. 10 5 9 6 2 4 7 8 3 1
- B. 0 1 2 3 4 5 6 7 8 9
- C. 9 8 7 6 5 4 3 2 1 0
- D. 1 3 8 7 4 2 6 9 5 10
- E. 编译错误

答案：B

解析：

## 问题 90

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
using namespace std;
int main()
{
cout<<true<<"" <<boolalpha<<false;
return 0;
}
```

程序输出：

- A. true false
- B. 1 0
- C. 1 false
- D. true 0
- E. 编译错误

答案：C

解析：

## 问题 91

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
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<""; } };
int main() {
int t[]={8, 10, 5, 1, 4, 6, 2, 7, 9, 3};
vector<B> v1(t, t+10);
sort(v1.begin(), v1.end());
for_each(v1.begin(), v1.end(), Out<B>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. 8 10 5 1 4 6 2 7 9 3
- B. 1 2 3 4 5 6 7 8 9 10
- C. 编译错误
- D. 10 9 8 7 6 5 4 3 2 1

答案：B

解析：

## 问题 92

关于以下代码，下列哪些陈述是正确的？可多选。

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;
class F {
int val;
public:
F(int v):val(v){}

bool operator() (int v) {
if (v == val) return true;
return false;
}
};

int main() {

int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
vector<int> v1(t, t + 10);
if (find(v1.begin(), v1.end(), 6) == find(v1.begin(), v1.end(), F(6))) {
cout<<"Found!\n";
} else {
cout<<"Not found!\n";
}
return 0;
}
```

- A. 它将成功编译
- B. 它将显示 Found!
- C. 它将显示 Not found!
- D. 它将无法成功编译

答案：D

解析：

## 问题 93

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
#include <vector>
#include <iostream>
using namespace std;
int main ()
{
vector<int>v1;
deque<int>d1;
for(int i=0; i<5; i++)

{
v1.push_back(i);v1.push_front(i);
d1.push_back(i);d1.push_front(i);
}
for(int i=0; i<d1.size(); i++)
{
cout<<d1[i]<<"<"<<v1[i]<<"<";
}
cout<<endl;
return 0;
}
```

其输出将是：

- A. 4 4 3 3 2 2 1 1 0 0 0 0 1 1 2 2 3 3 4 4
- B. 运行时异常
- C. 由于第 11 行导致编译错误
- D. 由于第 12 行导致编译错误

答案：C

解析：

## 问题 94

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <deque>
#include <vector>
using namespace std;
bool identical(int a, int b) {

return b == 2*a?true:false;
}
int main() {
int t[] = {1,2,3,2,3,5,1,2,7,3,2,1,10, 4,4,5};
int u[] = {2,4,6,4,6,10,2,4,14,6,4,2,20,8,8,5};
vector<int> v1(t, t + 15);
deque<int> d1(u, u + 15);

pair<deque<int>::iterator, vector<int>::iterator> result;
result = mismatch(d1.begin(), d1.end(), v1.begin(), identical); //Line I
if (result.first == d1.end() && result.second == v1.end()) //Line II
{
cout<<"Identical\n";
} else {
cout<<"Not identical\n";
}
return 0;
}
```

程序输出：

- A. Identical
- B. Not identical
- C. 标记为 I 的行处编译错误
- D. 标记为 II 的行处编译错误

答案：B

解析：

## 问题 95

当您尝试编译并运行以下代码时会发生什么，假设您输入以下序列：true false<enter>？

```cpp
#include <iostream>

#include <string>

using namespace std;

int main ()
{

bool a,b;

cin>>boolalpha>>a>>b;

cout<<a<<b<<endl;

return 0;

}
```

程序将输出：

- A. truefalse
- B. true0;
- C. 1false
- D. 10
- E. 以上都不是

答案：D

解析：

## 问题 96

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>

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
void operator()(const T &val ) { out<<val<<""; } ;
int main() {
int t[]={8, 10, 5, 1, 4, 6, 2, 7, 9, 3};
vector<B> v1(t, t+10);
sort(v1.begin(), v1.end(), greater<B>());
for_each(v1.begin(), v1.end(), Out<B>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. 8 10 5 1 4 6 2 7 9 3
- B. 1 2 3 4 5 6 7 8 9 10
- C. 编译错误
- D. 10 9 8 7 6 5 4 3 2 1

答案：C

解析：

## 问题 97

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>

using namespace std;

template <class T>
class A {
T _v;
public:
A() {}
A(T v):_v(v){}
friend ostream & operator<<(ostream & c, const A<T> & v);
};

template <class T>
ostream & operator<<(ostream & c, const A<T> & v) {
c<<v._v;return c; }
```

```cpp
int main()
{
A<int>a(10);
cout<<a<<endl;
return 0;
}
```

- A. 程序将显示：10
- B. 程序将无法编译
- C. 程序将编译通过
- D. 程序将运行但无输出

答案：B

解析：

## 问题 98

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
operator int () const { return val;} };

template<class T>struct Out {
ostream & out;
Out(ostream & o):out(o){}
void operator() (const T & val ) { out<<val<<""; } };

int main() {
B t[]={3,2,4,1,5,6,10,8,7,9};
vector<B> v1(t, t+10);
for_each(v1.begin(), v1.end(), bind1st(plus<B>(), 1));
for_each(v1.rbegin(), v1.rend(), Out<B>(cout));cout<<endl;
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

解析：

## 问题 99

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;
class A {
int a;
public:
A(int a) : a(a) {}
```

