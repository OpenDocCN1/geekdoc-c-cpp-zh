
bitset<bits> bitset<bits>::operator<< (size_t num) const

- 返回一个新的 bitset，其中所有位向左移动 num 个位置。

bitset<bits> bitset<bits>::operator>> (size_t num) const

- 返回一个新的 bitset，其中所有位向右移动 num 个位置。

bitset<bits> operator& (const bitset<bits>& bits1, const bitset<bits>& bits2)

- 返回 bits1 和 bits2 的按位 AND 运算结果。
- 返回一个新的 bitset，其中仅设置了 bits1 和 bits2 中都置位的位。

bitset<bits> operator| (const bitset<bits>& bits1, const bitset<bits>& bits2)

- 返回 bits1 和 bits2 的按位 OR 运算结果。
- 返回一个新的 bitset，其中仅设置了 bits1 或 bits2 中置位的位。

bitset<bits> operator^ (const bitset<bits>& bits1, const bitset<bits>& bits2)

- 返回 bits1 和 bits2 的按位异或（exclusive-OR）运算结果。
- 返回一个新的 bitset，其中仅设置了在 bits1 中置位但在 bits2 中未置位，或反之的位。

### 类型转换操作

unsigned long bitset<bits>::to_ulong () const

- 返回 bitset 的位所表示的整数值。
- 如果整数值无法由类型 unsigned long 表示，则抛出 overflow_error。

unsigned long long bitset<bits>::to_ullong () const

- 返回 bitset 的位所表示的整数值。
- 如果整数值无法由类型 unsigned long long 表示，则抛出 overflow_error。
- 自 C++11 起提供。

string bitset<bits>::to_string () const
string bitset<bits>::to_string (charT zero) const
string bitset<bits>::to_string (charT zero, charT one) const

- 返回一个字符串，其中包含 bitset 的值作为二进制表示，未置位的位用字符 '0' 表示，置位的位用字符 '1' 表示。
- 字符的顺序等同于按降序索引的位的顺序。
- 参数 zero 和 one 自 C++11 起提供。

- • 示例：
  - `bitset<50> b;`
  - `std::string s;`
  - `...`
  - `... = b.to_string();`

- • 这是一个仅由返回类型参数化的函数模板，在 C++11 之前没有默认值。因此，根据 C++11 之前的语言规则，你必须编写以下内容：
  - `s = b.to_string<char, char_traits<char>, allocator<char> >()`

### 输入/输出操作

`istream& operator >> (istream& strm, bitset<bits>& bits)`

- • 将字符序列 '0' 和 '1' 读入 `bits` 中的 bitset。
- • 读取直到发生以下任一情况：
  - 最多读取 `bits` 个字符。
  - `strm` 中出现文件结束符。
  - 下一个字符既不是 '0' 也不是 '1'。
- • 返回 `strm`。
- • 如果读取的位数少于 bitset 中的位数，则用前导零填充 bitset。
- • 如果无法读取任何字符，则该运算符在 `strm` 中设置 `ios::failbit`，这可能会抛出相应的异常（参见第 15.4.4 节，第 762 页）。

`ostream& operator << (ostream& strm, const bitset<bits>& bits)`

- • 将 `bits` 转换为包含二进制表示的字符串（即 '0' 和 '1' 的序列）并写入。
- • 使用 `to_string()`（参见第 S.1.2 节，第 1112 页）来创建输出字符。
- • 返回 `strm`。
- • 示例请参见第 12.5.1 节，第 652 页。

### 哈希支持

自 C++11 起，类 `bitset<>` 为哈希函数提供了特化：

```
namespace std {
 template <size_t N> struct hash<bitset<N>> ;
}
```

详情请参见第 7.9.2 节，第 363 页。

## S.2 Valarrays

