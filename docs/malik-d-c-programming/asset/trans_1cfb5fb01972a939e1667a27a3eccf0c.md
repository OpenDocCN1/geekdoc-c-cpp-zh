

- 8. 以下 C++ 代码的输出是什么？(7, 8)

```cpp
list<int> intList;
int i;
for (i = 0; i < 5; i++)
    intList.push_back(i * (i + 1));
for (auto p : intList)
    cout << p << " ";
cout << endl;
```

- 9. 以下 C++ 代码的输出是什么？(7, 8)

```cpp
list<int> intList(5);
int x = 0;
for (auto &p : intList)
{
    if (x % 2 == 0)
        p = x * (x + 2);
    else
        p = (x - 1) * (x + 3);
    x++;
}
for (auto p : intList)
    cout << p << " ";
cout << endl;
```

- 10. 假设 intList 是一个 list 容器，且：(8)

intList = { 7, 12, 12, 7, 38, 27, 12, 38, 38, 70, 45 }

显示执行以下语句后的 intList：

intList.unique();

- 11. 假设 intList1、intList2 和 intList3 是 list 容器，且：(8)

intList1 = { 13, 15, 16, 18, 90, 30, 11, 88, 26 }
intList2 = { 7, 8, 19, 90, 15 }
intList3 = { 12, 12, 14, 20, 20, 13, 13, 13 }

  - a. 显示执行以下语句后的 intList1：

intList1.splice(intList1.begin(), intList2);

  - b. 显示执行以下语句后的 intList1。（注意此部分与部分 a 独立。）

intList1.splice(intList1.begin(), intList3);
intList1.unique();

- 12. 什么是谓词？(13)

- 13. back_inserter 和 front_inserter 有什么区别？(14)

- 14. 假设你有以下语句：
```cpp
int numList[] = { 7, 6, 9, 1, 2, 3, 4 };
vector<int> intVec;
list<int> intList;
```

  - a. 执行以下语句后 intVec 的内容是什么？(14)
```cpp
copy(numList, numList + 7, back_inserter(intVec));
```

  - b. 执行以下语句后 intList 的内容是什么？(14)
```cpp
copy(numList, numList + 7, front_inserter(intList));
```

- 15. 假设你有以下语句：
```cpp
vector<int> vec;
vector<int>::iterator intItr;
```
假设 vec = {10, 9, 8, 7, 6, 5, 5, 8, 2} 。以下语句的输出是什么？(15)
```cpp
intItr = adjacent_find(vec.begin(), vec.end(), less_equal<int>());
cout << *intItr << endl;
```

- 16. 假设你有以下语句：
```cpp
char list[10] = { 'A', 'B', 'C', 'D', 'E', 'F', '*', '%', '$', 'g' };
ostream_iterator<char> screen(cout, " ");
vector<char> charVec( list, list + 10 );
swap_ranges(charVec.begin(), charVec.begin() + 3,
          charVec.begin() + 6);
```
以下语句的输出是什么？(15)
```cpp
copy(charVec.begin(), charVec.end(), screen);
```

- 17. 假设你有以下语句：
```cpp
char list[10] = { 'A', 'B', 'C', '*', 'E', '$', 'F', '$', 'H', '8' };
vector<char> charList( list, list + 10 );
ostream_iterator<char> screen(cout, " ");
transform(charList.begin(), charList.end(), charList.begin(), tolower);
```
以下语句的输出是什么？(15)
```cpp
copy(charList.begin(), charList.end(), screen);
```

- 18. 假设 charList 是一个 vector 容器，且：
```cpp
charList = { '*', 'A', '\t', 'B', '\n', 'c', '*', 'g', '\\', 'h', '8' };
```
进一步假设：
```cpp
lastElem = remove_if(charList.begin(), charList.end(), isspace);
ostream_iterator<char> screen(cout, " ");
```
其中 lastElem 是 char 类型 vector 容器中的 vector 迭代器。
以下语句的输出是什么？(15)
```cpp
copy(charList.begin(), lastElem, screen);
```

- 19. 假设 intList 是一个 vector 容器，且：
intList = { 18, 24, 24, 5, 11, 56, 27, 24, 11, 2, 24, 18,
78, 30, 24, 35, 48, 18, 11, 36, 11 };
进一步假设：
vector<int>::iterator lastElem = intList.end();
ostream_iterator<int> screen(cout, " ");
int tempList[] = {11, 18, 24};
以下语句的输出是什么？(15)
for (int i = 0; i < 3; i++)
lastElem = remove_copy(intList.begin(), lastElem,
tempList[i]);
copy(intList.begin(), lastElem, screen);
cout << endl;

