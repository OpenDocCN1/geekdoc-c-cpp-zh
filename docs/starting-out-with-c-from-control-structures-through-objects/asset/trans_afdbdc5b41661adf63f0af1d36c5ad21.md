

## 程序 10-9

```cpp
// This program uses the return value of strcmp to
// alphabetically sort two strings entered by the user.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   // Two arrays to hold two strings.
   const int NAME_LENGTH = 30;
   char name1[NAME_LENGTH], name2[NAME_LENGTH];

   // Read two strings.
   cout << "Enter a name (last name first): ";
   cin.getline(name1, NAME_LENGTH);
   cout << "Enter another name: ";
   cin.getline(name2, NAME_LENGTH);

   // Print the two strings in alphabetical order.
   cout << "Here are the names sorted alphabetically:\n";
   if (strcmp(name1, name2) < 0)
   {
      cout << name1 << endl << name2 << endl;
   }
   else if (strcmp(name1, name2) > 0)
   {
      cout << name2 << endl << name1 << endl;
   }
   else
      cout << "You entered the same name twice!\n";

   return 0;
}
```

### 程序输出，示例输入以粗体显示

Enter a name (last name first): **史密斯，理查德 [回车]**
Enter another name: **琼斯，约翰 [回车]**
Here are the names sorted alphabetically:
Jones, John
Smith, Richard

表 10-3 总结了我们讨论过的 C 字符串处理函数。列出的所有函数都需要 cstring 头文件。

## 表 10-3

| Function | Description |
| :--- | :--- |
| strlen | 接受一个 C 字符串或指向 C 字符串的指针作为参数。返回 C 字符串的长度（不包括空终止符。）<br>_示例用法：_ `len = strlen(name);` |
| strcat | 接受两个 C 字符串或指向两个 C 字符串的指针作为参数。该函数将第二个字符串的内容追加到第一个 C 字符串。（第一个字符串被修改，第二个字符串保持不变。）<br>_示例用法：_ `strcat(string1, string2);` |
| strcpy | 接受两个 C 字符串或指向两个 C 字符串的指针作为参数。该函数将第二个 C 字符串复制到第一个 C 字符串。第二个 C 字符串保持不变。<br>示例用法: `strcpy(string1, string2);` |
| strncat | 接受两个 C 字符串或指向两个 C 字符串的指针，以及一个整数参数。第三个参数（整数）指示从第二个 C 字符串复制到第一个 C 字符串的最大字符数。<br>示例用法: `strncat(string1, string2, n);` |
| strncpy | 接受两个 C 字符串或指向两个 C 字符串的指针，以及一个整数参数。第三个参数（整数）指示从第二个 C 字符串复制到第一个 C 字符串的最大字符数。如果它小于 `string2` 的长度，则空终止符不会自动追加到 `string1`。如果 `n` 大于 `string2` 的长度，则 `string1` 将用 `'\0'` 字符填充。<br>示例用法: `strncpy(string1, string2, n);` |
| strcmp | 接受两个 C 字符串或指向两个 C 字符串的指针作为参数。如果 `string1` 和 `string2` 相同，该函数返回 0。如果 `string1` 在字母顺序上大于 `string2`，它返回一个负数。如果 `string2` 在字母顺序上小于 `string1`，它返回一个正数。<br>示例用法: `if (strcmp(string1, string2))` |
| strstr | 接受两个 C 字符串或指向两个 C 字符串的指针作为参数。在 `string1` 中查找 `string2` 的第一次出现。如果找到 `string2` 的出现，该函数返回指向它的指针。否则，它返回一个 NULL 指针（地址 0）。<br>示例用法: `cout << strstr(string1, string2);` |

## 检查点

10.6 对以下每个函数编写简短描述：

- strlen
- strcat
- strcpy
- strncat
- strncpy
- strcmp
- strstr

10.7 以下程序段将显示什么？

```cpp
char dog[] = "Fido";
cout << strlen(dog) << endl;
```

10.8 以下程序段将显示什么？

```cpp
char string1[16] = "Have a ";
char string2[9] = "nice day";
strcat(string1, string2);
cout << string1 << endl;
cout << string2 << endl;
```

