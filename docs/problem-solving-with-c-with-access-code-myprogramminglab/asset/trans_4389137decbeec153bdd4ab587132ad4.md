

## 编程示例 回文测试

回文是一种前后读起来相同的字符串。显示 8.8 中的程序测试输入字符串是否为回文。我们的回文测试将忽略所有空格和标点，并在判断某事物是否为回文时，将字母的大写和小写视为相同。一些回文示例如下：

- Able was I ere I saw Elba.
- I Love Me, Vol. I.
- Madam, I'm Adam.
- A man, a plan, a canal, Panama.
- Rats live on no evil star.
- radar
- deed
- mom
- racecar

remove_punct 函数值得关注，因为它使用了字符串成员函数 substr 和 find。成员函数 substr 根据所需子字符串的位置和长度，提取调用对象的一个子字符串。

## 显示 8.8 回文测试程序（第 1 部分，共 3 部分）

```
//Test for palindrome property.
#include <iostream>
#include <string>
#include <cctype>
using namespace std;
void swap (char& v1, char& v2);
//Interchanges the values of v1 and v2.
string reverse(const string& s);
//Returns a copy of s but with characters in reverse order.
string remove_punct(const string& s, const string& punct);
//Returns a copy of s with any occurrences of characters
//in the string punct removed.
string make_lower(const string& s);
//Returns a copy of s that has all uppercase
//characters changed to lowercase, other characters unchanged.
bool is_pal(const string& s);
//Returns true if s is a palindrome, false otherwise.
int main( )
{
    string str;
```

## 显示 8.8 回文测试程序（第 2 部分，共 3 部分）

```
21	cout << "Enter a candidate for palindrome test\n"
22		<< "followed by pressing Return.\n";
23	getline(cin, str);
24
25	if (is_pal(str))
26		cout << "\"" << str << "\" is a palindrome.";
27	else
28		cout << "\"" << str << "\" is not a palindrome.";
29
30	return 0;
31}
32
33	void swap(char& v1, char& v2)
34	{
35		char temp = v1;
36		v1 = v2;
37		v2 = temp;
38	}
39
40	string reverse(const string& s)
41	{
42		int start = 0;
43		int end = s.length();
44		string temp(s);
45
46		while (start < end)
47		{
48			end--;
49			swap(temp[start], temp[end]);
50			start++;
51		}
52
53		return temp;
54	}
55
56	//Uses <cctype> and <string>
57	string make_lower(const string& s)
58	{
59		string temp(s);
60		for (int i = 0; i < s.length(); i++)
61			temp[i] = tolower(s[i]);
62
63		return temp;
64	}
65
66	string remove_punct(const string& s, const string& punct)
67	{
68		string no_punct; //initialized to empty string
69		int s_length = s.length();
70		int punct_length = punct.length();
```

## 显示 8.8 回文测试程序（第 3 部分，共 3 部分）

```
for (int i = 0; i < s.length(); i++)
{
    string a_char = s.substr(i,1); //A one-character string
    int location = punct.find(a_char, 0);
    //Find location of successive characters
    //of src in punct.
    if (location < 0 || location >= punct.length())
        no_punct = no_punct + a_char; //a_char not in punct, so keep it
}
return no_punct;
}
//uses functions make_lower, remove_punct
bool is_pal(const string& s)
{
    string punct(" ,.;:?!\" "); //includes a blank
    string str(s);
    str = make_lower(str);
    string lower_str = remove_punct(str, punct);
    return (lower_str == reverse(lower_str));
}
```

**示例对话**

输入回文测试候选项
然后按下回车键。
Madam, I'm Adam.
"Madam, I'm Adam." 是回文。

**示例对话**

输入回文测试候选项
然后按下回车键。
Radar
"Radar" 是回文。

**示例对话**

输入回文测试候选项
然后按下回车键。
Am I a palindrome?
"Am I a palindrome?" 不是回文。

remove_punct 的前三行声明用于函数的变量。for 循环逐个遍历参数的字符，并尝试在 punct 字符串中查找它们。为此，提取一个长度为 1 的子字符串，位于 s 的每个字符位置。使用 find 成员函数确定该子字符串在 punct 字符串中的位置。如果这个单字符字符串不在 punct 字符串中，则将该单字符字符串连接到将要返回的 no_punct 字符串。

## = 和 == 对 string 和 C 字符串的处理不同

当与标准 C++ 类型 string 一起使用时，运算符 =、==、!=、<、>、<=、>= 产生的结果符合我们对字符串比较的直观概念。它们不会像与 C 字符串一起使用时那样表现异常，如我们在第 8.1 节中讨论的那样。

## 自测练习

17. 考虑以下代码：

```
string s1, s2("Hello");
cout << "Enter a line of input:\n";
cin >> s1;
if (s1 == "s2")
cout << "Equal\n";
else
cout << "Not equal\n";
```

