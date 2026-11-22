

```cpp
cout << "Enter a name \n";
cin >> name;
cout << "\n";
for(i = 0; name[i] != '\0'; i++)
    name[i] = name[i] + 1;
cout << "Encrypted name = " << name << "\n";
for(i = 0; name[i] != '\0'; i++)
    name[i] = name[i] - 1;
cout << "Decrypted name = " << name << "\n";
return 0;
}
```

### 输入-输出：

```
Enter a name
Nishchith
Encrypted name = Ojtidijuj
Decrypted name = Nishchith
```

### Explanation

在程序 9.6 中，name 被声明为字符串变量。它最多可容纳 20 个字符。它用于收集一个名称（输入）。i 被声明为 int 类型的变量，用于访问输入字符串的每个字符。在第一个 for 循环体中，将字符串中每个字符的 ASCII 值加 1，即 name[i] = name[i] + 1。结果，字符串中的每个字符都被替换为 C++ 字符集中的下一个字符。显示加密后的名称。

在第二个 for 循环体中，将字符串中每个字符的 ASCII 值减 1，即 name[i] = name[i] - 1。结果，字符串中的每个字符都被替换为 C++ 字符集中的前一个字符。结果，获得并显示原始名称。

查找字符串中字符出现次数：程序有两个输入：(a) 字符串 (b) 一个字符。我们使用 char 类型的数组来收集字符串，使用 char 类型的变量来收集字符，并保留一个计数器，在遍历字符串（从第一个字符到最后一个字符）过程中，如果字符串中的字符与给定字符匹配，则计数器加 1。

### Program 9.7 To Find the No. of Occurrences of a Character in a String

```cpp
#include <iostream.h>
#include <stdio.h>
int main(void)
{
char str[20], ch;
int i, count;
cout << "Enter a character \n";
cin >> ch;
flush(stdin);
cout << "Enter a string \n";
cin >> str;

// Finding the no. of occurrences of c in str begins
count = 0;
for(i = 0; str[i] != '\0'; i++)
    if(str[i] == ch)
        count++;
// Finding the no. of occurrences of c in str ends
cout << "No. of Occurrences of " << ch << " in " << str << " = " << count;
return 0;
}
```

### 输入-输出：

```
Enter a character
m
Enter a string
Programming
No. of Occurrences of m in Programming = 2
```

### Explanation

在程序 9.7 中，str 被声明为大小为 20 的字符串变量。它因此可以容纳 20 个字符，并用于收集一个字符串（输入）。ch 被声明为 char 类型的变量，用于收集一个字符（输入），需要查找该字符在 str 中出现的次数。i 和 count 被声明为 int 类型的变量。变量 i 用于遍历 str 中的字符，count 用于收集 ch 在 str 中出现的次数（输出）。

将字符串接受到 str 后，设置一个 for 循环来遍历字符串的每个字符。在循环体内，将字符串的每个字符与 ch 进行相等性检查。如果匹配，则变量 count 加 1。当循环退出时，变量 count 将包含给定字符串中给定字符出现的次数。

**统计字符串中大写字母、小写字母、数字和特殊字符的数量：** 程序只有一个输入，即一串字符。我们使用 char 类型的数组来收集字符串，并保留单独的计数器，在遍历字符串（从第一个字符到最后一个字符）过程中，如果字符串中的字符落在相应字符类别的范围内，则相应计数器加 1。

### Program 9.8 To Count The No. of Upper Case, Lower Case Letters, Digits and Special Characters in a String

```cpp
#include <iostream.h>
#include <ctype.h>
#include <string.h>
int main(void)
{
    char str[40];
    int uc, lc, dc, sc, length, i;
    cout << "Enter a string \n";
    cin >> str;

    lc = uc = dc = sc = 0;
    length = strlen(str);
    for(i = 0; i < length; i++)
    {
        if ((str[i] >= 'a') && (str[i] <= 'z'))
            lc++;
        else if ((str[i] >= 'A') && (str[i] <= 'Z'))
            uc++;
        else if ((str[i] >= '0') && (str[i] <= '9'))
            dc++;
        else
            sc++;
    }
    cout << "No. of Upper Case Letters = " << uc << "\n";
    cout << "No. of Lower Case Letters = " << lc << "\n";
    cout << "No. of Digits = " << dc << "\n";
    cout << "No. of Special characters = " << sc << "\n";

    return 0;
}
```

### 输入-输出：

