

## 12.5 位集

位集模拟固定大小的位或布尔值数组。它们用于管理标志集，其中变量可以表示任何标志组合。C 和旧式 C++ 程序通常使用 long 类型表示位数组，并使用位运算符（如 &、| 和 ~）对其进行操作。类 bitset 的优势在于位集可以包含任意数量的位，并提供了额外的操作。例如，你可以赋值单个位，并可以将位集读写为 0 和 1 的序列。

请注意，你不能更改位集中的位数。位数是模板参数。如果你需要一个容器来存储可变数量的位或布尔值，可以使用类 vector<bool>（在第 7.3.6 节，第 281 页中描述）。

类 bitset 定义在头文件 <bitset> 中：

```
#include <bitset>
namespace std {
template <size_t Bits>
class bitset;
}
```

在这种情况下，模板参数不是类型，而是一个无符号整数值（有关此语言特性的详细信息，请参见第 3.2 节，第 33 页）。

具有不同模板实参的模板是不同的类型。你只能比较和组合位数相同的位集。

### C++11 中的最近更改

C++98 规定了位集的几乎所有功能。以下是 C++11 添加的最重要功能列表：

- 位集现在可以由字符串字面量初始化（请参见第 12.5.1 节，第 653 页）。
- 现在，与数值之间的转换支持 unsigned long long 类型。为此，引入了 to_ullong()（请参见第 12.5.1 节，第 653 页）。
- 现在，与字符串之间的转换允许你指定解释为设置位和未设置位的字符。
- 现在提供了成员 all() 来检查是否所有位都已设置。
- 为了在无序容器中使用位集，提供了默认哈希函数（请参见第 7.9.2 节，第 363 页）。

### 12.5.1 使用位集的示例

### 将位集用作标志集

第一个示例演示了如何使用位集来管理一组标志。每个标志都有一个由枚举类型定义的值。枚举类型的值用作位集中位的位置。特别是，位表示颜色。因此，每个枚举值定义一种颜色。通过使用位集，你可以管理可能包含任何颜色组合的变量：

```
// contadapt/bitset1.cpp

#include <bitset>
#include <iostream>
#include <string>
using namespace std;

int main()
{
    // enumeration type for the bits
    // - each bit represents a color
    enum Color { red, yellow, green, blue, white, black, ...,
                 numColors };

    // create bitset for all bits/colors
    bitset<numColors> usedColors;

    // set bits for two colors
    usedColors.set(red);
    usedColors.set(blue);

    // print some bitset data
    cout << "bitfield of used colors: " << usedColors << endl;
    cout << "number of used colors: " << usedColors.count() << endl;
    cout << "bitfield of unused colors: " << ~usedColors << endl;

    // if any color is used
    if (usedColors.any()) {
        // loop over all colors
        for (int c = 0; c < numColors; ++c) {
            // if the actual color is used
            if (usedColors[(Color)c]) {
                ...
            }
        }
    }
}
```

### 将位集用于带有二进制表示的 I/O

位集的一个有用功能是能够将整数值转换为位序列，反之亦然。这只需创建一个临时位集即可完成：

```cpp
// contadapt/bitset2.cpp
#include <bitset>
#include <iostream>
#include <string>
#include <limits>
using namespace std;

int main()
{
    // print some numbers in binary representation
    cout << "267 as binary short: "
         << bitset<numeric_limits<unsigned short>::digits>(267)
         << endl;

    cout << "267 as binary long: "
         << bitset<numeric_limits<unsigned long>::digits>(267)
         << endl;

    cout << "10,000,000 with 24 bits: "
         << bitset<24>(1e7) << endl;

    // write binary representation into string
    string s = bitset<42>(12345678).to_string();
    cout << "12,345,678 with 42 bits: " << s << endl;

    // transform binary representation into integral number
    cout << "\"1000101011\" as number: "
         << bitset<100>("1000101011").to_ullong() << endl;
}
```

