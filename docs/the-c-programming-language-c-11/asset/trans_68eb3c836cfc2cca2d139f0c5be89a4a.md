

`array` 没有拷贝参数值的构造函数（`vector` 有；§31.3.2）。相反，提供了一个 `fill()` 操作：

```cpp
void f()
{
    array<int,8> aa;    // uninitialized, so far
    aa.fill(99);        // assign eight copies of 99
    // ...
}
```

由于 `array` 不遵循“元素句柄”模型，`swap()` 必须实际交换元素，因此交换两个 `array<T,N>` 会对 `N` 对 `T` 应用 `swap()`。`array<T,N>::swap()` 的声明基本上表示，如果 `T` 的 `swap()` 可能抛出异常，那么 `array<T,N>` 的 `swap()` 也可能抛出异常。显然，抛出异常的 `swap()` 应该像避瘟疫一样避免。

必要时，可以将 `array` 显式传递给期望指针的 C 风格函数。例如：

```cpp
void f(int* p, int sz); // C-style interface

void g()
{
    array<int,10> a;

    f(a,a.size());        // error: no conversion
    f(&a[0],a.size());    // C-style use
    f(a.data(),a.size()); // C-style use

    auto p = find(a.begin(),a.end(),777); // C++/STL-style use
    // ...
}
```

当 `vector` 如此灵活时，我们为何还要使用 `array`？因为 `array` 灵活性较低，所以更简单。偶尔，直接访问分配在栈上的元素，而不是在自由存储区分配元素、通过 `vector`（一个句柄）间接访问它们，然后释放它们，可以获得显著的性能优势。另一方面，栈是有限资源（尤其是在某些嵌入式系统上），栈溢出是件麻烦事。

当我们可以使用内置数组时，为何还要使用 `array`？`array` 知道自己的大小，因此易于与标准库算法一起使用，并且可以拷贝（使用 `=` 或初始化）。然而，我偏爱 `array` 的主要原因是，它能让我免受令人惊讶的、危险的指针转换。请考虑：

```cpp
void h()
{
    Circle a1[10];
    array<Circle,10> a2;
    // ...

    Shape* p1 = a1;   // OK: disaster waiting to happen
    Shape* p2 = a2;   // error: no conversion of array<Circle,10> to Shape*

    p1[3].draw();     // !disaster
}
```

“灾难”注释假设 sizeof(Shape)<=sizeof(Circle)，因此通过 Shape* 对 Circle[] 进行下标访问会给出错误的偏移量（§27.2.1，§17.5.1.4）。所有标准容器相对于内置数组都具有这一优势。

`array` 可以被视为一个元组（§34.2.4），其中所有元素类型相同。标准库为这种视图提供了支持。元组辅助类型函数 `tuple_size` 和 `tuple_element` 可以应用于 `array`：

```
tuple_size<array<T,N>>::value // N
tuple_element<I,array<T,N>>::type // T
```

我们也可以使用 get<>() 函数来访问第 i 个元素：

```cpp
template<size_t I, typename T, size_t N> T& get(array<T,N>& a) noexcept;
template<size_t I, typename T, size_t N> T const& get(const array<T,N>& a) noexcept;
template<size_t I, typename T, size_t N> T&& get(array<T,N>&& a) noexcept;
```

例如：

```cpp
array<int,7> a = {1,2,3,5,8,13,25};
auto x1 = get<5>(a); // 13
auto x2 = a[5]; // 13
auto sz = tuple_size<decltype(a)>::value; // 7
typename tuple_element<5,decltype(a)>::type x3 = 13; // x3 is an int
```

这些类型函数是为编写期望元组的代码的人提供的。

使用 constexpr 函数和类型别名可以提高可读性：

```cpp
auto sz = tuple_size<decltype(a)>(); // 7
```

```cpp
tuple_element<5,decltype(a)>::type x3 = 13; // x3 is an int
```

元组语法旨在用于泛型代码。

## 34.2.2 bitset

系统的某些方面，例如输入流的状态（§38.4.5.1），通常表示为一组标志，指示 good/bad、true/false 和 on/off 等二进制条件。C++ 通过对整数进行位运算（§11.1.1）高效地支持小型标志集的概念。类 `bitset<N>` 推广了这一概念，并通过对 N 位序列 [0:N) 进行操作提供了更大的便利性，其中 N 在编译时已知。对于不适合 long long int 的位集，使用 `bitset` 比直接使用整数方便得多。对于较小的集合，`bitset` 通常经过优化。如果你想为位命名，而不是编号，则替代方案是使用 set（§31.4.3）、枚举（§8.4）或位字段（§8.2.7）。

