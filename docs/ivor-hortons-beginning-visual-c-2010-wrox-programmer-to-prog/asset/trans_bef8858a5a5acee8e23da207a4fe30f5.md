
如果需要将字符串对象转换为以空字符结尾的字符串，c_str() 函数可以完成此操作。例如：

```
string phrase("The higher the fewer");
const char *pstr = phrase.c_str();
```

c_str() 函数返回一个指向与字符串对象内容相同的以空字符结尾的字符串的指针。

你也可以通过调用 data() 成员函数，将字符串对象的内容作为 char 类型元素的数组获取。请注意，该数组仅包含字符串对象中的字符，不包含终止空字符。

你可以通过调用其 replace() 成员函数来替换字符串对象的一部分。这也有多个版本，如下表所示。

| 函数原型 | 描述 |
|---|---|
| string& replace( size_t index, size_t count, const char* pstr) | 将从位置 index 开始的 count 个字符替换为 pstr 中的前 count 个字符。 |
| string& replace( size_t index, size_t count, const string& astring) | 将从位置 index 开始的 count 个字符替换为 astring 中的前 count 个字符。 |
| string& replace( size_t index, size_t count1, const char* pstr, size_t count2) | 将从位置 index 开始的 count1 个字符替换为 pstr 中最多 count2 个字符。这允许替换子串比被替换的子串更长或更短。 |
| string& replace( size_t index1, size_t count1, const string& astring, size_t index2, size_t count2) | 将从位置 index1 开始的 count1 个字符替换为从位置 index2 开始的 astring 中的 count2 个字符。 |
| string& replace( size_t index, size_t count1, size_t count2, char ch) | 将从位置 index 开始的 count1 个字符替换为 count2 个字符 ch 的出现。 |

在每种情况下，都会返回对调用该函数的字符串对象的引用。

下面是一个示例：

```
string proverb("A nod is as good as a wink to a blind horse");
string sentence("It's bath time!");
proverb.replace(38, 5, sentence, 5, 3);
```

此片段使用前面表格中 replace() 函数的第五个版本，在字符串 proverb 中用“bat”替换“horse”。

## 比较字符串

你有一整套运算符，用于比较两个字符串对象，或将字符串对象与字符串字面量进行比较。string 类为以下运算符实现了运算符重载：

== != < <= > >=

下面是使用这些运算符的示例：

```
string dog1("St Bernard");
string dog2("Tibetan Mastiff");
if (dog1 < dog2)
    cout << "*dog2 comes first*" << endl;
else if (dog1 > dog2)
    cout << "*dog1 comes first*" << endl;
```

比较两个字符串时，会逐个字符比较对应字符，直到找到一对不同的字符，或到达一个或两个字符串的末尾。当发现两个对应字符不同时，字符编码的值决定哪个字符串较小。如果没有找到不同的字符对，则字符较少的字符串小于另一个字符串。如果两个字符串包含相同数量的字符且对应字符相同，则两个字符串相等。

## 试一试：比较字符串

本示例通过实现一种极其低效的排序方法，说明了比较运算符的用法。下面是代码：

```
// Ex8_13.cpp
// Comparing and sorting words
#include <iostream>
#include <iomanip>
#include <string>
#include <vector>
#include <algorithm>
#include <cctype>
#include <locale>
#include <functional>
using std::cin;
using std::cout;
using std::endl;
using std::ios;
using std::setiosflags;
using std::setw;
using std::string;

string* sort(string* strings, size_t count)
{
    bool swapped(false);
    while(true)
    {
        for(size_t i = 0 ; i < count-1 ; i++)
        {
            if(strings[i] > strings[i+1])
            {
                swapped = true;
                strings[i].swap(strings[i+1]);
            }
        }
        if(!swapped)
            break;
        swapped = false;
    }
    return strings;
}

int main()
{
    const size_t maxstrings(100);
    string strings[maxstrings];
    size_t nstrings(0);
    size_t maxwidth(0);

    // Read up to 100 words into the strings array
    // (strings < maxstrings)
    {
        cout << "Enter a word or press Enter to end: ";
        getline(cin, strings[nstrings]);
        if(maxwidth < strings[nstrings].length())
            maxwidth = strings[nstrings].length();
        if(strings[nstrings].empty())
            break;
        ++nstrings;
    }

    // Sort the input in ascending sequence
    sort(strings, nstrings);
    cout << endl
        << "In ascending sequence, the words you entered are:"
        << endl
        << setiosflags(ios::left);    // Left-justify the output
    for(size_t i = 0 ; i < nstrings ; i++)
    {
        if(i % 5 == 0)
            cout << endl;
        cout << setw(maxwidth+2) << strings[i];
    }

    cout << endl;
    return 0;
}
```

