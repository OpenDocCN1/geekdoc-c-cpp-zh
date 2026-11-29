

## 输入/输出操作

- 例如：
  - bitset<50> b;
  - std::string s;
  - ...
  - s = b.to_string();

- 这是一个仅由返回类型参数化的函数模板，在 C++11 之前没有默认值。因此，根据 C++11 之前的语言规则，你必须编写以下内容：
  s = b.to_string<char,char_traits<char>,allocator<char> >()

```
istream& operator >> (istream& strm, bitset<bits>& bits)
```

- 将字符序列（字符 '0' 和 '1'）读入一个 bits 的 bitset 中。
- 读取直到发生以下任一情况：
  - 最多读取 bits 个字符。
  - strm 中出现文件结束符。
  - 下一个字符既不是 '0' 也不是 '1'。
- 返回 strm。
- 如果读取的位数少于 bitset 中的位数，则用前导零填充 bitset。
- 如果无法读取任何字符，此运算符会在 strm 中设置 ios::failbit，这可能会抛出相应的异常（参见第 15.4.4 节，第 762 页）。

```
ostream& operator << (ostream& strm, const bitset<bits>& bits)
```

- 将 bits 写入转换为包含二进制表示的字符串（即，作为 '0' 和 '1' 的序列）。
- 使用 to_string()（参见第 5.1.2 节，第 1112 页）来创建输出字符。
- 返回 strm。
- 有关示例，请参见第 12.5.1 节，第 652 页。

## 哈希支持

自 C++11 起，类 bitset<> 为哈希函数提供了特化：

```
namespace std {
template <size_t N> struct hash<bitset<N>> ;
}
```

有关详细信息，请参见第 7.9.2 节，第 363 页。

## S.2 Valarrays

自 C++98 起，C++ 标准库提供了类 valarray<> 用于处理数值数组。valarray 是数学中线性值序列概念的一种表示。它具有一个维度，但你可以通过计算索引的特殊技术和强大的子集功能，获得更高维度的错觉。因此，valarray 既可以用作向量和矩阵运算的基础，也可以用于以良好性能处理多项式方程组等数学系统。

valarray 类启用了一些技巧性的优化，以获得处理值数组的良好性能。然而，C++ 标准库中这一组件未来的重要性尚不明确，因为其他有趣的开发表现更好。最有趣的示例之一是 Blitz 系统。如果你对数值处理感兴趣，应该研究一下它。有关详细信息，请参见 http://www.oonumerics.org/blitz/。

valarray 类的设计并不理想。事实上，没有人尝试确定最终规范是否有效。造成这种情况是因为没有人对这些类感到“负责”。将 valarrays 引入 C++ 标准库的人在第一个 C++ 标准完成之前很久就离开了委员会。例如，使用 valarrays 时，你通常需要一些不便且耗时的类型转换（参见第 S.2.2 节，第 1121 页）。

### C++11 的最近更改

C++98 规定了 valarray 类的几乎所有功能。以下是 C++11 添加的最重要功能列表：

- Valarrays 现在支持移动语义。事实上，提供了移动构造函数和移动赋值运算符。
- 该类现在提供 swap() 函数（参见第 S.2.3 节，第 1137 页）。
- 你现在可以使用初始化列表来初始化 valarray 或为其赋予新值（参见第 S.2.1 节，第 1116 页）。
- 类 valarray 现在提供 begin() 和 end() 用于遍历 valarray 的元素（参见第 S.2.1 节，第 1119 页）。
- 运算符 [] 现在返回常量引用而不是副本（参见第 S.2.3 节，第 1139 页）。

### S.2.1 了解 Valarrays

Valarrays 是从零开始按顺序编号元素的一维数组。它们提供了对一个或多个值数组中的全部或部分值进行数值处理的能力。

例如，你可以处理语句

```
z = a*x*x + b*x + c
```

