

## 12.5 位集

位集模拟固定大小的位或布尔值数组。它们用于管理标志集，其中变量可以表示任何标志组合。C和旧式C++程序通常使用类型long来表示位数组，并使用位运算符，如&、|和~，来操作它们。类bitset的优势在于位集可以包含任意数量的位，并提供了额外的操作。例如，你可以设置单个位，并可以将位集作为0和1的序列进行读写。

请注意，你不能更改位集中的位数。位数是模板参数。如果你需要一个用于可变数量的位或布尔值的容器，可以使用类vector<bool>（在第7.3.6节，第281页中描述）。

类bitset定义在头文件<bitset>中：

```
#include <bitset>
```

在<bitset>中，类bitset被定义为类模板，位数作为模板参数：

```
namespace std {
    template <size_t Bits>
    class bitset;
}
```

在这种情况下，模板参数不是类型，而是无符号整数值（有关此语言特性的详细信息，请参见第3.2节，第33页）。

具有不同模板实参的模板是不同的类型。你只能比较和组合位数相同的位集。

### C++11的最近更改

C++98规定了位集的几乎所有功能。以下是C++11添加的最重要功能列表：

- 位集现在可以由字符串字面量初始化（参见第12.5.1节，第653页）。
- 与数值之间的转换现在支持类型unsigned long long。为此，引入了to_ullong()（参见第12.5.1节，第653页）。
- 与字符串之间的转换现在允许你指定解释为已设置位和未设置位的字符。
- 现在提供了成员all()来检查是否所有位都已设置。
- 为了在无序容器中使用位集，提供了默认哈希函数（参见第7.9.2节，第363页）。

## 12.5.1 使用位集的示例

### 将位集用作标志集

第一个示例演示了如何使用位集来管理一组标志。每个标志都有一个由枚举类型定义的值。枚举类型的值用作位集中位的位置。特别是，位表示颜色。因此，每个枚举值定义一种颜色。通过使用位集，你可以管理可能包含任何颜色组合的变量：

```
// contadapt/bitset1.cpp

#include <bitset>
#include <iostream>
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

### 将位集用于带有二进制表示的I/O

位集的一个有用功能是能够将整数值转换为位序列，反之亦然。这只需通过创建一个临时位集来完成：

```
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
<< bitset<10>("1000101011").to_ullong() << endl;
}
```

根据short和long long的位数，程序可能会产生以下输出：

```
267 as binary short: 0000000100001011
267 as binary long: 000000000000000000000000100001011
10,000,000 with 24 bits: 100110001001011010000000
12,345,678 with 42 bits: 000000000000000000010111100011000100010101110
"1000101011" as number: 555
```

在此示例中，以下表达式将267转换为具有unsigned short类型位数的位集（有关数值限制的讨论，请参见第5.3节，第116页）：

```
bitset<numeric_limits<unsigned short>::digits>(267)
```

位集的输出运算符将位打印为0和1字符的序列。

你可以直接输出位集，或将其值用作字符串：

```
string s = bitset<42>(12345678).to_string();
```

请注意，在C++11之前，你必须编写

```
string s = bitset<42>(12345678).to_string<char, char_traits<char>, allocator<char> >();
```

此处是因为to_string()是成员模板，且未为模板参数定义默认值。

类似地，以下表达式将二进制字符序列转换为位集，其to_ullong()产生整数值：

```
bitset<100>("1000101011")
```

请注意，位集中的位数应小于sizeof(unsigned long long)。

原因是当位集的值无法表示为unsigned long long时，会引发异常。1

还请注意，在C++11之前，你必须显式地将初始值转换为string类型：

```
bitset<100>(string("1000101011"))
```

### 12.5.2 类bitset详解

由于本书篇幅较厚，详细介绍类bitset<>成员的小节作为补充章节提供在本书网站http://www.cppstdlib.com上。

1 在C++11之前，未提供类型unsigned long，因此此处只能调用to_ulong()。如果位数小于sizeof(unsigned long)，仍然可以调用to_ulong()。

本页故意留空

## 第13章

## 字符串

本章介绍C++标准库的字符串类型。它描述了基本类模板basic_string<>及其标准特化string、wstring、u16string和u32string。

字符串可能是混淆的来源，因为术语string的含义不清楚。它是指类型为char*的普通字符数组（带或不带const限定符）吗？它是类string<>的实例吗？还是对各种字符串对象的统称？在本章中，我使用术语string来指代C++标准库中一种字符串类型的对象：string、wstring、u16string或u32string。对于类型为char*或const char*的“普通字符串”，我使用术语C字符串。

请注意，在C++98中，字符串字面量（如“hello”）的类型已更改为const char*。但是，为了提供向后兼容性，它们对char*存在隐式但已弃用的转换。严格来说，诸如“hello”这样的字面量的原始类型是const char [6]。但此类型会自动转换（退化）为const char*，因此你在声明中几乎总是使用（并看到）const char*。尽管如此，在使用模板时，差异可能很重要，因为对于引用模板参数，除非使用类型特性std::decay()，否则不会发生退化（参见第5.4.2节，第132页）。

### C++11的最近更改

C++98规定了字符串类的几乎所有功能。以下是C++11添加的最重要功能列表：

- 字符串现在提供front()和back()来访问第一个或最后一个元素（参见第13.2.6节，第671页）以及shrink_to_fit()来缩小容量（参见第13.2.5节，第670页）。
- 字符串现在提供便捷函数，用于将字符串转换为数值以及反之（参见第13.2.13节，第681页）。
- data()和c_str()不再使对字符串的引用、迭代器和指针失效（参见第13.2.6节，第672页）。
- 字符串现在支持移动语义（参见第13.2.9节，第676页）和初始化列表（参见第13.2.8节，第675页）。