自 C++98 起，C++ 标准库提供了类 valarray<> 用于处理数值数组。valarray 是数学概念中值的线性序列的表示。它具有一个维度，但你可以通过计算索引的特殊技术和强大的子集功能，获得更高维度的错觉。因此，valarray 既可以用作向量和矩阵运算的基础，也可以用于以良好性能处理多项式方程的数学系统。

valarray 类启用了一些技巧性的优化，以获得处理值数组的良好性能。然而，C++ 标准库中该组件未来的重要性尚不明确，因为其他有趣的开发表现得更好。最有趣的示例之一是 Blitz 系统。如果你对数值处理感兴趣，应该研究一下。详情请参见 http://www.oonumerics.org/blitz/。

valarray 类的设计并不理想。事实上，没有人尝试确定最终规范是否有效。之所以发生这种情况，是因为没有人对这些类感到“负责”。将 valarray 引入 C++ 标准库的人在第一个 C++ 标准完成之前很久就离开了委员会。例如，使用 valarray 时，你通常需要一些不便且耗时的类型转换（参见第 S.2.2 节，第 1121 页）。

### C++11 的最近更改

C++98 规定了 valarray 类的几乎所有功能。以下是 C++11 添加的最重要功能列表：

- valarray 现在支持移动语义。事实上，提供了移动构造函数和移动赋值运算符。
- 该类现在提供 swap() 函数（参见第 S.2.3 节，第 1137 页）。
- 你现在可以使用初始化列表来初始化 valarray 或为其赋予新值（参见第 S.2.1 节，第 1116 页）。
- 类 valarray 现在提供 begin() 和 end() 用于遍历 valarray 的元素（参见第 S.2.1 节，第 1119 页）。
- 运算符 [] 现在返回常量引用而不是副本（参见第 S.2.3 节，第 1139 页）。

### S.2.1 了解 Valarrays

valarray 是从零开始按顺序编号元素的一维数组。它们提供了对一个或多个值数组中的所有值或值子集进行数值处理的能力。

例如，你可以处理语句

```
z = a*xx + b*x + c ;
```

其中 a、b、c、x、z 和 z 是包含数百个数值的数组。这样做，你拥有简单记法的优势。此外，处理具有良好性能，因为类提供了一些优化，在处理整个语句时避免创建临时对象。此外，特殊接口和辅助类提供了仅处理值数组的某个子集或进行某些多维处理的能力。通过这种方式，valarray 概念还有助于实现向量和矩阵运算及类。

标准保证 valarray 是无别名的。也就是说，非恒定 valarray 的任何值都通过唯一路径访问。因此，对这些值的操作可以得到更好的优化，因为编译器不必考虑数据可能通过另一路径访问。

### 头文件

valarray 在头文件 <valarray> 中声明：

```
#include <valarray>
```

特别是，以下类在 <valarray> 中声明：

```
namespace std {
    template<typename T> class valarray; // 类型 T 的数值数组

    class slice; // 从 valarray 中切出的切片
    template<typename T> class slice_array;

    class gslice; // 广义切片
    template<typename T> class gslice_array;

    template<typename T> class mask_array; // 掩码 valarray

    template<typename T> class indirect_array; // 间接 valarray
}
```

这些类的含义如下：

- valarray 是管理数值数组的核心类。
- slice 和 gslice 用于定义类似 BLAS³ 的切片作为 valarray 的子集。
- slice_array、gslice_array、mask_array 和 indirect_array 是内部辅助类，用于存储临时值或数据。你不能在编程接口中直接使用这些类。它们由某些 valarray 操作间接创建。

所有类都针对元素类型进行了模板化。原则上，类型可以是任何数据类型。然而，根据 valarray 的性质，它应该是数值数据类型。

### 创建 Valarrays

创建 valarray 时，通常将元素数量作为参数传递：

```
std::valarray<int> va1(10); // 值为 0 的十个 int 的 valarray
```

3 基本线性代数子程序（BLAS）库为多种基本线性代数运算提供计算内核，例如矩阵乘法、三角系求解和简单向量运算。
