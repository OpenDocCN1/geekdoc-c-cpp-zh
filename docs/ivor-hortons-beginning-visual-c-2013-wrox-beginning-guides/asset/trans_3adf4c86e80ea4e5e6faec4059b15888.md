

| 函数原型 | 描述 |
|---|---|
| string& replace( size_t index, size_t count, const string& astring ) | 将从位置 index 开始的 count 个字符替换为 astring 的前 count 个字符。 |
| string& replace( size_t index, size_t count1, const char* pstring, size_t count2 ) | 将从位置 index 开始的 count1 个字符替换为 pstring 中最多 count2 个字符。这样允许替换子串比被替换的子串更长或更短。 |
| string& replace( size_t index1, size_t count1, const string& astring, size_t index2, size_t count2 ) | 将从位置 index1 开始的 count1 个字符替换为从位置 index2 开始的 astring 中的 count2 个字符。 |
| string& replace( size_t index, size_t count1, size_t count2, char ch ) | 将从位置 index 开始的 count1 个字符替换为 count2 个字符 ch。 |

在每种情况下，都会返回对调用该函数的字符串对象的引用。

这是一个示例：

```
string proverb( "A nod is as good as a wink to a blind horse" );
string sentence( "It's bath time!" );
proverb.replace( 38, 5, sentence, 5, 3 );
```

这使用了前面表格中 replace() 的第四个版本，将第四句谚语中的 "horse" 替换为 "bat"。

## 比较字符串

你有一整套用于比较字符串对象或将字符串对象与字面量进行比较的运算符。string 类为以下运算符实现了运算符重载：

== != < <= > >=

以下是这些运算符的使用示例：

```
string dog1 { "St Bernard" };
string dog2 { "Tibetan Mastiff" };
if (dog1 < dog2)
    cout << dog1 << " comes first!" << endl;
else if (dog1 > dog2)
    cout << dog2 << " comes first!" << endl;
else
    cout << dog1 << " is equal to " << dog2 << "." << endl;
```

比较字符串时，会逐个字符比较对应字符，直到找到一对不同的字符，或到达一个或两个字符串的末尾。当两个对应字符不同时，字符编码值决定哪个字符串更小。如果没有不同的字符对，则字符较少的字符串小于另一个字符串。如果两个字符串包含相同数量的字符且对应字符完全相同，则它们相等。

## 试一试：比较字符串

本示例通过实现一种极其低效的字符串排序方法，说明了比较运算符的用法。以下是代码：

```
// Ex8_15.cpp
// Comparing and sorting words
#include <iostream>
#include <iomanip>
#include <string>
using std::cout;
using std::endl;
using std::string;

string* sort(string* strings, size_t count)
{
    bool swapped {false};
    while (true)
    {
        for(size_t i {}; i < count-1; i++)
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
 const size_t maxstrings (100);
 string strings[maxstrings];
 size_t nstrings {};
 size_t maxwidth {};

 // Read up to 100 words into the strings array
 while(nstrings < maxstrings)
 {
   cout << "Enter a word or press Enter to end: ";
   std::getline(std::cin, strings[nstrings]);
   if(maxwidth < strings[nstrings].length())
     maxwidth = strings[nstrings].length();
   if(strings[nstrings].empty())
     break;
   ++nstrings;
 }

 // Sort the input in ascending sequence
 sort(strings, nstrings);
 cout << "In ascending sequence, the words you entered are:"
      << endl
     << endl
     << std::setiosflags(std::ios::left); // Left-justify the output
 for(size_t i {}; i < nstrings; i++)
 {
   if(i % 5 == 0)
     cout << endl;
   cout << std::setw(maxwidth+2) << strings[i];
 }
 cout << endl;
 return 0;
}
```

以下是本示例的一些典型输出：

```
Enter a word or press Enter to end: loquacious
Enter a word or press Enter to end: transmogrify
Enter a word or press Enter to end: abstemious
Enter a word or press Enter to end: facetious
Enter a word or press Enter to end: xylophone
Enter a word or press Enter to end: megaphone
Enter a word or press Enter to end: chauvinist
Enter a word or press Enter to end:
```

