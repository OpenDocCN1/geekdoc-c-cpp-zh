

```cpp
if (a > 5) return true;

return false;
}
};
int main() {
int t[] = {1,2,3,2,3,5,1,2,7,3,2,1,10, 4,4,5};
vector<int> v(t, t+15);
```

```cpp
int number = count(v.begin(), v.end(), Compare());
cout << number << endl;
return 0;
}
```

程序输出：

- A. 4
- B. 3
- C. 2
- D. 0
- E. 编译错误
- 答案：E
- 解释：

## 问题编号：110

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
#include <set>
#include <iostream>
#include <algorithm>
using namespace std;
class B { int val;
public:
B(int v) : val(v) {}
int getV() const { return val; } bool operator < (const B & v) const { return val < v.val; } };
ostream & operator <<(ostream & out, const B & v) { out << v.getV(); return out; }
template<class T> struct Out {
ostream & out;
Out(ostream & o) : out(o) {}
void operator() (const T & val ) { out << val << " "; } };
int main() {
int t[] = {8, 10, 5, 1, 4, 6, 2, 7, 9, 3};
deque<B> d1(t, t+10);
sort(d1.begin(), d1.end());
set<B> s1(t, t+10);
cout << binary_search(s1.begin(), s1.end(), 4) << " " << binary_search(d1.begin(), d1.end(), 4) << endl;
return 0;
}
```

程序输出：

- A. 1 0
- B. 1 1
- C. true true
- D. false false
- E. 编译错误
- 答案：E
- 解释：

## 主题 2，卷 B

### 问题编号：111

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
using namespace std;
class A
{
int a,b;
public:
A(const A & c) { a = c.a; }
A():a(0),b(0){}
void setA(int a) {this->a = a;} void setB(int b) {this->b = b;}
int getA() {return a;} int getB() {return b;}
};
```

```cpp
int main ()
{
vector<A> v;
A a;
a.setA(10); a.setB(11);
v.push_back(a);
cout << v[0].getB() << " " << v[0].getA() << endl;

return 0;
}
```

- A. 程序输出 10 11
- B. 结果不可预测
- C. 程序输出 10 0
- D. 程序输出 11 0
- E. 编译错误
- 答案：B
- 解释：

### 问题编号：112

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
```

```cpp
#include <iostream>
#include <algorithm>
using namespace std;
class B { int val;
public:
B(int v = 0) : val(v) {}
int getV() const { return val; }
operator int () const { return val; } };

template<class T> struct Out {
ostream & out;
Out(ostream & o) : out(o) {}
void operator() (const T & val ) { out << val << " "; } };

struct Add {
B operator()(B & a, B & b) { return a + b; }};
int main() {
int t[] = {1,2,3,4,5,6,7,8,9,10};
vector<B> v1(t, t+10);
vector<B> v2(10);
transform(v1.begin(), v1.end(), v2.begin(), bind1st(Add(), 1));
for_each(v2.rbegin(), v2.rend(), Out<B>(cout)); cout << endl;
return 0;
}
```

程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. 编译错误
- 答案：E
- 解释：

### 问题编号：113

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
template<class T> struct Out {
ostream & out;
```

```cpp
Out(ostream & o) : out(o) {}
void operator()(const T & val ) { out << val << " "; } };
```

```cpp
int main() {
int t1[] = {3,2,4,1,5};
int t2[] = {5,6,8,2,1};
vector<int> v1(10);
sort(t1, t1+5);
sort(t2, t2+5);
set_symmetric_difference(t1, t1+5, t2, t2+5, v1.begin());
for_each(v1.begin(), v1.end(), Out<int>(cout)); cout << endl;
return 0;
}
```

程序输出：

- A. 6 8 3 4 0 0 0 0 0 0
- B. 3 4 0 0 0 0 0 0 0 0
- C. 6 8 0 0 0 0 0 0 0 0
- D. 编译错误
- E. 3 4 6 8 0 0 0 0 0 0
- 答案：E
- 解释：

### 问题编号：114