代码片段 Ex8_13.cpp

本示例的典型输出如下：

```
Enter a word or press Enter to end: loquacious
Enter a word or press Enter to end: transmogrify
Enter a word or press Enter to end: abstemious
Enter a word or press Enter to end: facetious
Enter a word or press Enter to end: xylophone
Enter a word or press Enter to end: megaphone
Enter a word or press Enter to end: chauvinist
Enter a word or press Enter to end:

In ascending sequence, the words you entered are:

abstemious chauvinist facetious loquacious megaphone
transmogrify xylophone
```

## 工作原理

最有趣的部分是 sort() 函数，它接受两个参数：字符串数组的地址和数组元素的数量。

该函数实现了冒泡排序，其工作原理是按顺序扫描元素并比较相邻元素。所有工作都在 while 循环中完成：

```
bool swapped(false);
while(true)
{
    for(size_t i = 0 ; i < count-1 ; i++)
    {
        if(strings[i] > strings[i+1])
        {
            swapped = true;
            strings[i].swap(strings[i+1]);
        }
    }
    if(!swapped)
        break;
    swapped = false;
}
```

strings 数组中的相邻元素使用 > 运算符进行比较。如果一对中的第一个元素大于第二个元素，则交换这两个元素。在这种情况下，通过为一个字符串对象调用 swap() 函数并将第二个字符串对象作为参数来交换元素。对整个元素数组重复比较相邻元素并在必要时交换的过程。此过程重复进行，直到有一次遍历所有元素而没有发生交换为止。此时，元素已按升序排列。bool 变量 swapped 用作指示某次遍历中是否发生交换的标志。只有在交换两个元素时，它才会被设置为 true。

main() 函数在一个循环中最多将 100 个单词读入 strings 数组：

```
while (nstrings < maxstrings)
{
    cout << "Enter a word or press Enter to end: ";
    getline(cin, strings[nstrings]);
    if (maxwidth < strings[nstrings].length())
        maxwidth = strings[nstrings].length();
    if (strings[nstrings].empty())
        break;
    ++nstrings;
}
```

这里的 getline() 函数从 cin 读取字符，直到读取 '\n'。输入存储在第二个参数 strings[nstrings] 指定的字符串对象中。仅按回车键会产生一个 empty() 字符串，因此当最后读取的字符串对象的 empty() 函数返回 true 时，循环终止。maxwidth 变量用于记录输入的最长字符串的长度。在输入排序后，这将在输出过程中稍后使用。

调用 sort() 函数将 strings 数组的内容按升序排序。结果在一个循环中输出：

```
cout << endl
    << "In ascending sequence, the words you entered are:"
    << endl
    << setiosflags(ios::left); // Left-justify the output
for(size_t i = 0 ; i < nstrings ; i++)
{
    if(i % 5 == 0)
        cout << endl;
    cout << setw(maxwidth+2) << strings[i];
}
```

这将以 maxwidth+2 个字符的字段宽度输出每个元素。由于调用了带有 ios::left 参数的 setiosflags() 操纵符，每个单词在字段中均左对齐。与 setw() 操纵符不同，setiosflags() 操纵符将保持生效，直到你将其重置为止。

## 搜索字符串

你有四个版本的 find() 函数，用于在字符串对象中搜索给定字符或子串，它们在下表中有所描述。所有 find() 函数都定义为 const。
