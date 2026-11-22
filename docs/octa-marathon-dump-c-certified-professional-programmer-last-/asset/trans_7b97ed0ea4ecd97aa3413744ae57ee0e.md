
## 奥克塔马拉松
## 押题: C++
## 认证
## 专业
## 程序员
## 临考指南
## LMG

![](img/c29ca0d812816c404441ad99c4f4d88a_0_0.png)

## 奥克塔马拉松押题:
### C++ 认证专业程序员

Copyright © 2015 by LMG

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式（包括影印、录制或其他电子或机械方法）复制、分发或传播本出版物的任何部分，但版权法允许的书评中的简短引用以及某些其他非商业用途除外。

## 免责声明:

本文档中的示例问题仅用于学术练习而整理，与实际考试题目无任何关联。任何相似之处均属巧合。版权完全归作者所有。作者并未

C++ 认证专业程序员

Exam Code: C++ Institute CPP

主题 1, 卷 A

### 问题 1

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <set>
#include <vector>
using namespace std;
int main(){
int t[] = { 3, 4, 2, 1, 6, 5, 7, 9, 8, 0 };
vector<int>v(t, t+10);
multiset<int> s1(v.begin(),v.end());
s1.insert(v.begin(),v.end());
pair<multiset<int>::iterator,multiset<int>::iterator> range;
range = s1.equal_range(6);
while (range.first != range.second) {
cout<<"*"<<range.first<<" "; range.first++;
}
return 0;
}
```

- A. 程序输出: 6 6
- B. 程序输出: 5 7
- C. 程序输出: 5 5 6 6 7 7
- D. 程序输出: 5 5 7 7
- E. 程序输出: 1 1 6 6 5 5

答案: A

解释:

### 问题 2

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
out<<val<<" ";
}
};
struct Sequence {
int start;
Sequence(int start):start(start){}
int operator()() {
return start++ ; }};
int main() {
vector<int> v1(10);
generate(v1.rbegin(), v1.rend(), Sequence(1));
rotate(v1.begin(), v1.begin() + 1, v1.end() );
for_each(v1.begin(), v1.end(), Out<int>(cout));cout<<endl;
return 0;
}
```

程序输出:

- A. 1 2 3 4 5 6 7 8 9 10
- B. 10 9 8 7 6 5 4 3 2 1
- C. 9 8 7 6 5 4 3 2 1 10
- D. 1 10 9 8 7 6 5 4 3 2

答案: C

解释:

### 问题 3

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <fstream>
#include <string>
#include <list>
#include <algorithm>
#include <iomanip>
using namespace std;
class B { int val;
public:
B(int v=0):val(v){}
int getV() const {return val;}
operator int() const { return val; };};
template<class T>struct Out {
ostream & out;
Out(ostream & o):out(o){}
void operator()( const T & val ) {out<<setw(3)<<hex<<val; } ;
```

```cpp
int main ( ) {
int t[] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
fstream f("test.out", ios::trunc|ios::out);
list<B> l(t, t+10);
for_each(l.begin(), l.end(), Out<B>(f));
f.close();
f.open("test.out");
for( ; f.good() ; ) {
B i;
f>>i;
cout<<i<<"" ;
}
f.close();
return 0;
}
```

- A. 文件 test.out 将以写入方式打开
- B. 文件 test.out 将被截断
- C. 文件 test.out 将以读取方式打开
- D. 编译错误
- E. 程序将显示序列 1 2 3 4 5 6 7 8 9 10

答案: D

解释:

### 问题 4

当您尝试编译并运行以下代码时会发生什么，假设您输入以下序列: one two three<enter>？

```cpp
#include <iostream>


#include <string>

using namespace std;

int main ()

{

string a;

cin>>a;


cout<<a<<endl;
```

```cpp
return 0;
}
```

程序将输出:

- A. one
- B. one two three
- C. 运行时异常
- D. 编译错误
- E. 结果未指定

答案: A

解释:

### 问题 5

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>

#include <map>

#include <vector>

#include <sstream>

#include <string>

using namespace std;
```

```cpp
int main() {
int t[] = { 3, 4, 2, 1, 0, 3, 4, 1, 2, 0 };
vector<int> v(t, t + 10);
multimap<int, string> m;
for (vector<int>::iterator i = v.begin(); i != v.end(); i++) {
stringstream s; s << *i << *i;
m.insert(pair<int, string>(*i, s.str()));
}
pair<multimap<int, string>::iterator, multimap<int, string>::iterator> range;
range = m.equal_range(2);
for (multimap<int, string>::iterator i = range.first; i != range.second; i++) {
cout << i->first << " " ;
}
return 0;
}
```

输出将是:

- A. 2 2
- B. 1 2
- C. 1 3
- D. 2
- E. 0 2

答案: A

解释:

### 问题 6

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
class B { int val;
public:
B(int v):val(v){}
int getV() const {return val;} bool operator < (const B & v) const { return val>v.val; } };
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<", "; }; };
int main() {
B t1[]={3,2,4,1,5};
B t2[]={5,6,8,2,1};
vector<B> v1(10,0);
sort(t1, t1+5);
sort(t2, t2+5);
set_intersection(t1,t1+5,t2,t2+5,v1.begin());
for_each(v1.begin(), v1.end(), Out<B>(cout));cout<<endl;
return 0;
}
}
```

程序输出:

- A. 编译错误
- B. 1 2 3 4 5 6 8 0 0 0
- C. 1 2 3 4 5 6 8 2 1 0
- D. 5 2 1 0 0 0 0 0 0 0
- E. 1 2 5 0 0 0 0 0 0 0

答案: D

解释:

### 问题 7

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <list>
#include <vector>
#include <iostream>
using namespace std;
int main ()
{
int t[] = {1, 2, 3 ,4 ,5};
vector<int>v1(t, t+5);
list<int>l1;
l1.assign(v1.end(), v1.begin());
for(int i=0; i<l1.size(); i++)
{
    cout<<l1.at(i)<< " ";
}
cout<<endl;
return 0;
}
```

- A. 程序显示 5 4 3 2 1
- B. 程序显示 1 2 3 4 5
- C. 编译错误
- D. 段错误运行时异常

答案: C

解释:

### 问题 8

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;
class B { int val;
public:
B(int v):val(v){}
int getV() const {return val;} bool operator < (const B & v) const { return val<v.val; } ;
ostream & operator <<(ostream & out, const B & v) { out<<v.getV(); return out;}

template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<", "; }; };

int main() {
B t1[]={3,2,4,1,5};
B t2[]={6,10,8,7,9};

vector<B> v1(10);
sort(t1, t1+5);
sort(t2, t2+5);
merge(t1,t1+5,t2,t2+5,v1.begin());
for_each(v1.begin(), v1.end(), Out<B>(cout));cout<<endl;
return 0;
}
```

程序输出:

- A. 1 2 3 4 5 6 10 8 7 9
- B. 3 2 4 1 5 6 7 8 9 10
- C. 3 2 4 1 5 6 10 8 7 9
- D. 1 2 3 4 5 6 7 8 9 10
- E. 编译错误

答案: E

解释:

### 问题 9

关于以下代码，哪句话是正确的？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;
class A {
int a;
public:
A(int a) : a(a) {}
int getA() const { return a; }

void setA(int a) { this->a = a; }
/* Insert Code Here */
};
```

```cpp
struct add10 { void operator()(A &a) { a.setA(a.getA() + 10); } };
```

```cpp
int main() {
int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
vector<A> v1(t, t + 10);
for_each(v1.begin(), v1.end(), add10());
vector<A>::iterator it = find(v1.begin(), v1.end(), A(7));
cout << it->getA() << endl;
return 0;
}
```

- A. 它将编译并打印 7
- B. 它不会编译
- C. 它将编译但程序结果不可预测
- D. 添加代码:
  bool operator !=(const A &b) const {
  if (this->a != b.a) { return true; } return false; }
  在位置 1 将允许程序编译

答案: B

解释:

### 问题 10

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>