假设程序执行前文件 test.out 不存在，当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <fstream>
```

```cpp
#include <string>
#include <list>
#include <algorithm>
using namespace std;
```

```cpp
template<class T> struct Out {
ostream & out;
Out(ostream & o) : out(o) {}
void operator() (const T & val ) { out << val << " "; } };
```

```cpp
int main (){
int t[] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
fstream f("test.out");
list<int> l(t, t + 10);
for_each(l.begin(), l.end(), Out<int>(f));
f.close();
return 0;
}
```

- A. 将创建并以写入方式打开文件 test.out
- B. 将创建并以读取方式打开文件 test.out
- C. 不会创建或打开任何文件
- D. 文件 test.out 将包含序列 1 2 3 4 5 6 7 8 9 10
- E. 编译错误

答案：C
解释：

### 问题编号：115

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
int getA() const { return a; } void setA(int a) { this->a = a; }
bool operator==(const A & b) const { return a == b.a; }
};
bool compare(const A & a, const A & b) { return a == b; }
int main () {
int t[] = {1,2,3,3,5,1,2,4,4,5};
vector<A> v(t, t+10);
vector<A>::iterator it = v.begin();

while ( (it = adjacent_find (it, v.end(), compare)) != v.end()) {
cout << *it << "" ; it++;
```

```cpp
}
cout << endl;
return 0;
}
```

- A. 程序输出：2 3
- B. 程序输出：2 7
- C. 程序输出：3 8
- D. 编译错误
- E. 程序将永久运行

答案：B
解释：

### 问题编号：116

以下代码的哪些行包含对队列对象的正确实例化？

```cpp
#include <iostream>
#include <deque>
#include <list>
#include <queue>
#include <vector>
using namespace std;

int main()
{
deque<int> mydeck;
list<int> mylist;
vector<int> myvector;
queue<int> first; // line I
queue<int> second(mydeck); // line II
queue<int> third(second); // line III
queue<int> fourth(mylist); // line IV
queue<int> fifth(myvector); // line V
return 0;
}
```

- A. 行 I
- B. 行 II
- C. 行 III
- D. 行 IV
- E. 行 V

答案：A,B,C
解释：

### 问题编号：117

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;

void print(int v) {
cout << v << " ";
}

struct Sequence {
int start;
Sequence(int start) : start(start) {}
int operator()() {

return start++;
}
};

int main() {
vector<int> v1(10);
generate_n(v1.begin(), 10, Sequence(1));
```

```cpp
for_each(v1.begin(), v1.end(), print);
cout << endl;
return 0;
}
```

程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 0 0 0 0 0 0 0 0 0 0
- C. 编译错误
- D. 无输出

答案：A
解释：

### 问题编号：118

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
using namespace std;

class C {

public:
int _c;
C() : _c(0) {}
C(int c) { _c = c; }
C operator+=(C & b) {
C tmp;
tmp._c = _c + b._c;
return tmp;
}
```

```cpp
}
};
```

```cpp
template <class T>
class A {
T _v;
public:
A() {}
A(T v) : _v(v) {}
T getV() { return _v; }
void add(T & a) { _v += a; }
};
```

```cpp
int main()
{
A<int> b(2);
A<C> a (5);
C c;
a.add(c);
cout << a.getV() << endl;
return 0;
}
```

- A. 程序将显示：2
- B. 程序无法编译
- C. 程序将编译
- D. 程序将导致运行时异常

答案：B
解释：

### 问题编号：119

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
int main ()
{
std::vector<int> v1;
for (int i = 0; i < 10; i++) { v1.push_back(i); }
v1.resize(4);
std::vector<int>::iterator it = v1.end();
v1.insert(v1.end(), 1, 4);
for (int i = 0 ; i <= v1.size(); i++) { std::cout << v1.at(i) + v1[i] << "" ; } std::cout << std::endl;
return 0;
}
```

- A. 编译错误
- B. 程序输出 0 1 2 3 4
- C. 程序输出 0 2 4 8 6 和异常
- D. 程序输出 0 2 4 6 8
- E. 程序输出 0 2 4 8 6

答案：C
解释：

### 问题编号：120

可以使用哪些关键字来定义模板类型参数？选择所有可能的答案：

- A. class
- B. typedef
- C. typename
- D. static
- E. volatile

答案：A,C
解释：

### 问题编号：121

```cpp
#include <iostream>
#include <iomanip>
using namespace std;
```

