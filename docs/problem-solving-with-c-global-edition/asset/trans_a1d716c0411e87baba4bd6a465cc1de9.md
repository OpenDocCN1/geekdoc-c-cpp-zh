

### 显示 8.8 回文测试程序（第 3 部分，共 3 部分）

```cpp
for (int i = 0; i < s_length; i++)
{
    string a_char = s.substr(i,1); //A one-character string
    int location = punct.find(a_char, 0);
    //Find location of successive characters
    //of src in punct.
    if (location < 0 || location >= punct_length)
    no_punct = no_punct + a_char; //a_char not in punct, so keep it
    }
return no_punct;
}
//uses functions make_lower, remove_punct
bool isPal(const string& s)
{
    string punct(".;:?!\"-"); //includes a blank
    string str(s);
    str = make_lower(str);
    string lower_str = remove_punct(str, punct);
    return (lower_str == reverse(lower_str));
}
```

### 示例对话

> 输入回文测试候选项
> 然后按回车键。
> Madam, I'm Adam.
> "Madam, I'm Adam." 是回文。

### 示例对话

> 输入回文测试候选项
> 然后按回车键。
> Radar
> "Radar" 是回文。

### 示例对话

> 输入回文测试候选项
> 然后按回车键。
> Am I a palindrome?
> "Am I a palindrome?" 不是回文。

remove_punct 的前三行声明用于该函数的变量。for 循环逐个遍历参数的字符，并尝试在 punct 字符串中查找它们。为此，提取一个长度为 1 的 s 的子字符串，对应每个字符位置。使用 find 成员函数确定该子字符串在 punct 字符串中的位置。如果这个单字符字符串不在 punct 字符串中，则将该单字符字符串连接到要返回的 no_punct 字符串。

### 字符串和 C 字符串中 = 与 == 不同

运算符 =、==、!=、<、>、<=、>=，当与标准 C++ 类型 string 一起使用时，产生的结果符合我们对字符串比较的直观概念。它们不会像与 C 字符串一起使用时那样表现不当，正如我们在第 8.1 节中讨论的那样。

## 自我测试练习

- 17. 考虑以下代码：

  ```cpp
  string s1, s2("Hello");
  cout << "Enter a line of input:\n";
  cin >> s1;
  if (s1 == s2)
      cout << "Equal\n";
  else
      cout << "Not equal\n";
  ```

  如果对话如下开始，下一行输出将是什么？

  输入一行输入：Hello friend!

- 18. 以下代码产生什么输出？

  ```cpp
  string s1, s2("Hello");
  s1 = s2;
  s2[0] = 'J';
  cout << s1 << " " << s2;
  ```

### 在 string 对象和 C 字符串之间转换

您已经看到，C++ 会执行自动类型转换，以允许您将 C 字符串存储在类型为 string 的变量中。例如，以下代码可以正常工作：

```cpp
char a_c_string[] = "This is my C string.";
string string_variable;
string_variable = a_c_string;
```

但是，以下代码会产生编译器错误消息：

```cpp
a_c_string = string_variable; // ILLEGAL
```

以下也是非法的：

```cpp
strcpy(a_c_string, string_variable); // ILLEGAL
```

strcpy 不能将 string 对象作为其第二个参数，并且 string 对象到 C 字符串没有自动转换，这是我们似乎无法摆脱的问题。

要获得与 string 对象对应的 C 字符串，必须执行显式转换。可以使用 string 成员函数 c_str( ) 来完成。我们一直尝试进行的复制的正确版本如下：

```cpp
strcpy(a_c_string, string_variable.c_str()); // Legal;
```

请注意，需要使用 strcpy 函数来进行复制。成员函数 c_str( ) 返回调用对象对应的 C 字符串。如前所述，赋值运算符不适用于 C 字符串。因此，以防您认为以下代码可能有效，我们应指出它也是非法的。

```cpp
a_c_string = string_variable.c_str(); // ILLEGAL
```

### 在字符串和数字之间转换

在 C++11 之前，字符串和数字之间的转换有点复杂，但在 C++11 中，只需调用一个函数即可。使用 stof、stod、stoi 或 stol 分别将字符串转换为 float、double、int 或 long。使用 to_string 将数值类型转换为字符串。以下示例说明了这些函数：

```cpp
int i;
double d;
string s;
i = stoi("35"); // Converts the string "35" to an integer 35
d = stod("2.5"); // Converts the string "2.5" to the double 2.5
s = to_string(d * d); // Converts the double 5.0 to a string "5.0000 "
cout << i << " " << d << " " << s << endl;
```

