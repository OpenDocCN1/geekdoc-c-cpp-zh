
## `bitset<N>` 构造函数（续）（§10.20.5.1）

| `bitset bs (p,n,z,o);` | n 位 [p;p+n)；p 是类型为 C* 的 C 风格字符串；z 是用于表示零的类型 C 字符；o 是用于表示一的类型 C 字符；explicit |
| :--- | :--- |
| `bitset bs (p,n,z);` | `bitset bs (p,n,z,C{'0'})` |
| `bitset bs (p,n);` | `bitset bs (p,n,C{'1'},C{'0'})` |
| `bitset bs (p);` | `bitset bs (p,npos,C{'1'},C{'0'})` |

位置 npos 是 `string<C>` 的“末尾之后”位置，表示“直到末尾的所有字符”（§36.3）。

当提供 *unsigned long long int* 参数时，整数中的每一位用于初始化 *bitset* 中对应的位（如果有）。*basic_string*（§36.3）参数的作用相同，但字符 '0' 给出位值 0，字符 '1' 给出位值 1，其他字符会导致抛出 *invalid_argument* 异常。例如：

```cpp
void f()
{
    bitset<10> b1;             // all 0
    
    bitset<16> b2 = 0xaaaa;    // 1010101010101010
    bitset<32> b3 = 0xaaaa;     // 00000000000000001010101010101010

    bitset<10> b4 ("1010101010");      // 1010101010
    bitset<10> b5 ("1011111110",4);    // 0111011110

    bitset<10> b6 (string("1010101010")); // 1010101010
    bitset<10> b7 (string("1011111110"),4); // 0111011110
    bitset<10> b8 (string("1011111110"),2,8); // 0011011011

    bitset<10> b9 (string("n0g000"));    // invalid_argument thrown
    bitset<10> b10 = string("101001");   // error: no implicit string to bitset conversion
}
```

*bitset* 设计中的一个关键思想是，可以为能放入单个字的 *bitsets* 提供优化实现。该接口反映了这一假设。

### `bitset` 操作

*bitset* 提供用于访问单个位以及操作集合中所有位的运算符：

| `bitset<N>` 操作（§10.20.5）（续） | |
| :--- | :--- |
| `bs[i]` | *bs* 的第 i 位 |
| `bs.test(i)` | *bs* 的第 i 位；如果 i 不在 [0:bs.size()) 中，则抛出 *out_of_range* |
| `bs&=bs2` | 按位与 |
| `bs|=bs2` | 按位或 |
| `bs^=bs2` | 按位异或 |
| `bs<<==n` | 逻辑左移（用零填充） |
| `bs>>==n` | 逻辑右移（用零填充） |
| `bs.set()` | 将 `bs` 的每一位设为 **1** |
| `bs.set([i],v)` | `bs[i]=v` |
| `bs.reset()` | 将 `bs` 的每一位设为 **0** |
| `bs.reset(i)` | `bs[i]=0` |
| `bs.flip()` | 对 `bs` 中的每一位执行 `bs[i]=!bs[i]` |
| `bs.flip(i)` | `bs[i]=!bs[i]` |
| `~bs` | 生成补集：`bs=bs, bs.flip()` |
| `bs<<=n` | 生成左移集合：`bs=bs, bs<<==n` |
| `bs>>=n` | 生成右移集合：`bs=bs, bs>>==n` |
| `bs3=bs&bs2` | 按位与：对 `bs` 中的每一位执行 `bs3[i]=bs[i]&bs2[i]` |
| `bs3=bs|bs2` | 按位或：对 `bs` 中的每一位执行 `bs3[i]=bs[i]|bs2[i]` |
| `bs3=bs^bs2` | 按位异或：对 `bs` 中的每一位执行 `bs3[i]=bs[i]^bs2[i]` |
| `is>>bs` | 从 `is` 读入 `bs`；`is` 是 `istream` |
| `os<<bs` | 将 `bs` 写入 `os`；`os` 是 `ostream` |

当 `>>` 和 `<<` 的第一个操作数是 `iostream` 时，它们是 I/O 运算符；否则，它们是移位运算符，并且其第二个操作数必须是整数。例如：

```cpp
bitset<8> bs("11000111");
cout << bs << "\n";             // write "11000111" to cout
auto bs2 = bs<<3;              // bs2 = "00111000";
cout << bs2 << "\n";          // write "00111000" to cout
cin >> bs;                    // read from cin
bs2 = bs>>3;                  // bs2 = "00011001" if the input were "11000111"
cout << bs2 << "\n";          // write "00011001" to cout
```

当位移时，使用的是逻辑（而非循环）移位。这意味着一些位会“从末尾掉出去”，并且一些位置会得到默认值 **0**。注意，由于 `size_t` 是无符号类型，不可能按负数移位。然而，这确实意味着 `bs<<=1` 会按一个非常大的正值移位，从而使 `bitset` **b** 的每一位都留下值 **0**。你的编译器应该对此发出警告。

