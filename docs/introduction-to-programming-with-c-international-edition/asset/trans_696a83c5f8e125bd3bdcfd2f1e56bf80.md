

你知道选择排序的工作原理。现在的任务是在 C++ 中实现它。对于初学者来说，第一次尝试就开发出一个完整的解决方案是很困难的。你可以先编写第一次迭代的代码，在列表中找到最小的元素并将其与第一个元素交换，然后观察第二次迭代、第三次迭代等等会有什么不同。所给的洞见将使你能够编写一个概括所有迭代的循环。

解决方案可以如下描述：

```
for (int i = 0; i < listSize - 1; i++)
{
    select the smallest element in list[i..listSize-1];
    swap the smallest with list[i], if necessary;
    // list[i] is in its correct position.
    // The next iteration apply on list[i+1..listSize-1]
}
```

## 清单 7.11 SelectionSort.cpp

```
void selectionSort(double list[], int listSize)
{
    for (int i = 0; i < listSize - 1; i++)
    {
        // Find the minimum in the list[i..listSize-1]
        double currentMin = list[i];
        int currentMinIndex = i;

        for (int j = i + 1; j < listSize; j++)
        {
            if (currentMin > list[j])
            {
                currentMin = list[j];
                currentMinIndex = j;
            }
        }

        // Swap list[i] with list[currentMinIndex] if necessary;
        if (currentMinIndex != i)
        {
            list[currentMinIndex] = list[i];
            list[i] = currentMin;
        }
    }
}
```

selectionSort(double list[], int listSize) 函数对任意 double 元素数组进行排序。该函数使用嵌套 for 循环实现。外层循环（带有循环控制变量 i）（第 3 行）会进行迭代，以在列表中找到最小的元素，该元素范围从 list[i] 到 list[listSize - 1]，并将其与 list[i] 交换。变量 i 初始为 0。外层循环每迭代一次，list[i] 就处于正确的位置。最终，所有元素都被放置在正确的位置；因此，整个列表已排序。为了更好地理解此函数，请使用以下语句对其进行跟踪：

```
double list[] = {1, 9, 4.5, 6.6, 5.7, -4.5};
selectionSort(list, 6);
```

- 7.15 以图 7.6 为例，展示如何应用二分查找方法在列表 {2, 4, 7, 10, 11, 45, 50, 59, 60, 66, 69, 70, 79} 中搜索键 10 和键 12。
- 7.16 以图 7.8 为例，展示如何应用选择排序方法对 {3, 4, 5, 3, 5, 2, 2, 1, 9, 2} 进行排序。
- 7.17 如何修改清单 7.11 中的 selectionSort 函数以按降序排列数字？

## 7.11 C-字符串

> C-字符串是以空终止符字符 `'\0'` 结尾的字符数组。你可以使用 C++ 库中的 C-字符串函数来处理 C-字符串。

> C-字符串在 C 语言中很流行，但在 C++ 中已被更强大、更方便、更实用的 string 类型所取代。出于这个原因，本书中使用在第 4 章介绍的 string 类型来处理字符串。在本节中介绍 C-字符串的目的是提供使用数组的额外示例和练习，并使你能够处理传统的 C 程序。

