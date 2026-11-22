

| Function | Description |
| :--- | :--- |
| strcpy | 接受两个 C 字符串或指向两个 C 字符串的指针作为参数。该函数将第二个 C 字符串复制到第一个 C 字符串。第二个 C 字符串保持不变。示例用法：strcpy(string1, string2); |
| strncat | 接受两个 C 字符串或指向两个 C 字符串的指针，以及一个整数参数。第三个参数（整数）表示从第二个 C 字符串复制到第一个 C 字符串的最大字符数。示例用法：strncat(string1, string2, n); |
| strncpy | 接受两个 C 字符串或指向两个 C 字符串的指针，以及一个整数参数。第三个参数（整数）表示从第二个 C 字符串复制到第一个 C 字符串的最大字符数。如果 n 小于 string2 的长度，则空终止符不会自动追加到 string1。如果 n 大于 string2 的长度，string1 将用 '0' 字符填充。示例用法：strncpy(string1, string2, n); |
| strcmp | 接受两个 C 字符串或指向两个 C 字符串的指针作为参数。如果 string1 和 string2 相同，则该函数返回 0。如果 string2 在字母顺序上大于 string1，则返回负数。如果 string2 在字母顺序上小于 string1，则返回正数。示例用法：if (strcmp(string1, string2)) |
| strstr | 接受两个 C 字符串或指向两个 C 字符串的指针作为参数。在 string1 中搜索 string2 的第一次出现。如果找到 string2 的出现，则该函数返回指向它的指针。否则，返回 nullptr（地址 0）。示例用法：cout << strstr(string1, string2); |

## Checkpoint

- 6 为以下每个函数编写简短描述：
  - strlen
  - strcat
  - strcpy
  - strcmp
  - strncpy
  - strcmp
  - strstr

- 7 以下程序段将显示什么？

  ```cpp
  char dog[] = "Fido";
  cout << strlen(dog) << endl;
  ```

- 8 以下程序段将显示什么？

  ```cpp
  char string1[16] = "Have a ";
  char string2[9] = "nice day";
  strcat(string1, string2);
  cout << string1 << endl;
  cout << string2 << endl;
  ```

- 9 编写一条语句，将字符串“Beethoven”复制到数组 composer 中。

- 10 完成后，以下程序骨架将在数组 place 中搜索字符串“Windy”。如果 place 包含“Windy”，程序将显示消息“Windy found.”。否则，它将显示“Windy not found.”。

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

## 5 C-字符串/数值转换函数

**概念：** C++ 库提供将数字的 C 字符串表示转换为数值数据类型以及反之的函数。

将数字存储为字符串与存储为数值之间存在很大差异。字符串“26792”实际上不是数字，而是表示数字各个位数的一系列 ASCII 代码。它使用六个字节的内存（包括空终止符）。因为它不是实际数字，除非首先将其转换为数值，否则无法对其执行数学运算。

C++ 库中存在多个用于将数字的 C 字符串表示转换为数值的函数。表 4 列出了其中一些。请注意，所有这些函数都需要 cstdlib 头文件。

| Function | Description |
| :--- | :--- |
| atoi | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为整数并返回该值。示例用法：int num = atoi("4569"); |
| atol | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为长整数并返回该值。示例用法：long lnum = atol("500000"); |
| atof | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为 double 并返回该值。示例用法：double fnum = atof("3.14159"); |

### atoi 函数

atoi 函数将字符串转换为整数。它接受一个 C 字符串参数并返回转换后的整数值。以下是使用示例：

```cpp
int num;
num = atoi("1000");
```

在这些语句中，atoi 将字符串 "1000" 转换为整数 1000。一旦变量 num 被赋予此值，它就可以用于数学运算或任何需要数值的任务。

### atol 函数

atol 函数的工作方式与 atoi 相同，只是返回值是长整数。以下是示例：

```cpp
long bigNum;
bigNum = atol("500000");
```

### atof 函数

atof 函数接受一个 C 字符串参数并将其转换为 double。返回数值 double 值，如下所示：

```cpp
double num;
num = atof("12.67");
```

虽然 atof 函数返回 double，但你仍然可以使用它将 C 字符串转换为 float。例如，查看以下代码。

```cpp
float x;
x = atof("3.4");
```

atof 函数将字符串 "3.4" 转换为 double 值 3.4。因为 3.4 在 float 的范围内，它可以存储在 float 变量中而不会丢失数据。

**注意：** 如果将无法转换为数值的字符串传递给这些函数中的任何一个，则 C++ 未定义该函数的行为。但是，许多编译器会执行转换过程，直到遇到无效字符为止。例如，atoi("123x5") 可能返回整数 123。如果这些函数无法成功转换其参数，则可能返回 0。

### to_string 函数

C++ 11 引入了一个名为 to_string 的函数，用于将数值转换为字符串对象。表 5 列出了 to_string 函数的九个重载版本。请注意，to_string 函数需要包含 string 头文件。

函数的每个版本都接受一个数值数据类型的参数，并返回将该参数转换为字符串对象后的值。以下是示例：

```cpp
int number = 99;
string output = to_string(number);
```

| Function | Description |
| :--- | :--- |
| `to_string(int value);` | 接受一个 int 参数并将该参数转换为字符串对象。 |
| `to_string(long value);` | 接受一个 long 参数并将该参数转换为字符串对象。 |
| `to_string(long long value);` | 接受一个 long long 参数并将该参数转换为字符串对象。 |
| `to_string(unsigned value);` | 接受一个 unsigned 参数并将该参数转换为字符串对象。 |
| `to_string(unsigned long value);` | 接受一个 unsigned long 参数并将该参数转换为字符串对象。 |
| `to_string(unsigned long long value);` | 接受一个 unsigned long long 参数并将该参数转换为字符串对象。 |
| `to_string(float value);` | 接受一个 float 参数并将该参数转换为字符串对象。 |
| `to_string(double value);` | 接受一个 double 参数并将该参数转换为字符串对象。 |
| `to_string(long double value);` | 接受一个 long double 参数并将该参数转换为字符串对象。 |

第一条语句将 number 变量（int 类型）初始化为值 99。在第二条语句中，number 变量作为参数传递给 to_string 函数。to_string 函数返回值“99”，该值被赋给 output 变量。

以下是另一个示例：

```cpp
double number = 3.14159;
cout << to_string(number) << endl;
```

第一条语句将 number 变量（double 类型）初始化为值 3.14159。在第二条语句中，number 变量作为参数传递给 to_string 函数，函数返回值“3.14159”并在屏幕上显示。

现在让我们来看看程序 10，它使用字符串转数值转换函数 atoi。它允许用户输入一系列值，或输入字母 Q 或 q 退出。然后计算并显示数字的平均值。

### 程序 10

```cpp
// This program demonstrates the strcmp and atoi functions.
#include <iostream>
#include <cctype> // For tolower
#include <cstring> // For strcmp
#include <cstdlib> // For atoi
using namespace std;
```

（程序继续）

