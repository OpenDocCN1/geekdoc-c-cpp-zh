

deque<int>::iterator it2 = d1.begin();
d1.erase(it2 + 5);
it2 = d1.begin();
cout << *(it2 + 5) << " ";
v1.erase(it1 + 5);
it1 = v1.begin();
cout << *(it1 + 5) << endl;
}

- A. 程序输出：7 7
- B. 程序输出：6 6
- C. 编译错误
- D. 结果不可预测

答案：A

### 解释：

## 问题编号：198

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <set>
#include <vector>
using namespace std;

template<class T> void print(T start, T end) {
while (start != end) {
std::cout << *start << " "; start++;
}
}

int main(){
vector<int>v;
set<int> s;
for(int i=10; i>0; i--) {
v.push_back(i);
s.push_back(i);
}
print(v.begin(), v.end()); print(s.begin(), s.end());cout<<endl;
return 0;
}
```

输出将为：

- A. 10 9 8 7 6 5 4 3 2 1 1 2 3 4 5 6 7 8 9 10
- B. 10 9 8 7 6 5 4 3 2 1 10 9 8 7 6 5 4 3 2 1
- C. 10 9 8 7 6 5 4 3 2 1 和 1 到 10 范围内的不可预测数字序列
- D. 编译错误

答案：D

### 解释：

## 问题编号：199

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <set>
using namespace std;

void myfunction(int i) {
cout << " " << i;
}
int main() {
int t[] = { 1, 5, 2, 5, 2, 4, 4, 3, 3, 1 };
vector<int> v1(t, t+10);
set<int> s1(t, t+10);
replace(v1.begin(), v1.end(), 1, 10);
replace(s1.begin(), s1.end(), 1, 10);
for_each(v1.begin(), v1.end(), myfunction);
return 0;
}
```

程序输出：

- A. 10 5 2 5 2 4 4 3 3 1
- B. 1 10 2 5 2 4 4 3 3 10
- C. 编译错误
- D. 10 5 2 5 2 4 4 3 3 10

答案：C

### 解释：

## 问题编号：200

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>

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
}
};
int main() {
int t[]={1,2,3,4,5,6,7,8,9,10};
deque<int> d1(t, t+10);
deque<int> d2(10);
transform(d1.begin(), d1.end(), d2.begin(), bind2nd(Add(), 1));
for_each(d2.rbegin(), d2.rend(), Out<int>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. 1 2 3 4 5 6 7 8 9 10
- B. 2 3 4 5 6 7 8 9 10 11
- C. 10 9 8 7 6 5 4 3 2 1
- D. 11 10 9 8 7 6 5 4 3 2
- E. 编译错误

答案：D

### 解释：

## 问题编号：201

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
int operator()() { return 10*(1+(start++ %3)); }
};

int main() {
vector<int> v1(10);
generate(v1.begin(), v1.end(), Sequence(1));
unique(v1.begin(), v1.end());

for_each(v1.begin(), v1.end(), Out<int>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. 20 30 10 20 30 10 20 30 10 20
- B. 20 30 10
- C. 30 10 20
- D. 编译错误

答案：A

### 解释：

## 问题编号：202

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
#include <iostream>
#include <algorithm>
#include <string>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o):out(o){}
void operator() (const T & val ) { out<<val<<" "; } };

int main() {
string t[]={"aaa","Aaa","aAa","aaA","bbb","Bbb","bBb","bbB"};
vector<string> v1(t, t+8);
sort(v1.begin(), v1.end());

for_each(v1.begin(), v1.end(), Out<string>(cout));cout<<endl;
return 0;
}
```

程序输出：

- A. Aaa Bbb aAa aaA aaa bBb bbB bbb
- B. Aaa aAa Bbb aaA aaa bBb bbB bbb
- C. bBb bbB bbb Aaa aAa Bbb aaA aaa
- D. Aaa aaA bBb bbB bbb Bbb aaA aaa
- E. 编译错误

答案：A

### 解释：

## 问题编号：203

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <set>
using namespace std;

int main() {
int t[] = {1,2,3,2,3,5,1,2,7,3,2,1,10, 4,4,5};
vector<int> v1(t, t + 15);
set<int> s1(t, t + 15);

pair<set<int>::iterator, vector<int>::iterator > resultSet = equal(s1.begin(), s1.end()),
v1.begin());
cout<<*resultSet.first<< " "<<*resultSet.second<<endl;

return 0;
}
```

程序输出：

- A. 2 4
- B. 4 2
- C. 0 5
- D. 编译错误

答案：D

### 解释：

## 问题编号：204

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
bool operator==(A & b) { return a == b.a; }
};
struct Compare{
bool operator()(const A & a, const A & b) {return a.getA()==b.getA();};
};

int main () {
int t[] = {1,2,3,4,5,1,2,3,4,5};
vector<A> v(t,t+10);
vector<A>::iterator it;
A m1[] = {A(1), A(2), A(3)};
it = find_end(v.begin(), v.end(), m1, m1+3, Compare());
cout << "Found at position: " << it - v.begin() << endl;
return 0;
}
```

- A. 程序输出：在位置 5 处找到
- B. 程序输出：在位置 0 处找到
- C. 程序输出：在位置 7 处找到
- D. 编译错误
- E. 程序输出：在位置 10 处找到

答案：A

### 解释：

## 问题编号：205

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <set>
#include <deque>
using namespace std;

void myfunction(int i) {
cout << " " << i;
}
int add (int a, int b) { return a+b; }

int main() {
int t[] = { 10, 5, 9, 6, 2, 4, 7, 8, 3, 1 };
vector<int> v1(t, t+10);
set<int> s1(t, t+10);
deque<int> d1;
d1.resize(s1.size());
transform(s1.begin(), s1.end(), v1.begin(), d1.begin(), add);

for_each(d1.begin(), d1.end(), myfunction);
return 0;
}
```

程序输出：

- A. 0 0 0 0 0 0 0 0 0
- B. 11 7 12 10 7 10 14 16 12 11
- C. 编译错误
- D. 运行时异常
- E. 20 10 18 12 4 8 14 16 6 2

答案：B

### 解释：

## 问题编号：206

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
#include <iostream>
#include <algorithm>
#include <set>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator()( const T & val ) { out<<val<<" "; }
};
int main() {
char s[] = "qwerty";
char t1[] = "ert";
char t2[] = "ERT";
sort(s, s+6);
cout<<includes(s,s+6, t1,t1+3)<<" "<<includes(s,s+6, t2,t2+3)<<endl;
return 0;
}
```

程序输出：

- A. 0 0
- B. 0 1
- C. 1 0
- D. 1 1

答案：C

### 解释：

## 问题编号：207

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <deque>
using namespace std;
class A {
int a;
public:
A(int a) : a(a) {}
int getA() const { return a; } void setA(int a) { this->a = a; }
};
struct Even {
bool operator ()(const A &a, const A &b) {
return (a.getA() % 2)==b.getA() % 2;
}
};
int main () {
int t[] = {1,2,3,2,3,5,1,2,7,3,2,1,10, 4,4,5};
deque<int> d (t,t+15);
deque<int>::iterator it = search_n(d.begin(), d.end(), 3, 2, Even());
cout<< it - d.begin()<<endl;

return 0;
}
```

程序输出：

- A. 编译错误
- B. 12
- C. 3
- D. 1
- E. 15

答案：B

### 解释：

## 问题编号：208

当您尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <map>
#include <vector>
#include <sstream>
#include <string>
using namespace std;
int main() {
int t[] = { 3, 4, 2, 1, 6, 5, 7, 9, 8, 0 };
```

