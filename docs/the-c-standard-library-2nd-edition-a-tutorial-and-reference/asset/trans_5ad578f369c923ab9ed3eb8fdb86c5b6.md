

## 14.2 处理子表达式

- 此外，match_results 对象作为一个整体提供：
  - 成员函数 str() 用于获取整个匹配字符串（调用 str() 或 str(0)）或第 n 个匹配子串（调用 str(n)），如果不存在匹配子串则为空（因此，传入大于 size() 的 n 是有效的）
  - 成员函数 length() 用于获取整个匹配字符串的长度（调用 length() 或 length(0)）或第 n 个匹配子串的长度（调用 length(n)），如果不存在匹配子串则为 0（因此，传入大于 size() 的 n 是有效的）
  - 成员函数 position() 用于获取整个匹配字符串的位置（调用 position() 或 position(0)）或第 n 个匹配子串的位置（调用 position(n)）
  - 成员函数 begin()、cbegin()、end() 和 cend() 用于遍历 m[0] 到 m[n] 的 sub_match 对象

出于这个原因，程序有以下输出：

```
data:
    XML tag: <tag-name>the value</tag-name>.
m.empty():        false
m.size():         4
m.str():          <tag-name>the value</tag-name>
m.length():       30
m.position():     9
m.prefix().str(): XML tag:
m.suffix().str(): .

m[0].str():       <tag-name>the value</tag-name>
m.str(0):         <tag-name>the value</tag-name>
m.position(0):    9
m[1].str():       tag-name
m.str(1):         tag-name
m.position(1):    10
m[2].str():       the value
m.str(2):         the value
m.position(2):    19
m[3].str():       tag-name
m.str(3):         tag-name
m.position(3):    30

matches:
<tag-name>the value</tag-name> (length: 30)
tag-name (length: 8)
the value (length: 9)
tag-name (length: 8)
```

换句话说，你有四种方式在 match_result<> m 中获取整个匹配字符串：

```
m.str()        // yields whole matches string
m.str(0)       // ditto
m[0].str()     // ditto
*m.begin()     // ditto
```

以及三种方式获取第 n 个匹配子串（如果有的话）：

```
m.str(1)       // yields first matched substring, if any, or "" otherwise
m[1].str()     // ditto
*(m.begin()+1) // yields first matched substring, if any, invalid otherwise
```

如果你调用 regex_match() 而不是 regex_search()，match_results 接口是相同的。但是，因为 regex_match() 始终匹配整个字符序列，prefix 和 suffix 将始终为空。

现在我们拥有查找正则表达式所有匹配所需的全部信息，如下程序所示：

```
// regex/regex3.cpp
#include <string>
#include <regex>
#include <iostream>
using namespace std;
int main()
{
    string data = "<person>\n"
                  "<first>Nico</first>\n"
                  "<last>Josuttis</last>\n"
                  "</person>\n";
    regex reg("(<.*)>(.*)</(\\1)>");
    // iterate over all matches
    auto pos=data.cbegin();
    auto end=data.cend();
    smatch m;
    for ( ; regex_search(pos,end,m,reg); pos=m.suffix().first) {
        cout << "match: " << m.str() << endl;
        cout << " tag: " << m.str(1) << endl;
        cout << " value: " << m.str(2) << endl;
    }
}
```

在这里，我们使用正则表达式（反斜杠在 C++ 字符串字面量中必须转义）

```
<(.*)>(.*)</(\1)>
```

来搜索：

```
<anyNumberOfAnyChars>anyNumberOfAnyChars2</anyNumberOfAnyChars1>
```

因此，我们搜索 XML 标签（\1 表示：与第一个匹配子串相同）。

在这个示例中，我们使用不同的接口来应用这个正则表达式，该接口遍历匹配的字符序列。出于这个原因，我们不传入整个字符序列，而是传入相应元素的一个范围。我们从要搜索的字符串的所有字符范围开始，使用该字符串的 cbegin() 和 cend()：

```
auto pos=data.cbegin();
auto end=data.cend();
```

然后，在每次匹配之后，我们使用剩余字符的开头继续搜索：

```
smatch m;
for ( ; regex_search(pos,end,m,reg); pos=m.suffix().first ) {
... 
}
```

因此，因为我们要解析的字符串 data 具有以下值：

```
<person>
<first>Nico</first>
<last>Josuttis</last>
</person>
```

程序有以下输出：

```
match: <first>Nico</first>
tag: first
value: Nico
match: <last>Josuttis</last>
tag: last
value: Josuttis
```

