

```cpp
cin>>i;
l.push_back(i);
}
for_each(l.begin(), l.end(), Out<int>(cout));
return 0;
}
```

### 程序将输出：

- A. 1 2 3
- B. 1 2 3 end
- C. 1
- D. 编译错误
- E. 程序无输出地永久运行

### 答案：E

### 解释：

## 问题 22

当你尝试编译并运行以下代码时会发生什么？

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
```

```cpp
int main(){

vector<int>v;
multiset<int> s;
for(int i=10; i>0; i--) {
v.push_back(i); s.push_back(i);
}
print(v.begin(), v.end()); print(s.begin(), s.end());cout<<endl;
return 0;
}
```

### 程序输出：

- A. 程序输出：10 9 8 7 6 5 4 3 2 1 1 2 3 4 5 6 7 8 9 10
- B. 程序输出：10 9 8 7 6 5 4 3 2 1 10 9 8 7 6 5 4 3 2 1
- C. 程序输出：10 9 8 7 6 5 4 3 2 1 和范围 1 到 10 的不可预测数字序列
- D. 编译错误

### 答案：D

### 解释：

## 问题 23

当你尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <map>
using namespace std;
```

```cpp
int main() {
int t[] = { 1, 1, 2, 2, 3, 3, 4, 4, 5, 5 };
string s[] = { "one", "one", "two", "two", "three", "three", "four", "four", "five", "five"};
map<int, string> m;
for (int i = 0; i < 10; i++) {
m.push_back(pair<int, string>(t[i], s[i]));
}
```

```cpp
for (map<int, string>::iterator i = m.begin(); i != m.end(); i++) {
cout << i->first << " " ;
}
return 0;
}
```

- A. 程序输出：1 2 3 4 5
- B. 编译错误
- C. 程序输出：1 1 2 2 3 3 4 4 5 5
- D. 程序输出：one two three four five
- E. 程序输出：one one two two three three four four five five

### 答案：B

### 解释：

## 问题 24

当你尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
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
deque<B>::iterator it = upper_bound(d1.begin(), d1.end(), B(4), greater<B>());
for_each(it, d1.end(), Out<B>(cout)); cout<<endl;
return 0;
}
```

### 程序输出：

- A. 5 6 7 8 9 10
- B. 4 5 6 7 8 9 10
- C. 编译错误
- D. 1 2 3 4 5
- E. 1 2 3 4

### 答案：C

### 解释：

## 问题 25

哪些栈初始化（行号）是正确的？选择所有适用项。

```cpp
#include <iostream>
#include <deque>
#include <list>
#include <stack>
#include <vector>

using namespace std;

int main()
{
deque<int> mydeck;
list<int> mylist;
vector<int> myvector;
stack<int> first;// Line I
stack<int> second(mydeck);// Line II
stack<int> third(second);// Line III
stack<int, list<int> > fourth(mylist);// Line IV
stack<int, vector<int> > fifth(myvector);// Line V
return 0;
}
```

- A. 行 I
- B. 行 II
- C. 行 III
- D. 行 IV
- E. 行 V

### 答案：A,B,C,D,E

### 解释：

## 问题 26

当你尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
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
void operator()(const T & val ) { out<<val<<" "; } };
int main() {
int t[]={8, 10, 5, 1, 4, 6, 2, 7, 9, 3};
deque<B> d1(t, t+10);
sort(d1.begin(), d1.end());
deque<B>::iterator it = upper_bound(d1.begin(), d1.end(), B(4));
for_each(it, d1.end(), Out<B>(cout)); cout<<endl;
return 0;
}
```

### 程序输出：

- A. 5 6 7 8 9 10
- B. 4 5 6 7 8 9 10
- C. 6 7 8 9 10
- D. 1 2 3 4 5
- E. 1 2 3 4

### 答案：A

### 解释：

## 问题 27

当你尝试编译并运行以下代码时会发生什么？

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
void operator() (const T & val ) { out<<val<<","; } };
```

```cpp
int main() {
B t1[]={3,2,4,1,5};
B t2[]={5,6,8,2,1};
vector<B> v1(10,0);
sort(t1, t1+5);
sort(t2, t2+5);
set_symmetric_difference(t2,t2+5,t1,t1+5,v1.begin());
for_each(v1.begin(), v1.end(), Out<B>(cout));cout<<endl;
return 0;
}
```

### 程序输出：

- A. 6 8 3 4 0 0 0 0 0 0
- B. 3 4 0 0 0 0 0 0 0 0
- C. 6 8 0 0 0 0 0 0 0 0
- D. 编译错误
- E. 3 4 6 8 0 0 0 0 0 0

### 答案：E

### 解释：

## 问题 28

当你尝试编译并运行以下代码时会发生什么？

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
```

```cpp
int main() {
int t[]={3,2,4,1,5,6,10,8,7,9};
vector<int> v1(t, t+10);
for_each(v1.begin(), v1.end(), bind2nd(plus<int>(), 1));
for_each(v1.rbegin(), v1.rend(), Out<int>(cout));cout<<endl;
return 0;
}
```

### 程序输出：

- A. 3 2 4 1 5 6 10 8 7 9
- B. 4 3 5 2 6 7 11 9 8 10
- C. 9 7 8 10 6 5 1 4 2 3
- D. 10 8 9 11 7 6 2 5 3 4
- E. 编译错误

### 答案：C

### 解释：

## 问题 29

当你尝试编译并运行以下代码时会发生什么？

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
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<" "; } };
```

```cpp
struct Add {
B operator()(B & a, B & b) { return a+b; }
};
```

```cpp
int main() {
int t[]={1,2,3,4,5,6,7,8,9,10};
vector<B> v1(t, t+10);
vector<B> v2(10);
transform(v1.begin(), v1.end(), v2.begin(), bind1st(1,Add()));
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

### 答案：E

### 解释：

## 问题 30

当你尝试编译并运行以下代码时会发生什么？

```cpp
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

int main () {
int t[] = {1,2,3,2,3,5,1,2,7,3,2,1,10, 4,4,5};

vector<int> v(t,t+15);
int number = count(v.begin(), v.end(), 2);
cout << number<<endl;
return 0;
}
```

### 程序输出：

- A. 4
- B. 3
- C. 2
- D. 0
- E. 编译错误

### 答案：A

### 解释：

## 问题 31

当你尝试编译并运行以下代码时会发生什么？

```cpp
#include <deque>
#include <iostream>
#include <algorithm>
#include <set>
using namespace std;
template<class T>struct Out {
ostream & out;
Out(ostream & o): out(o){}
void operator() (const T & val ) { out<<val<<","; }
};
```

```cpp
bool Compare(char a, char b) { return tolower(a) < tolower(b); }
int main() {
char s[]={"qwerty"};
char t1[]={"ert"};
char t2[]={"ERT"};
sort(s, s+6);
cout<<includes(s,s+6, t1,t1+3, Compare)<<" "<<includes(s,s+6, t2,t2+3, Compare)
<<endl;
return 0;
}
```

### 程序输出：

- A. 0 0
- B. 0 1
- C. 1 0
- D. 1 1

### 答案：D

### 解释：

## 问题 32

当你尝试编译并运行以下代码时会发生什么？

```cpp
#include <vector>
```