其中 a、b、c、x 和 z 是包含数百个数值的数组。这样做，你拥有简单记法的优势。此外，处理具有良好性能，因为类提供了一些优化，在处理整个语句时避免创建临时对象。此外，特殊接口和辅助类提供了仅处理某个值数组子集或进行一些多维处理的能力。这样一来，valarray 概念还有助于实现向量和矩阵运算及类。

标准保证 valarrays 是无别名的。也就是说，非恒定 valarray 的任何值都通过唯一路径访问。因此，对这些值的操作可以得到更好的优化，因为编译器不必考虑数据可能通过另一路径访问。

### 头文件

Valarrays 在头文件 `<valarray>` 中声明：

```
#include <valarray>
```

特别是，以下类在 `<valarray>` 中声明：

```
namespace std {
  template<typename T> class valarray;   // numeric array of type T

  class slice;                           // slice out of a valarray
  template<typename T> class slice_array;

  class gslice;                          // a generalized slice
  template<typename T> class gslice_array;

  template<typename T> class mask_array; // a masked valarray

  template<typename T> class indirect_array; // an indirect valarray
}
```

这些类的含义如下：

- valarray 是管理数值数组的核心类。
- slice 和 gslice 用于定义类似 BLAS³ 的切片作为 valarray 的子集。
- slice_array、gslice_array、mask_array 和 indirect_array 是内部辅助类，用于存储临时值或数据。你不能在编程接口中直接使用这些类。它们由某些 valarray 操作间接创建。
- 所有类都按元素类型进行模板化。原则上，类型可以是任何数据类型。但是，根据 valarrays 的性质，它应该是数值数据类型。

### 创建 Valarrays

创建 valarray 时，通常将元素数量作为参数传递：

```
std::valarray<int> val(10); // valarray of ten ints with value 0
```

```
std::valarray<float> va2(5, 7, 10); // valarray of ten floats with value 5.7
// (note the order)
```

如果传递一个参数，则将其用作大小。元素由其类型的默认构造函数初始化。基本数据类型的元素由零初始化（有关基本数据类型可能由默认构造函数初始化的描述，请参见第 3.2.1 节，第 37 页）。如果传递第二个值，则第一个值用作元素的初始值，而第二个值指定元素数量。请注意，向构造函数传递两个参数的顺序与 C++ 标准库中所有其他类的顺序不同。所有 STL 容器类都使用第一个参数作为元素数量，第二个参数作为初始值。

自 C++11 起，你还可以使用初始化列表初始化 valarray：

```
std::valarray<int> va3 = { 3, 6, 18, 3, 22 };
```

在 C++11 之前，你必须使用普通的 C 风格数组：

```
int array[] = { 3, 6, 18, 3, 22 };
```

```
// initialize valarray by elements of an ordinary array
std::valarray<int> va3(array, sizeof(array)/sizeof(array[0]));
```

```
// initialize by the second to the fourth element
std::valarray<int> va4(array+1,3);
```

valarray 会创建传递值的副本。因此，你可以传递临时数据进行初始化。

### Valarray 操作

对于 valarrays，定义了下标运算符以访问 valarray 的元素。通常，第一个元素的索引为 0：

```
va[0] = 3 * va[0] + va[2];
```

此外，定义了所有普通数值运算符：加法、减法、乘法、取模、取反、位运算符、比较运算符和逻辑运算符，以及所有赋值运算符。这些运算符会针对操作处理的每个 valarray 元素调用。因此，valarray 操作的结果是一个 valarray，它具有与操作数相同数量的元素，并包含逐元素计算的结果。例如，语句

```
va1 = va2 * va3;
```

等价于

```
va1[0] = va2[0] * va3[0];
va1[1] = va2[1] * va3[1];
va1[2] = va2[2] * va3[2];
...
```

如果组合的 valarrays 的元素数量不同，则结果未定义。

当然，只有当元素类型支持这些运算时，这些运算才可用。操作的确切含义取决于操作对元素的含义。因此，所有这些操作只是对它们处理的 valarrays 中的每个元素或元素对执行相同的操作。

