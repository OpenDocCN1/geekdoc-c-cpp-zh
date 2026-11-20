

## 编程示例：猪拉丁字符串

在此编程示例中，我们编写一个程序，提示用户输入一个字符串，然后以猪拉丁形式输出该字符串。将字符串转换为猪拉丁形式的规则如下：

- 1. 如果字符串以元音字母开头，则在字符串末尾添加字符串 "-way"。例如，字符串 "eye" 的猪拉丁形式是 "eye-way"。
- 2. 如果字符串不以元音字母开头，首先在字符串末尾添加 "-"。然后每次旋转字符串一个字符；也就是说，将字符串的第一个字符移到字符串末尾，直到字符串的第一个字符变成元音字母。然后在末尾添加字符串 "ay"。例如，字符串 "There" 的猪拉丁形式是 "ere-Thay"。
- 3. 诸如 "by" 之类的字符串不含元音字母。在这种情况下，字母 y 可以被视为元音字母。因此，对于本程序，元音字母为 a、e、i、o、u、y、A、E、I、O、U 和 Y。因此，"by" 的猪拉丁形式是 "y-bay"。
- 4. 诸如 "1234" 之类的字符串不含元音字母。字符串 "1234" 的猪拉丁形式是 "1234-way"。也就是说，不含任何元音字母的字符串的猪拉丁形式是该字符串后跟字符串 "-way"。

**输入** 程序的输入是一个字符串。

**输出** 程序的输出是猪拉丁形式的字符串。

## 问题分析与算法设计

假设 str 表示一个字符串。要将 str 转换为猪拉丁形式，检查 str 的第一个字符 str[0]。如果 str[0] 是元音字母，则在 str 末尾添加 "-way"——即，str = str + "-way"。

假设 str 的第一个字符 str[0] 不是元音字母。首先，在字符串末尾添加 "-"。然后，从 str 中删除第一个字符并将其放在 str 的末尾。现在，str 的第二个字符变成了 str 的第一个字符。检查 str 的第一个字符，如果 str 的第一个字符不是元音字母，则将其移到 str 末尾，此过程重复，直到 str 的第一个字符是元音字母，或者 str 的所有字符都已处理完毕，在这种情况下 str 不包含任何元音字母。

在本程序中，我们编写一个函数 isVowel 来确定字符是否为元音字母，一个函数 rotate 将 str 的第一个字符移到 str 的末尾，以及一个函数 pigLatinString 来查找 str 的猪拉丁形式。前面的讨论转化为以下算法：

- 1. 获取 str。
- 2. 使用函数 pigLatinString 查找 str 的猪拉丁形式。
- 3. 输出 str 的猪拉丁形式。

在编写主算法之前，详细描述每个函数。

### 函数 isVowel

该函数以字符为参数，如果字符是元音字母则返回 true，否则返回 false。函数 isVowel 的定义是：

```cpp
bool isVowel(char ch)
{
    switch (ch)
    {
        case 'A':
        case 'E':
        case 'I':
        case 'O':
        case 'U':
        case 'Y':
        case 'a':
        case 'e':
        case 'i':
        case 'o':
        case 'u':
        case 'y':
            return true;
        default:
            return false;
    }
}
```

### 函数 rotate

该函数以字符串为参数，删除字符串的第一个字符，并将其放在字符串末尾。这是通过提取从位置 1（即第二个字符）开始直到字符串末尾的子串，然后添加字符串的第一个字符来完成的。新字符串作为该函数的值返回。本质上，函数 rotate 的定义是：

```cpp
string rotate(string pStr)
{
    string::size_type len = pStr.length();
    string rStr;
    rStr = pStr.substr(1, len - 1) + pStr[0];
    return rStr;
}
```

## 函数 pigLatinString

该函数以字符串 pStr 为参数，并返回 pStr 的猪拉丁形式。假设 pStr 表示要转换为其猪拉丁形式的字符串。有三种可能的情况：pStr[0] 是元音字母，pStr 包含元音字母且 pStr 的第一个字符不是元音字母，或者 pStr 不包含任何元音字母。假设 pStr[0] 不是元音字母。将 pStr 的第一个字符移到 pStr 的末尾。此过程重复，直到 pStr 的第一个字符变成元音字母，或者 pStr 的所有字符都已检查完毕，在这种情况下 pStr 不包含任何元音字母。此讨论转化为以下算法：

- 1. 如果 pStr[0] 是元音字母，则在 pStr 末尾添加 "-way"。
- 2. 假设 pStr[0] 不是元音字母。
- 3. 将 pStr 的第一个字符移到 pStr 的末尾。pStr 的第二个字符变成 pStr 的第一个字符。现在 pStr 可能包含元音字母，也可能不包含。我们使用一个 bool 变量 foundVowel，如果 pStr 包含元音字母则将其设置为 true，否则设置为 false。
    - a. 假设 len 表示 pStr 的长度。
    - b. 将 foundVowel 初始化为 false。
    - c. 如果 pStr[0] 不是元音字母，则通过调用函数 rotate 将 pStr[0] 移到 pStr 的末尾。
    - d. 重复步骤 b，直到 pStr 的第一个字符变成元音字母，或者 pStr 的所有字符都已检查完毕。
