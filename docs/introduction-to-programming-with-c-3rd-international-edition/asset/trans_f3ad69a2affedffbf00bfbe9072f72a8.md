
你可以像读取数字一样从键盘读取 C 字符串。例如，请考虑以下代码：

```cpp
char city[7];
cout << "Enter a city: ";
cin >> city; // Read to array city
cout << "You entered " << city << endl;
```

当你将字符串读入数组时，请务必为空终止符字符留出空间。由于 city 的大小为 7，你的输入不应超过 6 个字符。这种读取输入的方法很简单，但存在一个问题。输入以空白字符结束。你无法读取包含空格的字符串。假设你想输入 New York；那么你必须使用替代方法。C++ 在 iostream 头文件中提供了 cin.getline 函数，它将字符串读入数组。该函数的语法如下：

```cpp
cin.getline(char array[], int size, char delimiterChar)
```

当遇到分隔符或已读取 size - 1 个字符时，函数将停止读取字符。数组中的最后一个字符保留给空终止符 ('\0')。如果遇到分隔符，它会被读取但不会存储在数组中。第三个参数 delimiterChar 的默认值为 ('\n')。以下代码使用 cin.getline 函数读取字符串：

```cpp
char city[30];
cout << "Enter a city: ";
cin.getline(city, 30, '\n'); // i.e., New York
cout << "You entered " << city << endl;
```

由于 cin.getline 函数中第三个参数的默认值为 '\n'，第 3 行可以替换为：

```cpp
cin.getline(city, 30); // Read to array city
```

## 7.11.2 C 字符串函数

鉴于 C 字符串以空终止符结尾，C++ 可以利用这一事实高效处理 C 字符串。当你将 C 字符串传递给函数时，不必传递其长度，因为可以通过从左到右计算数组中所有字符直到遇到空终止符字符来获取长度。以下是获取 C 字符串长度的函数：

```cpp
unsigned int strlen(char s[])
{
    int i = 0;
    for ( ; s[i] != '\0'; i++);
    return i;
}
```

实际上，C++ 库中提供了 strlen 和其他几个函数用于处理 C 字符串，如表 7.1 所示。

> **注意**
> size_t 是 C++ 类型。对于大多数编译器，它与 unsigned int 相同。

所有这些函数都定义在 cstring 头文件中，但转换函数 atoi、atof、atol 和 itoa 定义在 cstdlib 头文件中。

| 函数 | 描述 |
|---|---|
| size_t strlen(char s[]) | 返回字符串的长度，即空终止符之前的字符数。 |
| strcpy(char s1[], const char s2[]) | 将字符串 s2 复制到字符串 s1。 |
| strncpy(char s1[], const char s2[], size_t n) | 将字符串 s2 中的前 n 个字符复制到字符串 s1。 |
| strcat(char s1[], const char s2[]) | 将字符串 s2 追加到 s1。 |
| strncat(char s1[], const char s2[], size_t n) | 将字符串 s2 中的前 n 个字符追加到 s1。 |
| int strcmp(char s1[], const char s2[]) | 如果 s1 大于、等于或小于 s2，则根据字符的数值代码返回大于 0、0 或小于 0 的值。 |
| int strncmp(char s1[], const char s2[], size_t n) | 与 strcmp 相同，但最多比较 s1 中的 n 个字符与 s2 中的字符。 |
| int atoi(char s[]) | 返回字符串的 int 值。 |
| double atof(char s[]) | 返回字符串的 double 值。 |
| long atol(char s[]) | 返回字符串的 long 值。 |
| void itoa(int value, char s[], int radix) | 根据指定的基数将整数值转换为字符串。 |

## 7.11.3 使用 strcpy 和 strncpy 复制字符串

函数 strcpy 可用于将第二个参数中的源字符串复制到第一个参数中的目标字符串。目标字符串必须已分配足够的内存才能使函数正常工作。一个常见的错误是使用如下代码复制 C 字符串：

```cpp
char city[30] = "Chicago";
city = "New York"; // Copy New York to city. Wrong!
```

要将 "New York" 复制到 city，必须使用

```cpp
strcpy(city, "New York");
```

strncpy 函数的工作方式与 strcpy 类似，但它接受第三个参数，指定要复制的字符数。例如，以下代码将前三个字符 "New" 复制到 city。

```cpp
char city[9];
strncpy(city, "New York", 3);
```

此代码存在一个问题。如果指定的字符数小于或等于源字符串的长度，strncpy 函数不会向目标字符串追加空终止符。如果指定的字符数大于源字符串的长度，则源字符串会被复制到目标字符串，并用空终止符填充直到目标字符串的末尾。strcpy 和 strncpy 都有可能越界数组。为了确保安全复制，请在使用这些函数之前检查边界。