根据 short 和 long long 的位数，程序可能会产生以下输出：

```
267 as binary short: 0000000100001011
267 as binary long: 00000000000000000000000100001011
10,000,000 with 24 bits: 001010001001010010000000
12,345,678 with 42 bits: 0000000000000000001011110011000100010101110
"1000101011" as number: 555
```

在此示例中，以下表达式将 267 转换为具有 unsigned short 类型位数的位集（有关数值限制的讨论，请参见第 5.3 节，第 116 页）：

```
bitset<numeric_limits<unsigned short>::digits>(267)
```

位集的输出运算符将位打印为字符 0 和 1 的序列。

你可以直接输出位集，或将其值用作字符串：

```
string s = bitset<42>(12345678).to_string();
```

请注意，在 C++11 之前，你必须编写

```
string s = bitset<42>(12345678).to_string<char,char_traits<char>,
allocator<char> >();
```

此处是因为 to_string() 是成员模板，并且未为模板参数定义默认值。

同样，以下表达式将二进制字符序列转换为位集，to_ullong() 为其生成整数值：

```
bitset<100>("1000101011")
```

请注意，位集中的位数应小于 sizeof(unsigned long long)。

原因是当位集的值无法表示为 unsigned long long 时，会引发异常。

还请注意，在 C++11 之前，你必须显式地将初始值转换为 string 类型：

```
bitset<100>(string("1000101011"))
```

### 12.5.2 类 bitset 详解

由于本书篇幅较厚，详细介绍类 bitset<> 成员的小节作为本书网站上的补充章节提供，网址为 http://www.cppstdlib.com

1 在 C++11 之前，未提供 unsigned long 类型，因此此处只能调用 to_ulong()。如果位数小于 sizeof(unsigned long)，仍然可以调用 to_ulong()。

## 第 13 章

## 字符串

本章介绍了 C++ 标准库的字符串类型。它描述了基本类模板 `basic_string<>` 及其标准特化 `string`、`wstring`、`u16string` 和 `u32string`。

字符串可能是混淆的根源，因为术语 *string* 的含义不清楚。它是否指普通字符数组，类型为 `char*`（带或不带 `const` 限定符）？是否是类 `string<>` 的实例？还是对各种字符串对象的统称？在本章中，我使用术语 *string* 来指代 C++ 标准库中一种字符串类型的对象：`string`、`wstring`、`u16string` 或 `u32string`。对于类型为 `char*` 或 `const char*` 的“普通字符串”，我使用术语 *C-string*。

请注意，在 C++98 中，字符串字面量（如 "hello"）的类型已更改为 `const char*`。但是，为了提供向后兼容性，它们对 `char*` 存在隐式但已弃用的转换。严格来说，诸如 "hello" 之类的字面量的原始类型是 `const char [6]`。但此类型会自动转换（*退化*）为 `const char*`，因此你几乎总是在声明中使用（并看到）`const char*`。尽管如此，在使用模板时，这种差异可能很重要，因为对于引用模板参数，除非使用类型特征 `std::decay()`，否则不会发生退化（请参见第 5.4.2 节，第 132 页）。

### C++11 中的最近更改

C++98 规定了字符串类的几乎所有功能。以下是 C++11 添加的最重要功能列表：

- 字符串现在提供 `front()` 和 `back()` 以访问第一个或最后一个元素（请参见第 13.2.6 节，第 671 页）以及 `shrink_to_fit()` 以缩减容量（请参见第 13.2.5 节，第 670 页）。
- 字符串现在提供便捷函数，用于将字符串转换为数值以及反之（请参见第 13.2.13 节，第 681 页）。
- `data()` 和 `c_str()` 不再使对字符串的引用、迭代器和指针失效（请参见第 13.2.6 节，第 672 页）。
- 字符串现在支持移动语义（请参见第 13.2.9 节，第 676 页）和初始化列表（请参见第 13.2.8 节，第 675 页）。

