

basic_string<charT,traits,Allocator>& operator=(const charT* s);
25 返回：*this = basic_string<charT,traits,Allocator>(s)。
26 备注：使用 traits::length()。
basic_string<charT,traits,Allocator>& operator=(charT c);
27 返回：*this = basic_string<charT,traits,Allocator>(1,c)。
basic_string& operator=(initializer_list<charT> il);
28 效果：*this = basic_string(il)。
29 返回：*this。

## 21.4.3 basic_string 迭代器支持 [string.iterators]

```
iterator begin() noexcept;
const_iterator begin() const noexcept;
const_iterator cbegin() const noexcept;
```

1 返回：指向字符串第一个字符的迭代器。

```
iterator end() noexcept;
const_iterator end() const noexcept;
const_iterator cend() const noexcept;
```

2 返回：一个指向尾后位置的迭代器。

```
reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
const_reverse_iterator crbegin() const noexcept;
```

3 返回：一个在语义上等效于 reverse_iterator(end()) 的迭代器。

```
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;
const_reverse_iterator crend() const noexcept;
```

4 返回：一个在语义上等效于 reverse_iterator(begin()) 的迭代器。

## 21.4.4 basic_string 容量 [string.capacity]

```
size_type size() const noexcept;
```

1 返回：字符串中当前字符类对象的数量。
2 复杂度：常数时间。

```
size_type length() const noexcept;
```

3 返回：size()。

```
size_type max_size() const noexcept;
```

4 返回：可能的最大字符串的大小。
5 复杂度：常数时间。

```
void resize(size_type n, charT c);
```

要求：`n <= max_size()`

抛出：如果 `n > max_size()`，则抛出 `length_error`。

效果：按以下方式更改由 `*this` 指定的字符串的长度：
- 如果 `n < size()`，该函数将由 `*this` 指定的字符串替换为长度为 `n` 的字符串，其元素是原始字符串（由 `*this` 指定）的初始元素的副本。
- 如果 `n > size()`，该函数将由 `*this` 指定的字符串替换为长度为 `n` 的字符串，其前 `size()` 个元素是原始字符串（由 `*this` 指定）的副本，其余元素均初始化为 `c`。

```
void resize(size_type n);
```

效果：resize(n, charT())。

```
size_type capacity() const noexcept;
```

返回：字符串中已分配存储的大小。

```
void reserve(size_type res_arg = 0);
```

成员函数 `reserve()` 是一项指令，用于告知 `basic_string` 对象计划中的大小变更，以便它相应地管理存储分配。

效果：调用 `reserve()` 后，`capacity()` 大于或等于 `reserve` 的参数。[ 注：使用小于 `capacity()` 的 `res_arg` 参数调用 `reserve()` 实际上是一个非绑定的缩小请求。使用 `res_arg <= size()` 调用实际上是一个非绑定的缩小到适配请求。—— 结束注 ]

抛出：如果 `res_arg > max_size()`，则抛出 `length_error`。235)

```
void shrink_to_fit();
```

备注：`shrink_to_fit` 是将 `capacity()` 减少到 `size()` 的非绑定请求。[ 注：该请求是非绑定的，以允许针对特定实现的优化留有余地。—— 结束注 ]

```
void clear() noexcept;
```

效果：表现得好像函数调用了：
erase(begin(), end());

```
bool empty() const noexcept;
```

返回：`size() == 0`。

235) reserve() 使用 allocator_traits<Allocator>::allocate()，可能会抛出适当的异常。

## 21.4.5 basic_string 元素访问 [string.access]

```
const_reference operator[](size_type pos) const;
reference operator[](size_type pos);
```

要求：`pos <= size()`。

返回：如果 `pos < size()`，则返回 `*(begin() + pos)`；否则返回类型为 `T`、值为 `charT()` 的对象的引用；被引用的值不得修改。

3 抛出：无。
4 复杂度：常数时间。

```
const_reference at(size_type pos) const;
reference at(size_type pos);
```

5 要求：pos < size()
6 抛出：如果 pos >= size()，则抛出 out_of_range。
7 返回：operator[](pos)。

```
const charT& front() const;
charT& front();
```

8 要求：!empty()
9 效果：等效于 operator[](0)。

