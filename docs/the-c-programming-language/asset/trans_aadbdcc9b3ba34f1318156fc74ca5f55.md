
## basic_string<C,Tr,As> Replace（续）（§iso,21.4.6.6）

所有操作都返回应用它们的字符串

| | |
| :--- | :--- |
| `s.replace(b,e,x)` | 用 x 替换 [b,e)；x 是 string、C 风格字符串或 initializer_list<char_type> |
| `s.replace(b,e,p,n)` | 用 [p,p+n) 替换 [b,e) |
| `s.replace(b,e,n,c)` | 用字符 c 的 n 个副本替换 [b,e) |
| `s.replace(b,b,e2,e2)` | 用 [b2,e2) 替换 [b,e) |

replace() 用一个子串替换另一个子串，并相应地调整字符串的大小。例如：

```cpp
void f()
{
    string s = "but I have heard it works even if you don't believe in it";
    s.replace(0,4,"");    // erase initial "but"
    s.replace(s.find("even"),4,"only");
    s.replace(s.find(" don't"),6,"");  // erase by replacing with ""
    assert(s=="I have heard it works only if you believe in it");
}
```

依赖诸如要替换的字符数这类“魔法”常量的代码容易出错。

replace() 返回调用它的对象的引用。这可用于链式操作：

```cpp
void f2()
{
    string s = "but I have heard it works even if you don't believe in it";
    s.replace(0,4,"").replace(s.find("even"),4,"only").replace(s.find(" don't"),6,"");
    assert(s=="I have heard it works only if you believe in it");
}
```

## 36.3.7 find 家族

查找子串的函数种类繁多，令人眼花缭乱。通常，find() 从 s.begin() 开始向后搜索，而 rfind() 从 s.end() 开始向前搜索。find 函数使用 string::npos（“不是位置”）表示“未找到”。

## basic_string<C,Tr,As> 查找元素（§iso,21.4.7.2）

x 可以是字符、字符串或 C 风格字符串。所有操作都是 noexcept

| | |
| :--- | :--- |
| `pos=s.find(x)`<br>`pos=s.rfind(x,pos2)`<br>`pos=s.find(p,pos2,n)` | 在 s 中查找 x；pos 是找到的第一个字符的索引，或 string::npos<br>pos=find(basic_string(x),pos2)<br>pos=s.find(basic_string(p,n),pos2) |
| `pos=s.rfind(x,pos2)`<br>`pos=s.rfind(p,pos2,n)` | 在 s[0:pos2) 中查找 x；pos 是 x 中最接近 s 末尾的字符的位置，或 string::npos<br>pos=s.rfind(p,string::npos)<br>pos=s.rfind(basic_string(p,n),pos2) |

例如：

```cpp
void f()
{
    string s ("accddde");

    auto i1 = s.find("cd");   // i1==2   s[2]=='c' && s[3]=='d'
    auto i2 = s.rfind("cd");  // i2==4   s[4]=='c' && s[5]=='d'
}
```

`find_first_of()` 函数与 `find()` 和 `rfind()` 不同，它查找单个字符，而不是整个字符序列：

## basic_string<C,Tr,Al> 从集合中查找元素（§iso,21.4.7.4）

x 可以是字符、字符串或 C 风格字符串；p 是 C 风格字符串。所有操作都是 noexcept。

| | |
| :--- | :--- |
| `pos2=s.find_first_of(x,pos)` | 在 **s[pos..s.size()]** 中查找来自 **x** 的字符；pos2 是 **s[pos..s.size()]** 中来自 **x** 的第一个字符的位置，或 **string::npos** |
| `pos=s.find_first_of(x)` | `pos=s.find_first_of(s2,0)` |
| `pos2=s.find_first_of(p,pos,n)` | `pos2=s.find_first_of(pos,basic_string(p,n))` |
| `pos2=s.find_last_of(x,pos)` | 在 **s[0:pos]** 中查找来自 **x** 的字符；pos2 是 **s** 中来自 **x** 且最接近末尾的字符的位置，或 **string::npos** |
| `pos=s.find_last_of(x)` | `pos=s.find_first_of(s2,0)` |
| `pos2=s.find_last_of(p,pos,n)` | `pos2=s.find_first_of(pos,basic_string(p,n))` |
| `pos2=s.find_first_not_of(x,pos)` | 在 **s[pos..s.size()]** 中查找不来自 **x** 的字符；pos2 是 **s[pos..s.size()]** 中不来自 **x** 的第一个字符的位置，或 **string::npos** |
| `pos=s.find_first_not_of(x)` | `pos=s.find_first_not_of(s2,0)` |
| `pos2=s.find_first_not_of(p,pos,n)` | `pos2=s.find_first_not_of(pos,basic_string(p,n))` |
| `pos2=s.find_last_not_of(x,pos)` | 在 **s[0:pos]** 中查找不来自 **x** 的字符；pos 是 **s** 中不来自 **x** 且最接近末尾的字符的位置，或 **string::npos** |
| `pos=s.find_last_not_of(x)` | `pos=s.find_first_not_of(s2,0)` |
| `pos2=s.find_last_not_of(p,pos,n)` | `pos2=s.find_first_not_of(pos,basic_string(p,n))` |