要重新初始化 pos，我们也可以传入 m[0].second()（匹配字符的末尾）而不是表达式 m.suffix().first。请注意，在两种情况下我们都必须使用 const 迭代器。因此，使用 begin() 和 end() 来初始化 pos 和 end 在这里无法编译。

请注意，如果 data 中的标签不是由换行符分隔的，输出也会不同：

```
<person><first>Nico</first><last>Josuttis</last></person>
```

那么，输出将是：

```
match: <person><first>Nico</first><last>Josuttis</last></person>
tag: person
value: <first>Nico</first><last>Josuttis</last>
```

原因是 regex 函数尝试以贪婪方式操作。也就是说，返回尽可能长的匹配。带有换行符时，以 <person> 开头的标签无法匹配，因为我们正在查找 ",*" 作为值，这意味着 "除换行符外的任意字符任意次"。没有换行符时，以 <person> 开头的整个标签现在满足此模式。为了确保我们仍然能找到内部标签，我们必须更改正则表达式，例如如下："<(.*)>([^>]*)</(\\1)>"

对于值，我们现在查找 "[^>]*"，这意味着 "除字符 > 外的任意字符任意次"。因此，子标签不再作为值的一部分匹配。

## 14.3 正则表达式迭代器

要遍历正则搜索的所有匹配，我们也可以使用正则表达式迭代器。这些迭代器的类型是 regex_iterator<>，并为字符串和带有前缀 s、c、ws 或 wc 的字符序列提供常规实例化。考虑以下示例：

```
// regex/regex_iterator1.cpp

#include <string>
#include <regex>
#include <iostream>
#include <algorithm>

using namespace std;

int main()
{
    string data = "<person>\n"
                  "<first>Nico</first>\n"
                  "<last>Josuttis</last>\n"
                  "</person>\n";

    regex reg("<(.*?)>(.*)</(\\1)>");

    // iterate over all matches (using a regex_iterator):
    sregex_iterator pos(data.cbegin(), data.cend(), reg);
    sregex_iterator end;
    for ( ; pos!=end; ++pos ) {
        cout << "match:  " << pos->str() << endl;
        cout << " tag:    " << pos->str(1) << endl;
        cout << " value:  " << pos->str(2) << endl;
    }

    // use a regex_iterator to process each matched substring as element in an algorithm:
    sregex_iterator beg(data.cbegin(), data.cend(), reg);
    sregex_iterator end;
    for_each (beg, end, [] (const smatch& m) {
        cout << "match: " << m.str() << endl;
        cout << " tag: " << m.str(1) << endl;
        cout << " value: " << m.str(2) << endl;
    });
```

在这里，使用
`sregex_iterator pos(data.cbegin(), data.cend(), reg);`
我们初始化一个正则表达式迭代器，遍历 data 以搜索 reg 的匹配。此类型的默认构造函数定义一个尾后迭代器：
`sregex_iterator end;`

我们现在可以像使用任何其他双向迭代器一样使用此迭代器（参见第 9.2.4 节，第 437 页）：运算符 * 生成当前匹配，而运算符 ++ 和 -- 移动到下一个或上一个匹配。因此，以下内容打印所有匹配、它们的标签和值（如上一个示例所示）：

```
```cpp
for ( ; pos!=end ; ++pos ) {
    cout << "match: " << pos->str() << endl;
    cout << " tag: " << pos->str(1) << endl;
    cout << " value: " << pos->str(2) << endl;
}
```
```

当然，你可以在算法中使用此类迭代器。因此，以下内容为每个匹配调用作为第三个参数传递的 lambda（有关 lambda 和算法的详细信息，参见第 6.9 节，第 229 页）：

```
```cpp
// use a regex_iterator to process each matched substring as element in an algorithm:
sregex_iterator beg(data.cbegin(), data.cend(), reg);
sregex_iterator end;
for_each (beg, end, [] (const smatch& m) {
    cout << "match: " << m.str() << endl;
    cout << " tag: " << m.str(1) << endl;
    cout << " value: " << m.str(2) << endl;
});
```
```

## 14.4 正则表达式标记迭代器

正则表达式迭代器有助于遍历匹配的子序列。但是，有时你也想处理匹配表达式之间的所有内容。特别是当你想将字符串拆分为由某些内容分隔的独立标记时，这种情况很常见，分隔内容甚至可以指定为正则表达式。类 `regex_token_iterator<>` 为字符串和带有前缀 s、c、ws 或 wc 的字符序列提供常规实例化，提供此功能。