- 4. 将 pStr 转换为猪拉丁形式。
- 5. 返回 pStr。

函数 pigLatinString 的定义是：

```cpp
string pigLatinString(string pStr)
{
    string::size_type len;
    bool foundVowel;
    string::size_type counter;
    if (isVowel(pStr[0]))        //Step 1
        pStr = pStr + "-way";    //Step 2
    else
    {
        pStr = pStr + '-';       //Step 3
        pStr = rotate(pStr);     //Step 3
        len = pStr.length();     //Step 3.a
        foundVowel = false;      //Step 3.b

        for (counter = 1; counter < len - 1;
             counter++)
            //Step 3.d
            if (isVowel(pStr[0]))
            {
                foundVowel = true;
                break;
            }
            else
                pStr = rotate(pStr);        //Step 3.c

        if (!foundVowel)        //Step 4
            pStr = pStr.substr(1, len) + "-way";
        else
            pStr = pStr + "ay";
    }
    return pStr;            //Step 5
}
```

## 主算法

- 1. 获取字符串。
- 2. 调用函数 pigLatinString 查找字符串的猪拉丁形式。
- 3. 输出字符串的猪拉丁形式。

## 程序清单

```cpp
//************************************************************
// Author: D.S. Malik
//
// Program: Pig Latin Strings
// This program reads a string and outputs the pig Latin form
// of the string.
//************************************************************

#include <iostream>
#include <string>

using namespace std;

bool isVowel(char ch);
string rotate(string pStr);
string pigLatinString(string pStr);

int main()
{
   string str;

   cout << "Enter a string: ";
   cin >> str;

   cout << endl;
   cout << "The pig Latin form of " << str << " is: "
        << pigLatinString(str) << endl;
   return 0;
}
//Place the definitions of the functions isVowel, rotate, and
//pigLatinString and as described previously here.
```

示例运行：在这些示例运行中，用户输入被遮阴。

示例运行 1：
Enter a string: eye
The pig Latin form of eye is: eye-way

示例运行 2：
Enter a string: There
The pig Latin form of There is: ere-Thay

示例运行 3：
Enter a string: why
The pig Latin form of why is: y-whay

示例运行 4：
Enter a string: 123456
The pig Latin form of 123456 is: 123456-way

## 快速复习

- 1. 枚举类型是一组有序值。
- 2. C++ 的保留字 enum 用于创建枚举类型。
- 3. enum 的语法是：
     enum typeName {value1, value2,...};
     其中 value1、value2,... 是标识符，且 value1 < value2 < ...
- 4. 枚举类型不允许进行算术运算。
- 5. 关系运算符可用于 enum 值。
- 6. 枚举类型值不能直接输入或输出。
- 7. 枚举类型可以按值或按引用作为参数传递给函数。
- 8. 函数可以返回枚举类型的值。
- 9. 匿名类型是指在没有任何类型名的情况下指定变量值的类型。
- 10. C++ 的保留字 typedef 用于为先前定义的数据类型创建同义词或别名。
- 11. 匿名类型不能作为参数传递给函数。
- 12. 命名空间机制是 ANSI/ISO 标准 C++ 的一项特性。
- 13. 命名空间成员通常是命名常量、变量、函数或另一个命名空间。
- 14. 命名空间成员的作用域局限于命名空间。
- 15. 在命名空间外访问命名空间成员的一种方法是在命名空间成员名称前加上命名空间名称和作用域解析运算符。
- 16. 在 C++ 中，namespace 是保留字。
- 17. 要使用命名空间机制，程序必须包含 ANSI/ISO 标准 C++ 头文件——即不带扩展名 h 的头文件。
- 18. using 语句简化了对命名空间成员的访问。
- 19. 在 C++ 中，using 是保留字。
- 20. 关键字 namespace 必须出现在 using 语句中。
- 21. 在不使用 using 语句的情况下访问命名空间成员时，命名空间名称和作用域解析运算符必须位于命名空间成员名称之前。
- 22. 要在不使用命名空间名称的情况下使用在标准头文件中声明的标识符，在包含所有必要头文件后，程序中必须出现以下语句：`using namespace std;`
- 23. 字符串是零个或多个字符的序列。
- 24. C++ 中的字符串用双引号括起来。
- 25. 要使用 string 类型，程序必须包含头文件 string。程序中使用的其他头文件应为 ANSI/ISO 标准 C++ 风格的头文件。
- 26. 赋值运算符可用于 string 类型。
- 27. 运算符 + 可用于连接两个 string 类型的值。为了使运算符 + 与 string 数据类型一起使用，+ 的一个操作数必须是 string 变量。