- 20. 假设 intList 是一个 vector 容器，且：
intList = { 8, 2, 9, 11, 15, 14, 6}
执行以下语句后 result 的值是多少？(15)
result = accumulate(intList.begin(), intList.end(), -5);

- 21. 假设 intList 是一个 vector 容器，且：
intList = { 3, 3, 3, 3}
执行以下语句后 result 的值是多少？(15)
result = accumulate(intList.begin(), intList.end(),
729, divides<int>());

- 22. 假设 setA、setB、setC 和 setD 定义如下：
int setA[] = {1, 3, 4, 6, 7, 9, 10, 12};
int setB[] = {2, 5, 7, 8, 10, 12, 15};
int setC[] = {2, 6, 7, 7, 11};
int setD[] = {3, 5, 7, 11, 15, 18};
进一步假设你有以下声明：
int AunionB[12];
int AunionC[11];
int BunionD[11];
int AintersectB[3];
int AintersectC[2];
执行以下语句后，AunionB、AunionC、BunionD、AintersectB 和 AintersectC 中存储了什么？(15)
set_union(setA, setA + 8, setB, setB + 7, AunionB);
set_union(setA, setA + 8, setC, setC + 5, AunionC);
set_union(setB, setB + 7, setD, setD + 6, BunionD);
set_intersection(setA, setA + 8, setB, setB + 7, AintersectB);
set_intersection(setA, setA + 8, setC, setC + 5, AintersectC);

## 编程练习

- 1. 重做第 18 章的选举结果编程示例，使其使用 STL `class list` 处理候选人数据。
- 2. 重做第 16 章的 DVD 商店编程示例，使其使用 STL `class list` 处理 DVD 列表。
- 3. 重做第 16 章编程练习 14，使其使用 STL `class list` 处理客户租借的 DVD 列表和商店会员列表。
- 4. 重做第 16 章编程练习 15，使其使用 STL `class list` 处理商店拥有的 DVD 列表、每位客户租借的 DVD 列表以及商店会员列表。
- 5. 重做第 17 章的后缀表达式计算器程序，使其使用 STL `class stack` 计算后缀表达式。
- 6. 重做第 17 章编程练习 10，使其使用 STL `class stack` 将中缀表达式转换为后缀表达式。
- 7. 重做第 17 章的模拟程序，使其使用 STL `class queue` 维护等待客户列表。
- 8. 编写一个程序来玩卡片猜谜游戏。你的程序必须给用户以下选择：
  - a. 仅猜测卡片的面值。
  - b. 仅猜测卡片的花色。
  - c. 同时猜测卡片的面值和花色。

在游戏开始前，创建一副卡片。在每次猜测前，使用函数 `random_shuffle` 随机洗牌。

and_eq
and
asm
auto
bitand
bitor
bool
break
case
catch
char
class
compl
const_cast
const
continue
default
delete
do

double
dynamic_cast
else
enum
explicit
export
extern
false
float
for
friend
goto
if
include
inline
int
long
mutable
namespace

new
not_eq
not
nullptr
operator
or_eq
or
private
protected
public
register
reinterpret_cast
return
short
signed
sizeof
static_cast
static
struct

switch
template
this
throw
true
try
typedef
typeid
typename
union
unsigned
using
virtual
void
volatile
wchar_t
while
xor_eq
xor

## 附录 B 运算符优先级

下表显示了 C++ 中运算符的优先级（从高到低）和结合性。

| 运算符 | 结合性 |
| :--- | :--- |
| :: (二元作用域解析) | 从左到右 |
| :: (一元作用域解析) | 从右到左 |
| () | 从左到右 |
| [] -> . | 从左到右 |
| ++ -- (作为后缀运算符) | 从右到左 |
| typedef dynamic_cast | 从右到左 |
| static_cast const_cast | 从右到左 |
| reinterpret_cast | 从右到左 |
| ++ -- (作为前缀运算符) ! + (一元) - (一元) | 从右到左 |
| ~ & (取地址) * (解引用) | 从右到左 |
| new delete sizeof | 从右到左 |
| ->* .* | 从左到右 |
| * / % | 从左到右 |
| + - | 从左到右 |
| << >> | 从左到右 |
| < <= > >= | 从左到右 |
| == != | 从左到右 |
| & | 从左到右 |
| ^ | 从左到右 |