## 7.11.4 使用 strcat 和 strncat 连接字符串

函数 `strcat` 可用于将第二个参数中的字符串追加到第一个参数中的字符串。为了使函数正常工作，第一个字符串必须已分配足够的内存。例如，以下代码可以正常将 `s2` 追加到 `s1`。

```cpp
char s1[7] = "abc";
char s2[4] = "def";
strcat(s1, s2);
cout << s1 << endl; // The printout is abcdef
```

但是，以下代码无法工作，因为没有空间将 `s2` 添加到 `s1`。

```cpp
char s1[4] = "abc";
char s2[4] = "def";
strcat(s1, s2);
```

`strncat` 函数的工作方式与 `strcat` 类似，但它接受第三个参数，指定要从目标字符串与源字符串连接的字符数。例如，以下代码将前三个字符 "ABC" 连接到 `s`：

```cpp
char s[9] = "abc";
strncat(s, "ABCDEF", 3);
cout << s << endl; // The printout is abcABC
```

`strcat` 和 `strncat` 都有可能越界数组。为了确保安全连接，请在使用这些函数之前检查边界。

## 7.11.5 使用 strcmp 比较字符串

函数 `strcmp` 可用于比较两个字符串。如何比较两个字符串？你根据它们的数值代码比较对应的字符。大多数编译器对字符使用 ASCII 代码。如果 `s1` 等于 `s2`，函数返回 0；如果 `s1` 小于 `s2`，返回小于 0 的值；如果 `s1` 大于 `s2`，返回大于 0 的值。例如，假设 `s1` 是 "abc"，`s2` 是 "abg"，且 `strcmp(s1, s2)` 返回一个负值。`s1` 和 `s2` 中的前两个字符（a 对 a）进行比较。因为它们相等，所以比较第二对字符（b 对 b）。因为它们也相等，所以比较第三对字符（c 对 g）。由于字符 `c` 小于 `g`，比较返回一个负值。返回的确切值取决于编译器。Visual C++ 和 GNU 编译器返回 -1，但 Borland C++ 编译器返回 -4，因为字符 `c` 比 `g` 小 4。

以下是使用 `strcmp` 函数的示例：

```cpp
char s1[] = "Good morning";
char s2[] = "Good afternoon";
if (strcmp(s1, s2) > 0)
cout << "s1 is greater than s2" << endl;
else if (strcmp(s1, s2) == 0)
cout << "s1 is equal to s2" << endl;
else
cout << "s1 is less than s2" << endl;
```

它显示 `s1 is greater than s2`。

`strncmp` 函数的工作方式与 `strcmp` 类似，但它接受第三个参数，指定要比较的字符数。例如，以下代码比较两个字符串中的前四个字符。

```cpp
char s1[] = "Good morning";
char s2[] = "Good afternoon";
cout << strncmp(s1, s2, 4) << endl;
```

它显示 0。

## 7.11.6 字符串与数字之间的转换

函数 atoi 可用于将 C 字符串转换为 int 类型的整数，函数 atol 可用于将 C 字符串转换为 long 类型的整数。例如，以下代码将数值字符串 s1 和 s2 转换为整数：

```cpp
char s1[] = "65";
char s2[] = "4";
cout << atoi(s1) + atoi(s2) << endl;
```

它显示 69。

函数 atof 可用于将 C 字符串转换为浮点数。例如，以下代码将数值字符串 s1 和 s2 转换为浮点数：

```cpp
char s1[] = "65.5";
char s2[] = "4.4";
cout << atof(s1) + atof(s2) << endl;
```

它显示 69.9。

函数 itoa 可用于根据指定的基数将整数转换为 C 字符串。例如，以下代码

```cpp
char s1[15];
char s2[15];
char s3[15];
itoa(100, s1, 16);
itoa(100, s2, 2);
itoa(100, s3, 10);
cout << "The hex number for 100 is " << s1 << endl;
cout << "The binary number for 100 is " << s2 << endl;
cout << "s3 is " << s3 << endl;
```

显示

100 的十六进制数是 64
100 的二进制数是 1100100
s3 是 100

请注意，某些 C++ 编译器可能不支持 itoa 函数。

### 7.18 以下数组有什么区别？

```cpp
char s1[] = {'a', 'b', 'c'};
char s2[] = "abc";
```

### 7.19 假设 s1 和 s2 定义如下：

```cpp
char s1[] = "abc";
char s2[] = "efg";
```

以下表达式/语句是否正确？

- a. s1 = "good"
- b. s1 < s2