C-字符串是以空终止符 `'\0'` 结尾的字符数组，它指示字符串在内存中终止的位置。回顾一下，以反斜杠符号 `\` 开头的字符是第 4.3.3 节“特殊字符的转义序列”中的转义序列。符号 `\n` 和 `\0`（零）共同表示一个字符。这个字符是 ASCII 表中的第一个字符。

每个字符串字面量都是一个 C-字符串。你可以声明一个用字符串字面量初始化的数组。例如，以下语句创建一个包含字符 'D'、'a'、'l'、'l'、'a'、's' 和 `'\0'` 的 C-字符串数组，如图 7.9 所示。

```cpp
char city[7] = "Dallas";
```

| 'D' | 'a' | 'l' | 'l' | 'a' | 's' | '\0' |
|---|---|---|---|---|---|---|
| city[0] | city[1] | city[2] | city[3] | city[4] | city[5] | city[6] |

图 7.9 字符数组可以用 C-字符串初始化。

请注意，数组的大小是 7，数组中的最后一个字符是 `'\0'`。C-字符串和字符数组之间存在微妙的差别。例如，以下两条语句不同：

```cpp
char city1[] = "Dallas"; // C-string
char city2[] = {'D', 'a', 'l', 'l', 'a', 's'}; // Not a C-string
```

第一条语句是 C-字符串，第二条语句只是一个字符数组。前者包含最后一个空终止符，共有 7 个字符；后者有 6 个字符。

### 7.11.1 C-字符串的输入和输出

输出 C-字符串很简单。假设 s 是一个 C-字符串数组。要将其显示到控制台，只需使用

```cpp
cout << s;
```

你可以像读取数字一样从键盘读取 C-字符串。例如，请考虑以下代码：

```
char city[7];
cout << "Enter a city: ";
cin >> city; // Read to array city
cout << "You entered " << city << endl;
```

当将字符串读入数组时，请务必为空终止符字符留出空间。由于 `city` 的大小为 7，你的输入不应超过 6 个字符。这种读取输入的方法很简单，但存在一个问题。输入以空白字符结束。你无法读取包含空格的字符串。假设你想输入 New York；那么你必须使用替代方法。C++ 在 iostream 头文件中提供了 `cin.getline` 函数，用于将字符串读入数组。该函数的语法如下：

```
cin.getline(char array[], int size, char delimitchar)
```

当遇到分隔符字符或读取了 `size - 1` 个字符时，该函数将停止读取字符。数组中的最后一个字符保留给空终止符 (`'\0'`)。如果遇到分隔符，则会读取它但不将其存储在数组中。第三个参数 `delimitchar` 有一个默认值 (`'\n'`)。以下代码使用 `cin.getline` 函数读取字符串：

```
char city[30];
cout << "Enter a city: "; // i.e., New York
cin.getline(city, 30, '\n'); // Read to array city
cout << "You entered " << city << endl;
```

由于 `cin.getline` 函数中第三个参数的默认值是 `'\n'`，第 3 行可以替换为：

```
cin.getline(city, 30); // Read to array city
```

### 7.11.2 C-字符串函数

鉴于 C-字符串以空终止符结尾，C++ 可以利用这一事实高效地处理 C-字符串。当将 C-字符串传递给函数时，你不必传递其长度，因为可以通过从左到右计算数组中所有字符直到遇到空终止符字符来获取长度。以下是获取 C-字符串长度的函数：

```
unsigned int strlen(char s[])
{
    int i = 0;
    for ( ; s[i] != '\0'; i++);
    return i;
}
```

实际上，C++ 库中提供了 `strlen` 和其他几个函数来处理 C-字符串，如表 7.1 所示。

请注意，size_t 是 C++ 类型。对于大多数编译器，它与 `unsigned int` 相同。

所有这些函数都定义在 `cstring` 头文件中，但转换函数 `atoi`、`atof`、`atol` 和 `itoa` 定义在 `cstdlib` 头文件中。

| 函数 | 描述 |
|---|---|
| size_t strlen(char s[]) | 返回字符串的长度，即空终止符之前的字符数。 |
| strcpy(char s1[], const char s2[]) | 将字符串 s2 复制到字符串 s1。 |
| strncpy(char s1[], const char s2[], size_t n) | 将字符串 s2 的前 n 个字符复制到字符串 s1。 |
| strcat(char s1[], const char s2[]) | 将字符串 s2 追加到 s1。 |
| strncat(char s1[], const char s2[], size_t n) | 将字符串 s2 的前 n 个字符追加到字符串 s1。 |
| int strcmp(char s1[], const char s2[]) | 如果 s1 大于、等于或小于 s2（基于字符的数值代码），则返回大于 0、0 或小于 0 的值。 |
| int strncmp(char s1[], const char s2[], size_t n) | 与 strcmp 相同，但最多比较 s1 中的 n 个字符与 s2 中的字符。 |
| int atoi(char s[]) | 返回字符串的 int 值。 |
| double atof(char s[]) | 返回字符串的 double 值。 |
| long atol(char s[]) | 返回字符串的 long 值。 |
| void itoa(int value, char s[], int radix) | 根据指定的基数将整数值转换为字符串。 |

### 7.11.3 使用 strcpy 和 strncpy 复制字符串

strcpy 函数可用于将第二个参数中的源字符串复制到第一个参数中的目标字符串。目标字符串必须已分配足够的内存才能使函数正常工作。一个常见的错误是使用如下代码复制 C-字符串：

```
char city[30] = "Chicago";
city = "New York"; // Copy New York to city. Wrong!
```

要将 "New York" 复制到 city，必须使用

```
strcpy(city, "New York");
```

strncpy 函数的工作方式类似于 strcpy，但它接受第三个参数，指定要复制的字符数。例如，以下代码将前三个字符 "New" 复制到 city。

```
char city[9];
strncpy(city, "New York", 3);
```

这段代码存在一个问题。如果指定的字符数小于或等于源字符串的长度，strncpy 函数不会在目标字符串末尾追加空终止符。如果指定的字符数大于源字符串的长度，则源字符串会被复制到目标字符串，并用空终止符填充直到目标字符串末尾。strcpy 和 strncpy 都有可能越界访问数组。为确保安全复制，请在使用这些函数之前检查边界。