例如：

```cpp
string s ("accddde");

auto i1 = s.find("cd");     // i1==2  s[2]=='c' && s[3]=='d'
auto i2 = s.rfind("cd");    // i2==4  s[4]=='c' && s[5]=='d'

auto i3 = s.find_first_of("cd");    // i3==1  s[1]=='c'
auto i4 = s.find_last_of("cd");     // i4==5  s[5]=='d'
auto i5 = s.find_first_not_of("cd");// i5==0  s[0]=='a' && s[0]!='d'
auto i6 = s.find_last_not_of("cd"); // i6==6  s[6]=='e' && s[6]!='d'
```

## 36.3.8 子串

**basic_string** 提供了一种低层次的子串概念：

## basic_string<C,Tr,As> 子串（§iso,21.4.7.8）

| | |
| :--- | :--- |
| `s2=s.substr(pos,n)` | `s2=basic_string(&s[pos],m)`，其中 `m=min(s.size()-pos,n)` |
| `s2=s.substr(pos)` | `s2=s.substr(pos, string::npos)` |
| `s2=s.substr()` | `s2=s.substr(0, string::npos)` |

注意，**substr**() 会创建一个新字符串：

```cpp
void user()
{
    string s = "Mary had a little lamb";
    string s2 = s.substr(0,4);      // s2 == "Mary"
    s2 = "Rose";                    // does not change s
}
```

我们可以比较子串：

## basic_string<C,Tr,As> 比较（§iso,21.4.7.9）

| | |
| :--- | :--- |
| `n=s.compare(s2)` | 对 s 和 s2 进行字典序比较；使用 **char_traits**<C>::compare() 进行比较；若 s==s2，则 n=0；若 s<s2，则 n<0；若 s>s2，则 n>0；noexcept |
| `n2=s.compare(pos,n,s2)` | `n2=basic_string(s,pos,n).compare(s2)` |
| `n2=s.compare(pos,n,s2,pos2,n2)` | `n2=basic_string(s,pos,n).compare(basic_string(s2,pos2,n2))` |
| `n=s.compare(p)` | `n=compare(basic_string(p))`；**p** 是 C 风格字符串 |
| `n2=s.compare(pos,n,p)` | `n2=basic_string(s,pos,n).compare(basic_string(p))`；**p** 是 C 风格字符串 |
| `n2=s.compare(pos,n,p,n2)` | `n2=basic_string(s,pos,n).compare(basic_string(p,n2))`；**p** 是 C 风格字符串 |

例如：

```cpp
void f()
{
    string s = "Mary had a little lamb";
    string s2 = s.substr(0,4);    // s2 == "Mary"
    auto i1 = s.compare(s2);      // i1 is positive
    auto i2 = s.compare(0,4,s2);  // i2==0
}
```

这种显式使用常量来表示位置和长度的做法很脆弱，且容易出错。

## 36.4 建议

1. 使用字符分类，而不是手工检查字符范围；§36.2.1。
2. 如果你实现类似字符串的抽象，使用 `character_traits` 来实现对字符的操作；§36.2.2。
3. `basic_string` 可用于创建任意类型字符组成的字符串；§36.3。
4. 将 `strings` 用作变量和成员，而不是基类；§36.3。
5. 优先使用 `string` 操作，而不是 C 风格字符串函数；§36.3.1。
6. 按值返回 `strings`（依赖移动语义）；§36.3.2。
7. 使用 `string::npos` 表示“`string` 的其余部分”；§36.3.2。
8. 不要向期望 C 风格字符串的 `string` 函数传递 `nullptr`；§36.3.2。
9. `string` 可以根据需要增长和缩小；§36.3.3。
10. 当你需要范围检查时，使用 `at()` 而不是迭代器或 `[]`；§36.3.3，§36.3.6。
11. 当你想优化速度时，使用迭代器和 `[]` 而不是 `at()`；§36.3.3，§36.3.6。
12. 如果你使用 `strings`，要在某处捕获 `length_error` 和 `out_of_range`；§36.3.3。
13. 只有在必须时，才使用 `c_str()` 生成 `string` 的 C 风格字符串表示；§36.3.3。
14. `string` 输入对类型敏感，且不会溢出；§36.3.4。
15. 优先使用 `string_stream` 或通用值提取函数（如 `to<X>`），而不是直接使用 `str*` 数值转换函数；§36.3.5。
16. 使用 `find()` 操作在 `string` 中定位值（而不是编写显式循环）；§36.3.7。
17. 直接或间接地使用 `substr()` 读取子串，使用 `replace()` 写入子串；§36.3.8。