- 10.9 编写一条语句，将字符串“Beethoven”复制到数组 composer 中。

- 10.10 完成后，以下程序骨架将在数组 place 中查找字符串“Windy”。如果 place 包含“Windy”，程序将显示消息“Windy found。”否则，它将显示“Windy not found。”

```cpp
#include <iostream>
// include any other necessary header files
using namespace std;
int main()
{
    char place[] = "The Windy City";
    // Complete the program. It should search the array place
    // for the string "Windy" and display the message "Windy
    // found" if it finds the string. Otherwise, it should
    // display the message "Windy not found."
    return 0;
}
```

## 10.5 C 字符串/数值转换函数

> **概念：** C++ 库提供了将数字的 C 字符串表示形式转换为数值数据类型以及反之的函数。这些函数需要包含 `cstdlib` 头文件。

存储为字符串的数字与存储为数值的数字之间存在很大差异。字符串“26792”实际上不是数字，而是表示数字各个位数的一系列 ASCII 代码。它占用六个字节的内存（包括空终止符）。因为它不是实际数字，除非先将其转换为数值，否则无法对其进行数学运算。

C++ 库中存在多个函数，用于将数字的 C 字符串表示形式转换为数值，反之亦然。表 10-4 显示了其中一些函数。请注意，所有这些函数都需要 `cstdlib` 头文件。

## 表 10-4

| Function | Description |
| :--- | :--- |
| `atoi` | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为整数并返回该值。<br>*示例用法：* `num = atoi("4569");` |
| `atol` | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为长整数并返回该值。<br>*示例用法：* `lnum = atol("500000");` |
| `atof` | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为双精度浮点数并返回该值。<br>*示例用法：* `fnum = atof("3.14159");` |
| `itoa` | 将整数转换为 C 字符串。* 第一个参数 `value` 是整数。结果将存储在第二个参数 `string` 指向的位置。第三个参数 `base` 是一个整数。它指定转换后的整数应以何种进制表示（8 = 八进制，10 = 十进制，16 = 十六进制，等等）。<br>*示例用法：* `itoa(value, string, base);` |

*并非所有编译器都支持 `itoa` 函数。

## atoi 函数

atoi 函数将字符串转换为整数。它接受一个 C 字符串参数并返回转换后的整数值。以下是使用示例：

```cpp
int num;
num = atoi("1000");
```

在这些语句中，atoi 将字符串“1000”转换为整数 1000。一旦变量 num 被赋予此值，它就可以用于数学运算或任何需要数值的任务。

## atol 函数

atol 函数的工作方式与 atoi 相同，只是返回值是长整数。以下是示例：

```cpp
long bigNum;
bigNum = atol("500000");
```

## atof 函数

atof 函数接受一个 C 字符串参数并将其转换为双精度浮点数。返回数值型双精度浮点数，如下所示：

```cpp
double num;
num = atof("12.67");
```

虽然 atof 函数返回 double，但你仍然可以使用它将 C 字符串转换为 float。例如，请查看以下代码。

```cpp
float x;
x = atof("3.4");
```

atof 函数将字符串“3.4”转换为双精度浮点数值 3.4。因为 3.4 在 float 的范围内，所以可以将其存储在 float 变量中而不会丢失数据。

![](img/cb50af9c16179642c9b2f83307a76847_591_0.png)

> **注意：** 如果将无法转换为数值的字符串传递给这些函数中的任何一个，则其行为由 C++ 定义为未定义。然而，许多编译器会执行转换过程，直到遇到无效字符为止。例如，atoi(“123x5”) 可能返回整数 123。如果这些函数无法成功转换其参数，则可能返回 0。

## itoa 函数

itoa 函数与 atoi 类似，但其工作方向相反。它将数值型整数转换为整数的字符串表示形式。itoa 函数接受三个参数：要转换的整数值、指向要存储字符串的内存位置的指针，以及表示转换后值的进制的数字。以下是示例：

```cpp
const int SIZE = 10;
char numArray[SIZE];
itoa(1200, numArray, SIZE);
cout << numArray << endl;
```