`bitset` 还支持诸如 `size()`、`==`、I/O 等常见操作：

#### 更多 `bitset<N>` 操作（§10.20.5）

| 操作 | 描述 |
| :--- | :--- |
| `n=bs.to_ulong()` | `n` 是与 `bs` 对应的无符号 `long` |
| `n=bs.to_ulong(0)` | `n` 是与 `bs` 对应的无符号 `long` |
| `s=bs.to_string<C,Tr,A>(c0,c1)` | `s[i] is (j\|j%1c1`：`s` 是 `basic_string<C,Tr,A>` |
| `s=bs.to_string<C,Tr,A>(c0)` | `s=s.template to_string<C,Tr,A>(c0,C('1'))` |
| `s=bs.to_string<C,Tr,A>()` | `s=s.template to_string<C,Tr,A>(C('0'),C('1'))` |
| `n=bs.count()` | `n` 是 `bs` 中值为 **1** 的位数 |
| `n=bs.size()` | `n` 是 `bs` 中的位数 |
| `bs==bs2` | `bs` 和 `bs2` 的值相同吗？ |
| `bs!=bs2` | `!(bs==bs2)` |
| `bs.all()` | `bs` 中的所有位是否都具有值 **1**？ |
| `bs.any()` | `bs` 中是否有任何位具有值 **1**？ |
| `bs.none()` | `bs` 中是否没有任何位具有值 **1**？ |
| `hash<bitset<N>>` | 针对 **bitset**<N> 的 **hash** 特化 |

操作 to_ulong() 和 to_string() 提供了构造函数的逆操作。为避免不明显的转换，优先选择命名操作而不是转换运算符。如果 bitset 的值具有太多有效位，以至于无法表示为 unsigned long，to_ulong() 会抛出 overflow_error；如果其 bitset 参数不适合，to_ulong() 也会抛出该异常。

幸运的是，to_string 返回的 basic_string 的模板参数都有默认值。例如，我们可以写出一个 int 的二进制表示：

```cpp
void binary(int i)
{
    bitset<8*sizeof(int)> b = i; // assume 8-bit byte (see also §40.2)

    cout << b.to_string<char,char_traits<char>,allocator<char>> ( ) << "\n"; // general and verbose
    cout << b.to_string<char> ( ) << "\n"; // use default traits and allocator
    cout << b.to_string( ) << "\n"; // use all defaults
    cout << b << "\n"; // use all defaults
}
```

这会从左到右打印用 1 和 0 表示的位，最高有效位在最左边，因此参数 123 将产生输出

```
000000000000000000000000000001111011
```

对于这个示例，直接使用 bitset 输出运算符更简单：

```cpp
void binary2(int i)
{
    bitset<8*sizeof(int)> b = i; // assume 8-bit byte (see also §40.2)
    cout << b << "\n";
}
```

## 34.2.3 vector<bool>

来自 <vector> 的 vector<bool> 是 vector（§31.4）的特化，提供位（bool）的紧凑存储：

```cpp
template<typename A>
class vector<bool, A> {    // specialization of vector<T,A> (§31.4)
public:
    using const_reference = bool;
    using value_type = bool;
    // like vector<T,A>

    class reference {   // support zero-based subscripting in [0.v.size())
        friend class vector;
    reference() noexcept;
public:
    ~reference();
    operator bool() const noexcept;
    reference& operator=(const bool x) noexcept;         // v[i]= x
    reference& operator=(const reference& x) noexcept;    // v[i]= v[j]
    void flip() noexcept;                                 // flip the bit: v[i]=~v[i]
    };

    void flip() noexcept; // flip all bits of v

    // ...
};
```

与 **bitset** 的相似性很明显，但与 **bitset** 不同、而与 `vector<T>` 相同的是，`vector<bool>` 具有分配器，并且其大小可以更改。

与 `vector<T>` 中一样，`vector<bool>` 中索引较高的元素具有较高的地址：

| 位置： | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :---- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `vector<bool>`: | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |

这恰好与 **bitset** 中的布局相反。此外，没有直接支持在整数和字符串与 `vector<bool>` 之间进行转换。

像使用任何其他 `vector<T>` 一样使用 `vector<bool>`，但要预期对单个位的操作不如对 `vector<char>` 的等效操作高效。此外，在 C++ 中，不可能用代理完全忠实地模拟（内置）引用的行为，因此在使用 `vector<bool>` 时不要试图对右值/左值区别做微妙处理。

## 34.2.4 元组

标准库提供了两种将任意类型的值组合到单个对象中的方式：

-   **pair**（§34.2.4.1）保存两个值。
-   **tuple**（§34.2.4）保存零个或多个值。

当（静态地）知道我们恰好有两个值很有用时，我们使用 **pair**。使用 **tuple** 时，我们总是必须处理所有可能的值数量。