按升序排列，您输入的单词为：

```
abstemious chauvinist facetious loquacious megaphone
transmogrify xylophone
```

## 工作原理

最有趣的部分是 sort() 函数，它接受两个参数：字符串数组的地址和数组元素的数量。该函数实现了冒泡排序，通过扫描数组并比较连续元素来工作。所有工作都在 while 循环中完成：

```
bool swapped = false;
while(true)
{
    for(size_t i {}; i < count-1; i++)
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

strings 数组中的连续元素使用 > 运算符进行比较。如果某个元素大于其后继元素，则交换这两个元素。元素交换是通过对一个字符串对象调用 swap() 函数，并将第二个字符串对象作为参数来实现的。比较连续元素并在必要时交换的过程会对整个数组继续进行。此过程会重复，直到有一次完整遍历所有元素且未发生任何交换为止。此时元素已按升序排列。swapped 充当指示是否在任何一次遍历中发生交换的指示器。只有在两个元素被交换时，它才会被设置为 true。

main() 函数在一个循环中最多将 100 个单词读入 strings 数组：

```
while(nstrings < maxstrings)
{
    cout << "Enter a word or press Enter to end: ";
    std::getline(std::cin, strings[nstrings]);
    if(maxwidth < strings[nstrings].length())
        maxwidth = strings[nstrings].length();
    if(strings[nstrings].empty())
        break;
    ++nstrings;
}
```

getline() 从 cin 读取字符，直到读取到 '\n'。输入被存储在第二个参数指定的字符串对象 strings[nstrings] 中。仅按下 Enter 键会导致 empty() 字符串，因此当对字符串对象调用 empty() 返回 true 时，循环终止。maxwidth 变量用于记录输入的最长字符串的长度。在输入排序后的输出过程中会用到它。

调用 sort() 函数会将 strings 数组的内容按升序排序。结果在一个循环中输出：

```
cout << endl
    << "In ascending sequence, the words you entered are:"
    << endl
<< std::setiosflags(std::ios::left);    // Left-justify the output
for(size_t i = 0; i < nstrings; i++)
{
    if(i % 5 == 0)
        cout << endl;
    cout << std::setw(maxwidth+2) << strings[i];
}
```

这会在 maxwidth+2 个字符的字段中输出每个元素。由于调用了带有 ios::left 参数的 setiosflags() 操纵符，每个单词在字段中均左对齐。与 setw() 不同，setiosflags() 操纵符会一直保持生效，直到你将其重置。

## 搜索字符串

你有四个版本的 find() 函数可用于在字符串对象中搜索给定字符或子串，如下表所述。所有 find() 函数都是 const 的。

| 函数原型 | 描述 |
|---|---|
| size_t find( char ch, size_t offset=0 ) | 从索引位置 offset 开始在字符串对象中搜索 ch。可以省略第二个参数，在这种情况下，默认值为 0。 |
| size_t find( const char* pstr, size_t offset=0 ) | 从索引位置 offset 开始在字符串对象中搜索以 null 结尾的字符串 pstr。可以省略第二个参数，在这种情况下，默认值为 0。 |
| size_t find( const char* pstr, size_t offset, size_t count) | 从索引位置 offset 开始在字符串对象中搜索以 null 结尾的字符串 pstr 的前 count 个字符。 |
| size_t find( const string& str, size_t offset=0 ) | 从索引位置 offset 开始在字符串对象中搜索字符串对象 str。可以省略第二个参数，在这种情况下，默认值为 0。 |

在每种情况下，find() 都会返回找到字符或子串首字符的索引位置，如果未找到该项，则返回 string::npos。这是 string 类中定义的一个常量，表示字符串对象中的非法位置；通常用于指示搜索失败。

以下是一个片段，展示了你可能使用 find() 的一些方式：

```
string phrase("So near and yet so far");
string str("So near");
```