输出为 35 2.5 5.0000。

## 8.3 向量

> “好吧，我会吃掉它，”爱丽丝说，“如果它让我长大，我就能拿到钥匙；如果它让我变小，我就能从门下爬过去；所以无论如何我都能进入花园……”
>
> LEWIS CARROLL, 《爱丽丝梦游仙境》

向量可以被视为在程序运行期间长度可以增长（和缩小）的数组。在 C++ 中，一旦程序创建了一个数组，就无法更改数组的长度。向量的作用与数组相同，只不过它们可以在程序运行期间更改长度。向量是标准 C++ 库 STL（标准模板库）的一部分，我们将在第 18 章中更详细地介绍它。

在学习本节之前，无需阅读本章的前面部分。

### 向量基础

与数组一样，向量有一个基类型，与数组一样，向量存储其基类型的一组值。但是，向量类型和向量变量声明的语法与数组的语法不同。

您按以下方式声明基类型为 int 的向量变量 v：

声明向量变量

```cpp
vector<int> v;
```

记法 vector <Base_Type> 是一个模板类，这意味着您可以为 Base_Type 插入任何类型，这将产生具有该基类型的向量类。您可以将其视为以与为数组指定基类型相同的意义来指定向量的基类型。您可以使用任何类型（包括类类型）作为向量的基类型。记法 vector <int> 是一个类名，因此将 v 声明为 vector <int> 类型的向量的前面声明包括对类 vector <int> 的默认构造函数的调用，该调用创建一个空向量对象（没有元素）。

向量元素从 0 开始索引，与数组相同。可以使用数组方括号记法来读取或更改这些元素，就像使用数组一样。例如，以下代码更改向量 v 的第 i 个元素的值，然后输出该更改后的值。（i 是一个 int 变量。）

```cpp
v[i] = 42;
cout << "The answer is " << v[i];
```

然而，向量中方括号记法的这种使用存在一个与数组中相同记法不同的限制。您可以使用 v[i] 来更改第 i 个元素的值。但是，您不能使用 v[i] 来初始化第 i 个元素；您只能更改已经赋予某个值的元素。要首次向向量的索引位置添加元素，通常会使用成员函数 push_back。

您按位置顺序向向量添加元素，首先在位置 0，然后是位置 1，然后是 2，依此类推。成员函数 push_back 在下一个可用位置添加元素。例如，以下代码向向量 sample 的元素 0、1 和 2 赋予初始值：

```cpp
vector<double> sample;
sample.push_back(0.0);
sample.push_back(1.1);
sample.push_back(2.2);
```

在 C++11 中，我们可以像初始化数组一样初始化向量：

```cpp
vector <double> sample = {0.0, 1.1, 2.2};
```

向量中的元素数量称为向量的大小。可以使用成员函数 size 来确定向量中有多少个元素。例如，在执行前面所示的代码后，sample.size() 返回 3。您可以按以下方式输出向量 sample 中当前的所有元素：

```cpp
for (int i = 0; i < sample.size(); i++)
    cout << sample[i] << endl;
```

函数 size 返回 unsigned int 类型的值，而不是 int 类型的值。（unsigned int 类型仅允许非负整数值。）当需要 int 类型时，返回的值应自动转换为 int 类型，但某些编译器可能会警告您正在使用需要 int 类型的 unsigned int。如果您想非常安全，可以始终应用类型转换将返回的 unsigned int 转换为 int，或者在像这个 for 循环这样的情况下，使用 unsigned int 类型的循环控制变量，如下所示：

```cpp
for (unsigned int i = 0; i < sample.size(); i++)
    cout << sample[i] << endl;
```

或者，我们可以使用基于范围的 for 循环：

```cpp
for (auto i : sample)
    cout << i << endl;
```

显示 8.9 提供了一个简单的演示，说明一些基本的向量技术。

有一个向量构造函数，接受一个整数参数，并将参数给定的位置数进行初始化。例如，如果您按以下方式声明 v：

```cpp
vector<int> v(10);
```

则前十个元素初始化为 0，v.size() 将返回 10。然后可以使用 v[i] 为 i 等于 0 到 9 的值设置第 i 个元素的值。特别是，以下代码可以紧跟在声明之后：

```cpp
for (unsigned int i = 0; i < 10; i++)
    v[i] = i;
```