```
const charT& back() const;
charT& back();
```

10 要求：!empty()
11 效果：等效于 operator[](size() - 1)。

## 21.4.6 basic_string 修改器 [string.modifiers]

## 21.4.6.1 basic_string::operator+= [string::op+=]

```
basic_string&
operator+=(const basic_string& str);
```

1 效果：调用 append(str.data(), str.size()))。
2 返回：*this。

```
basic_string& operator+=(const charT* s);
```

3 效果：调用 append(s)。
4 返回：*this。

```
basic_string& operator+=(charT c);
```

5 效果：调用 append(1, c)。
6 返回：*this。

```
basic_string& operator+=(initializer_list<charT> il);
```

7 效果：调用 append(il.first(), il.size()))。
8 返回：*this。

## 21.4.6.2 basic_string::append [string::append]

```
basic_string&
append(const basic_string& str);
```

效果：调用 append(str.data(), str.size())。
返回：*this。

```
basic_string& append(const basic_string& str, size_type pos, size_type n);
```

要求：pos <= str.size()
抛出：如果 pos > str.size()，则抛出 out_of_range。
效果：确定要追加的字符串的有效长度 rlen 为 n 和 str.size() - pos 中的较小者，并调用 append(str.data() + pos, rlen)。
返回：*this。

```
basic_string& append(const charT* s, size_type n);
```

要求：s 指向包含至少 n 个 charT 元素的数组。
抛出：如果 size() + n > max_size()，则抛出 length_error。
效果：该函数将 *this 控制的字符串替换为长度为 size() + n 的字符串，其前 size() 个元素是 *this 控制的原始字符串的副本，其余元素是 s 的前 n 个元素的副本。
返回：*this。

```
basic_string& append(const charT* s);
```

要求：s 指向包含至少 traits::length(s) + 1 个 charT 元素的数组。
效果：调用 append(s, traits::length(s))。
返回：*this。

```
basic_string& append(size_type n, charT c);
```

效果：等效于 append(basic_string(n, c))。
返回：*this。

```
template<class InputIterator>
basic_string& append(InputIterator first, InputIterator last);
```

要求：[first,last) 是一个有效范围。
效果：等效于 append(basic_string(first, last))。
返回：*this。

```
basic_string& append(initializer_list<charT> il);
```

效果：调用 append(il.begin(), il.size())。
返回：*this。

```
void push_back(charT c)
```

效果：等效于 append(static_cast<size_type>(1), c)。

## 21.4.6.3 basic_string::assign

```
basic_string& assign(const basic_string& str);
```

1 效果：等效于 assign(str, 0, npos)。
2 返回：*this。

```
basic_string& assign(basic_string&& str) noexcept;
```

效果：该函数将 *this 控制的字符串替换为长度为 str.size() 的字符串，其元素是 str 控制的字符串的副本。[注：有效的实现是 swap(str)。—— 结束注]
3 返回：*this。

```
basic_string& assign(const basic_string& str, size_type pos,
       size_type n);
```

4 要求：pos <= str.size()
5 抛出：如果 pos > str.size()，则抛出 out_of_range。
6 效果：确定要赋值的字符串的有效长度 rlen 为 n 和 str.size() - pos 中的较小者，并调用 assign(str.data() + pos, rlen)。
7 返回：*this。

```
basic_string& assign(const charT* s, size_type n);
```

8 要求：s 指向包含至少 n 个 charT 元素的数组。
9 抛出：如果 n > max_size()，则抛出 length_error。
10 效果：将 *this 控制的字符串替换为长度为 n 的字符串，其元素是 s 所指向元素的副本。
11 返回：*this。

```
basic_string& assign(const charT* s);
```

12 要求：s 指向包含至少 traits::length(s) + 1 个 charT 元素的数组。
13 效果：调用 assign(s, traits::length(s))。
14 返回：*this。

```
basic_string& assign(initializer_list<charT> il);
```

15 效果：调用 assign(il.begin(), il.size())。
16 返回：*this。

```
basic_string& assign(size_type n, charT c);
```

18 效果：等效于 assign(basic_string(n, c))。
19 返回：*this。

```
template<class InputIterator>
basic_string& assign(InputIterator first, InputIterator last);

