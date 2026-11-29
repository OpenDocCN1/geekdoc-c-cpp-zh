
- 如果字符串或子字符串的字符数多于所需数量，则忽略剩余字符。
- 如果 str_idx > str.size()，抛出 out_of_range。
- 如果字符既不是 '0'/zero 也不是 '1'/one，抛出 invalid_argument。
- 参数 zero 和 one 自 C++11 起提供。
- 请注意，此构造函数是成员模板（参见第 3.2 节，第 34 页）。出于此原因，未为第一个参数提供从 const char* 到 string 的隐式类型转换，这在 C++11 之前禁止传递字符串字面量。
- 例如：

```
bitset<50> flags(string("10101010")); // flags: 0000...0001010101
bitset<50> flags(string("1111000"),2,3); // flags: 0000...00000000110
```

```
explicit bitset<bits>::bitset (const charT* str)
bitset<bits>::bitset (const charT* str, string::size_type str_num)
bitset<bits>::bitset (const charT* str, string::size_type str_num,
string::charT zero, string::charT one)
```

- 所有形式都创建一个由字符序列 str 初始化的 bitset。
- 字符串或子字符串只能包含字符 '0' 和 '1' 或 zero 和 one。
- 如果缺少 str_num，则使用 str 的所有字符。
- 如果 str_num 超出 str 的字符少于所需数量，则高位位置初始化为零。
- 如果 str 的字符多于所需数量，则忽略剩余字符。
- 如果字符既不是 '0'/zero 也不是 '1'/one，抛出 invalid_argument。
- 参数 zero 和 one 自 C++11 起提供。
- 例如：

```
bitset<50> flags("1010101"); // flags: 0000...0001010101
```

## 非修改操作

```
size_t bitset<bits>::size () const
```

- 返回位的数量（即位数）。

```
size_t bitset<bits>::count () const
```

- 返回已设置的位数（值为 1 的位）。

```
bool bitset<bits>::all () const
```

- 返回是否所有位都已设置。
- 自 C++11 起提供。

bool bitset<bits>::any () const

- 返回是否有任何位被设置。

bool bitset<bits>::none () const

- 返回是否没有任何位被设置。

bool bitset<bits>::test (size_t idx) const

- 返回位置 idx 处的位是否已设置。
- 如果 idx >= size()，抛出 out_of_range。

bool bitset<bits>::operator== (const bitset<bits>& bits) const

- 返回 *this 和 bits 的所有位是否具有相同的值。

bool bitset<bits>::operator!= (const bitset<bits>& bits) const

- 返回 *this 和 bits 的任何位是否具有不同的值。

## 修改操作

bitset<bits>& bitset<bits>::set ()

- 将所有位设置为 true。
- 返回修改后的 bitset。

bitset<bits>& bitset<bits>::set (size_t idx)

- 将位置 idx 处的位设置为 true。
- 返回修改后的 bitset。
- 如果 idx >= size()，抛出 out_of_range。

bitset<bits>& bitset<bits>::set (size_t idx, bool value)

- 根据 value 将位置 idx 处的位设置为相应值。
- 返回修改后的 bitset。
- 如果 idx >= size()，抛出 out_of_range。
- 在 C++11 之前，value 的类型为 int，因此 0 将位设置为 false，任何非 0 值都将其设置为 true。

bitset<bits>& bitset<bits>::reset ()

- 将所有位重置为 false（向所有位赋值 0）。
- 返回修改后的 bitset。

### bitset<bits>& bitset<bits>::reset (size_t idx)

- 将位置 idx 处的位重置为 false。
- 返回修改后的 bitset。
- 如果 idx >= size()，抛出 out_of_range。

### bitset<bits>& bitset<bits>::flip ()

- 切换所有位（设置未设置的位，反之亦然）。
- 返回修改后的 bitset。

### bitset<bits>& bitset<bits>::flip (size_t idx)

- 切换位置 idx 处的位。
- 返回修改后的 bitset。
- 如果 idx >= size()，抛出 out_of_range。

### bitset<bits>& bitset<bits>::operator^= (const bitset<bits>& bits)

- 按位异或运算符。
- 切换在 bits 中已设置的所有位的值，并保持所有其他位不变。
- 返回修改后的 bitset。

### bitset<bits>& bitset<bits>::operator|= (const bitset<bits>& bits)

- 按位或运算符。
- 设置在 bits 中已设置的所有位，并保持所有其他位不变。
- 返回修改后的 bitset。