`bitset<>` 是一个 N 位数组。它在 `bitset` 中介绍。`bitset` 与 vector<bool>（§34.2.3）的区别在于其大小固定；与 set（§31.4.3）的区别在于其位由整数索引，而不是按值关联索引；并且与 vector<bool> 和 set 都不同，因为它提供了操作位的操作。

无法使用内置指针直接寻址单个位（§7.2）。因此，`bitset` 提供了引用到位（代理）类型。这实际上是一种通常有用的技术，用于寻址那些由于某种原因不适合使用内置指针的对象：

```cpp
template<size_t N>
class bitset {
public:
    class reference { // reference to a single bit:
        friend class bitset;
        reference() noexcept;
    public:
        // support zero-based subscripting in [0:size())
        reference& operator=(bool x) noexcept; // for b[j] = x;
        reference& operator=(const reference&) noexcept; // for b[j] = b[j];
        operator bool() const noexcept; // return b[j];
        operator bool() const noexcept; // for x = b[j];
        reference& flip() noexcept; // b.flip();
    }; // ...
};
```

出于历史原因，`bitset` 的风格与其他标准库类不同。例如，如果索引（也称为 _位位置_）超出范围，则抛出 `out_of_range` 异常。不提供迭代器。位位置的编号方式与字中位的编号方式相同，即从右到左，因此 `b[j]` 的值为 pow(2,j)。因此，`bitset` 可以被视为一个 N 位二进制数：

| 位置： | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| bitset<10>(989): | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 0 | 1 |

### 34.2.2.1 构造函数

`bitset` 可以用指定数量的零构造，也可以从 `unsigned long long int` 的位构造，或从字符串构造：

| bitset<N> 构造函数 (§iso.20.5.1) (continues) | |
| :--- | :--- |
| bitset bs (); | N 零位 |
| bitset bs (n); | 来自 n 的位；n 是 unsigned long long |
| bitset bs (s,i,n,o); | s 的 n 个位 [i, i+n)；s 是 basic_string<char,Tr,A>；z 是类型 C 中用于零的字符；o 是类型 C 中用于一的字符；explicit bitset bs (s,i,n,C,C'()); |
| bitset bs (s,i,n); | bitset bs (s,i,n,C,C'()); |
| bitset bs (s,i); | bitset bs (s,i,npos,C'(),C'()); |
| bitset bs (s); | bitset bs (s,0,npos,C'(),C'()); |

| bitset<> 构造函数（续） (§iso.20.5.1) | |
|---|---|
| bitset bs (p,n,z); | [p, p+n) 的 n 个位；p 是类型 C* 的 C 风格字符串；z 是类型 C 中用于零的字符；o 是类型 C 中用于一的字符；explicit |
| bitset bs (p,n,z); | bitset bs (p,n,C('0')); |
| bitset bs (p,n); | bitset bs (p,n,C('1'),C('0')); |
| bitset bs (p); | bitset bs (p,npos,C('1'),C('0')); |

位置 npos 是 string<C>::“超出末尾”位置，意为“直到末尾的所有字符”（§36.3）。

当提供 unsigned long long int 参数时，整数中的每个位都用于初始化 bitset 中对应的位（如果有）。basic_string（§36.3）参数也做同样的事，只不过字符 '0' 给出位值 0，字符 '1' 给出位值 1，其他字符会导致抛出 invalid_argument 异常。例如：

```cpp
void f()
{
    bitset<10> b1; // all 0

    bitset<16> b2 = 0xaaaa; // 1010101010101010
    bitset<32> b3 = 0xaaaa; // 00000000000000001010101010101010

    bitset<10> b4 ("1010101010"); // 1010101010
    bitset<10> b5 ("101011011110",4); // 0111011110

    bitset<10> b6 (string("1010101010")); // 1010101010
    bitset<10> b7 (string("101011011110",4)); // 0111011110
    bitset<10> b8 (string("101011011110",2,8)); // 0011011110

    bitset<10> b9 (string("nog00d")); // invalid_argument thrown
    bitset<10> b10 = string("101001"); // error: no implicit string to bitset conversion
}
```

bitset 设计中的一个关键思想是，可以为适合单个字的 bitset 提供优化实现。接口反映了这一假设。

### 34.2.2.2 bitset 操作

bitset 提供了用于访问单个位和操作集合中所有位的运算符：

| bitset<> 操作 (§iso.20.5 (continues)) | |
|---|---|
| bs[i] | bs 的第 i 位 |
| bs.test(i) | bs 的第 i 位；如果 i 不在 [0:bs.size()) 中，则抛出 out_of_range |
| bs&=bs2 | 按位与 |
| bs|=bs2 | 按位或 |
| bs^=bs2 | 按位异或 |