如果对话如下开始，下一行输出将是什么？
输入一行输入：
Hello friend!

18. 以下代码产生什么输出？

```
string s1, s2("Hello");
s1 = s2;
s2[0] = 'J';
cout << s1 << " " << s2;
```

## 比较字符串对象和 C 字符串

您已经看到，C++ 会执行自动类型转换，以允许您将 C 字符串存储在类型为 string 的变量中。例如，以下代码可以正常工作：

```
char a_c_string[] = "This is my C string.";
string string_variable;
string_variable = a_c_string;
```

然而，以下代码会产生编译器错误消息：

```
a_c_string = string_variable; //ILLEGAL
```

以下代码也是非法的：

```
strcpy(a_c_string, string_variable); //ILLEGAL
```

strcpy 不能将 string 对象作为其第二个参数，并且 string 对象到 C 字符串没有自动转换，这是我们似乎无法摆脱的问题。

要获得 string 对象对应的 C 字符串，必须执行显式转换。这可以通过字符串成员函数 c_str( ) 完成。我们一直试图进行的复制的正确版本如下：

```
strcpy(a_c_string, string_variable.c_str( )); //Legal;
```

请注意，您需要使用 strcpy 函数来执行复制。成员函数 c_str( ) 返回调用 string 对象对应的 C 字符串。如前所述，赋值运算符不适用于 C 字符串。因此，以防您认为以下代码可能有效，我们应指出它也是非法的：

```
a_c_string = string_variable.c_str( ); //ILLEGAL
```

## 8.3 向量

> “好吧，我会吃掉它，”爱丽丝说，“如果它让我长大，我就能拿到钥匙；如果它让我变小，我就能从门下爬过去；所以无论如何我都能进花园……”
> LEWIS CARROLL, 《爱丽丝梦游仙境》

向量可以被视为在程序运行期间可以增长（和缩小）长度的数组。在 C++ 中，一旦程序创建了一个数组，就不能更改数组的长度。向量与数组的用途相同，只不过它们可以在程序运行期间更改长度。向量是标准 C++ 库的一部分，称为 STL（标准模板库），我们将在第 18 章中更详细地介绍。在学习本节之前，无需阅读本章的前面各节。

### 向量基础

与数组一样，向量有一个基类型，与数组一样，向量存储其基类型的一组值。然而，向量类型和向量变量声明的语法与数组的语法不同。

### 声明向量变量

您按以下方式声明基类型为 int 的向量变量 v：

```
vector<int> v;
```

表示法 vector <Base_Type> 是一个模板类，这意味着您可以为 Base_Type 插入任何类型，从而生成具有该基类型的向量类。您可以将此视为以与为数组指定基类型相同的意义为向量指定基类型。您可以使用任何类型（包括类类型）作为向量的基类型。表示法 vector <int> 是一个类名，因此将 v 声明为 vector <int> 类型的向量的前面声明包括对类 vector <int> 的默认构造函数的调用，该调用创建一个空向量对象（没有元素）。

向量元素从 0 开始索引，与数组相同。可以使用数组方括号表示法读取或更改这些元素，与数组一样。例如，以下代码更改向量 v 的第 i 个元素的值，然后输出该更改后的值。（i 是一个 int 变量。）

```
v[i] = 42;
cout << "The answer is " << v[i];
```

然而，向量对方括号表示法的这种使用存在一种与数组相同表示法不同的限制。您可以使用 v[i] 更改第 i 个元素的值。但是，您不能使用 v[i] 初始化第 i 个元素；您只能更改已经赋予某个值的元素。要第一次向向量的索引位置添加元素，通常会使用成员函数 push_back。

您按位置顺序向向量添加元素，首先在位置 0，然后是位置 1，然后是 2，依此类推。成员函数 push_back 在下一个可用位置添加一个元素。例如，以下代码向向量 sample 的元素 0、1 和 2 赋予初始值：

```
vector<double> sample;
sample.push_back(0.0);
sample.push_back(1.1);
sample.push_back(2.2);
```

向量中的元素数量称为向量的大小。可以使用成员函数 size 来确定向量中有多少个元素。例如，在执行前面显示的代码后，sample.size( ) 返回 3。您可以按以下方式输出向量 sample 中当前的所有元素：

```
for (int i = 0; i < sample.size( ); i++)
    cout << sample[i] << endl;
```

函数 size 返回 unsigned int 类型的值，而不是 int 类型的值。（unsigned int 类型仅允许非负整数值。）当需要该值为 int 类型时，此返回值应自动转换为 int 类型，但某些编译器可能会警告您在需要 int 的地方使用了 unsigned int。如果您想非常安全，可以始终应用类型转换将返回的 unsigned int 转换为 int，或者在像这个 for 循环这样的情况下，使用 unsigned int 类型的循环控制变量，如下所示：