### bitset<bits>& bitset<bits>::operator&= (const bitset<bits>& bits)

- 按位与运算符。
- 重置在 bits 中未设置的所有位，并保持所有其他位不变。
- 返回修改后的 bitset。

### bitset<bits>& bitset<bits>::operator<<= (size_t num)

- 将所有位向左移动 num 个位置。
- 返回修改后的 bitset。
- 最低的 num 位被设置为 false。

### bitset<bits>& bitset<bits>::operator>>= (size_t num)

- 将所有位向右移动 num 个位置。
- 返回修改后的 bitset。
- 最高的 num 位被设置为 false。

## 使用运算符 [] 进行访问

```
bitset<b>::reference bitset<b>::operator[](size_t idx)
bool bitset<b>::operator[](size_t idx) const
```

- 两种形式都返回位置 idx 处的位。

- 第一种形式用于非常量 bitset，使用代理类型使返回值可作为可修改的值（左值）使用。详情请参见下一段。
- 调用者必须确保 idx 是有效索引；否则，行为未定义。

当为非常量 bitset 调用时，operator [] 返回类型为 bitset<>::reference 的特殊临时对象。该对象用作代理，允许对通过 operator [] 访问的位进行某些修改。特别是，为引用提供了以下五种操作：

- 1. reference& operator=(bool)
   根据传递的值设置位。
- 2. reference& operator=(const reference&)
   根据另一个引用设置位。
- 3. reference& flip()
   切换位的值。
- 4. operator bool() const
   将值转换为布尔值（自动）。
- 5. bool operator*() const
   返回位的补码（切换后的值）。

例如，你可以编写以下语句：

```
bitset<50> flags;
...
flags[42] = true; // set bit 42
flags[13] = flags[42]; // assign value of bit 42 to bit 13
flags[42].flip(); // toggle value of bit 42
if (flags[13]) // if bit 13 is set,
 flags[10] = ~flags[42]; // then assign complement of bit 42 to bit 10
}
```

## 创建新的修改后的 bitset

```
bitset<b> bitset<b>::operator~() const
```

- 返回一个新的 bitset，其中所有位相对于 *this 都被切换。

2 代理允许你在通常无法控制的地方保持控制。这通常用于获得更多安全性。在此情况下，代理保持控制以允许某些操作，尽管返回值原则上表现为 bool。

```
bitset<bits> bitset<bits>::operator<< (size_t num) const
```

- 返回一个新的 bitset，其中所有位向左移动 num 个位置。

```
bitset<bits> bitset<bits>::operator>> (size_t num) const
```

- 返回一个新的 bitset，其中所有位向右移动 num 个位置。

```
bitset<bits> operator& (const bitset<bits>& bits1, const bitset<bits>& bits2)
```

- 返回 bits1 和 bits2 的按位与运算结果。
- 返回一个新的 bitset，其中仅设置了 bits1 和 bits2 中都设置的位。

```
bitset<bits> operator| (const bitset<bits>& bits1, const bitset<bits>& bits2)
```

- 返回 bits1 和 bits2 的按位或运算结果。
- 返回一个新的 bitset，其中仅设置了 bits1 或 bits2 中设置的位。

```
bitset<bits> operator^ (const bitset<bits>& bits1, const bitset<bits>& bits2)
```

- 返回 bits1 和 bits2 的按位异或运算结果。
- 返回一个新的 bitset，其中仅设置了在 bits1 中设置但在 bits2 中未设置，或反之的位。

## 类型转换操作

```
unsigned long bitset<bits>::to_ulong () const
```

- 返回 bitset 位所表示的整数值。
- 如果整数值无法由类型 unsigned long 表示，抛出 overflow_error。

```
unsigned long long bitset<bits>::to_ullong () const
```

- 返回 bitset 位所表示的整数值。
- 如果整数值无法由类型 unsigned long 表示，抛出 overflow_error。
- 自 C++11 起提供。

```
string bitset<bits>::to_string () const
string bitset<bits>::to_string (charT zero) const
string bitset<bits>::to_string (charT zero, charT one) const
```

- 返回一个字符串，其中包含 bitset 的值，作为使用字符 '0' 表示未设置位和 '1' 表示已设置位的二进制表示。
- 字符的顺序等同于按降序索引排列的位的顺序。
- 参数 zero 和 one 自 C++11 起提供。