```
Enter a string
Object_Oriented123

No. of Upper Case Letters = 2
No. of Lower Case Letters = 12
No. of Digits = 3
No. of Special characters = 1
```

### Explanation

在程序 9.8 中，`str` 被声明为大小为 40 的字符串变量。变量 `lc`、`uc`、`dc`、`sc`、`l` 和 `i` 被声明为 `int` 类型。`str` 用于收集一行文本。最多可接受 39 个字符。`l` 用于收集小写字母的数量；`uc` 用于收集大写字母的数量；`dc` 用于收集数字的数量；`sc` 用于收集给定文本行中特殊字符的数量。

首先，将一行文本接受到字符串变量 `str` 中。然后找出 `str` 的长度并将其赋给变量 `l`。`lc`、`uc`、`dc` 和 `sc` 设置为 0。`for` 循环用于遍历文本行中的每个字符。取出每个字符，使用条件 `str[i] >= 'a' && str[i] <= 'z'` 检查它是否为小写字母。如果条件为真，则 `lc` 加 1。同样，对于大写字母、数字和特殊字符，相应的变量将加 1。

查找字符串是否为回文：如果字符串及其逆序相同，则称该字符串为回文。

### 示例

"madam" 是一个回文。
字符串 "liril" 是回文的另一个示例。

### Program 9.9 To Find Out Whether a String is Palindrome or Not

```cpp
#include <iostream.h>
#include <string.h>
int main(void)
{
   char str[20];
   int i, l, flag;
   cout << "Enter a string \n";
   cin >> str;
   l = strlen(str);
   flag = 1;
   for(i = 0; i <= l/2; i++)
   {
      if ( str[i] != str[l - i - 1])
         flag = 0;
         break;
   }
   if (flag)
      cout << str << " is a palindrome \n";
   else
      cout << str << " is not a palindrome \n";
   return 0;
}
```

### 输入-输出：

First Run:
Enter a string
madam
madam is a palindrome

Second Run:
Enter a string
karan
karan is not a palindrome

### Explanation

在程序 9.9 中，str 被声明为字符串变量，用于收集一个字符串（输入）。l 和 i 被声明为 int 类型的变量。变量 i 用于扫描字符串，变量 l 用于收集字符串的长度。

将字符串接受到变量 str 后，对其进行回文属性测试。程序中负责查找 str 中的字符串是否为回文的部分如下：

```cpp
l = strlen(str);
flag = 1;
for(i = 0; i <= l/2; i++)
if ( str[i] != str[l - i - 1])
{
    flag = 0;
    break;
}
```

找出字符串的长度并将其赋给变量 l。在进入循环之前，变量 flag 被赋值为 1，并假设字符串是回文。在循环体内，第一个字符 str[0] 与最后一个字符 str[l-1] 进行比较。如果匹配，第二个字符 str[1] 与倒数第二个字符 str[l-2] 进行比较。如果它们也匹配，第三个字符 str[2] 与倒数第三个字符 str[l-3] 进行比较，如此重复，直到发现不匹配或遍历完字符串的一半，以先发生者为准。如果有任何不匹配，变量 flag 被赋值为 0 并提前退出循环。最终 flag 的值决定 str 中的字符串是否为回文。如果 flag 保持为 1，则显示字符串为“回文”。否则显示为“不是回文”。

## 9.5 字符串操作

对字符串执行最常见的操作如下：

- 1. 查找字符串的长度
- 2. 将一个字符串复制到另一个字符串
- 3. 两个字符串的连接
- 4. 比较两个字符串
- 5. 在字符串中搜索子串

所有这些操作都需要逐字符执行。现在让我们尝试理解执行这些操作所涉及的逻辑以及 C 提供的内置函数。以下程序中的每个操作都使用底层逻辑和内置函数实现。由于字符串操作内置函数在头文件 string.h 中声明，因此所有使用这些函数的程序都必须通过预处理器指令 #include 包含此文件。

### 查找字符串的长度：

字符串的长度定义为其中字符的数量，不包括空字符 ‘\0’。要查找字符串的长度，需要扫描字符串，计算字符数量直到遇到空字符。C 提供了一个名为 strlen() 的内置函数来查找字符串的长度。strlen() 的原型如下：

```cpp
int strlen(s);
```

参数 s 表示一个字符串。它可以是字符串常量或字符串变量。该函数返回一个整数值，即字符串的长度。

### 示例

```cpp
char s[20] = ( "anbfdd" );
int l;
l = strlen(s);
```

l 收集 s 的长度。

