

返回：*this。

```
basic_string& operator=(basic_string_view<charT, traits> sv);
```

效果：等效于：return assign(sv);

```
basic_string& operator=(const charT* s);
```

返回：*this = basic_string(s)。

备注：使用 traits::length()。

```
basic_string& operator=(charT c);
```

返回：*this = basic_string(1, c)。

```
basic_string& operator=(initializer_list<charT> il);
```

效果：仿如：*this = basic_string(il);

返回：*this。

## 21.3.2.3 basic_string 迭代器支持

```
iterator begin() noexcept;
const_iterator begin() const noexcept;
const_iterator cbegin() const noexcept;
```

返回：指向字符串第一个字符的迭代器。

```
iterator end() noexcept;
const_iterator end() const noexcept;
const_iterator cend() const noexcept;
```

返回：尾后迭代器。

```
reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
const_reverse_iterator crbegin() const noexcept;
```

返回：与 reverse_iterator(end()) 语义等效的迭代器。

```
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;
const_reverse_iterator crend() const noexcept;
```

返回：与 reverse_iterator(begin()) 语义等效的迭代器。

## 21.3.2.4 basic_string 容量

```
size_type size() const noexcept;
```

返回：字符串中当前 char 类对象的数量。

复杂度：常数时间。

```
size_type length() const noexcept;
```

返回：size()。

```
size_type max_size() const noexcept;
```

返回：basic_string 可存储的 char 类对象的最大可能数量。

复杂度：常数时间。

void resize(size_type n, charT c);
6 抛出：如果 n > max_size()，则抛出 length_error。
7 效果：按如下方式更改 *this 指定的字符串的长度：
(7.1) — 如果 n <= size()，该函数将 *this 指定的字符串替换为长度为 n 的字符串，其元素是原字符串的初始元素的副本。
(7.2) — 如果 n > size()，该函数将 *this 指定的字符串替换为长度为 n 的字符串，其前 size() 个元素是原字符串的副本，其余元素全部初始化为 c。

void resize(size_type n);
8 效果：仿如调用 resize(n, charT())。

size_type capacity() const noexcept;
9 返回：字符串中已分配存储的大小。

void reserve(size_type res_arg = 0);
10 成员函数 reserve() 是一项指令，用于告知 basic_string 对象计划中的大小变更，以便相应地管理存储分配。
11 效果：调用 reserve() 后，capacity() 大于或等于 reserve() 的参数。[注：使用小于 capacity() 的 res_arg 参数调用 reserve() 实际上是一项非约束性缩容请求。使用小于 size() 的 res_arg 调用实际上是一项非约束性缩容至适配请求。—— 结束注]
12 抛出：如果 res_arg > max_size()，则抛出 length_error。227)

void shrink_to_fit();
13 效果：shrink_to_fit 是一项将 capacity() 缩减至 size() 的非约束性请求。[注：该请求为非约束性，以便允许实现特定的优化。—— 结束注] 它不会增加 capacity()，但可能通过引起重新分配来减少 capacity()。
14 复杂度：与序列大小呈线性关系。
15 备注：重新分配会使指向序列中元素的所有引用、指针和迭代器失效。如果未发生重新分配，它们仍然有效。

void clear() noexcept;
16 效果：表现得好像该函数调用了：
erase(begin(), end());

bool empty() const noexcept;
17 返回：size() == 0。

## 21.3.2.5 basic_string 元素访问 [string.access]

constexpr reference operator[](size_type pos) const;
reference operator[](size_type pos);
1 要求：pos < size()。
2 返回：如果 pos < size()，则返回 *(begin() + pos)。否则，返回类型为 charT、值为 charT() 的对象的引用，将该对象修改为 charT() 以外的任何值都会导致未定义行为。

227) reserve() 使用 allocator_traits<Allocator>::allocate()，可能会抛出适当的异常。

3 抛出：无。
4 复杂度：常数时间。

```
const_reference at(size_type pos) const;
reference at(size_type pos);
```

5 抛出：如果 pos >= size()，则抛出 out_of_range。
6 返回：operator[](pos)。

```
const charT& front() const;
charT& front();
```

7 要求：!empty()。
8 效果：等效于 return operator[](0)；

```
const charT& back() const;
charT& back();
```

9 要求：!empty()。
10 效果：等效于 return operator[](size() - 1)；

## 21.3.2.6 basic_string 修改器 [string.modifiers]

### 21.3.2.6.1 basic_string::operator+= [string.op+=]

```
basic_string& operator+=(const basic_string& str);
```

1 效果：调用 append(str)。
2 返回：*this。

```
basic_string& operator+=(basic_string_view<charT, traits> sv);
```

3 效果：调用 append(sv)。
4 返回：*this。

```
basic_string& operator+=(const charT* s);
```

5 效果：调用 append(s)。
6 返回：*this。

```
basic_string& operator+=(charT c);
```

7 效果：调用 push_back(c)。
8 返回：*this。

```
basic_string& operator+=(initializer_list<charT> il);
```

9 效果：调用 append(il)。
10 返回：*this。

basic_string& append(const basic_string& str, size_type pos, size_type n = npos);
抛出：如果 pos > str.size()，则抛出 out_of_range。
效果：确定要追加的字符串的有效长度 rlen 为 n 和 str.size() - pos 中的较小值，并调用 append(str.data() + pos, rlen)。
返回：*this。

basic_string& append(basic_string_view<charT, traits> sv);
效果：等效于：return append(sv.data(), sv.size())；

template<class T> basic_string& append(const T& t, size_type pos, size_type n = npos);
抛出：如果 pos > sv.size()，则抛出 out_of_range。
效果：创建变量 sv，仿如通过 basic_string_view<charT, traits> sv = t。确定要追加的字符串的有效长度 rlen 为 n 和 sv.size() - pos 中的较小值，并调用 append(sv.data() + pos, rlen)。
备注：除非 is_convertible_v<const T&, basic_string_view<charT, traits>> 为 true 且 is_convertible_v<const T&, const charT*> 为 false，否则此函数不参与重载决议。
返回：*this。

basic_string& append(const charT* s, size_type n);
要求：s 指向包含至少 n 个 charT 元素的数组。
抛出：如果 size() + n > max_size()，则抛出 length_error。
效果：该函数将 *this 控制的字符串替换为长度为 size() + n 的字符串，其前 size() 个元素是 *this 控制的原字符串的副本，其余元素是 s 的前 n 个元素的副本。
返回：*this。

basic_string& append(const charT* s);
要求：s 指向包含至少 traits::length(s) + 1 个 charT 元素的数组。
效果：调用 append(s, traits::length(s))。
返回：*this。

basic_string& append(size_type n, charT c);
效果：等效于 append(basic_string(n, c))。
返回：*this。

template<class InputIterator> basic_string& append(InputIterator first, InputIterator last);
要求：[first, last) 是有效范围。
效果：等效于 append(basic_string(first, last))。
返回：*this。

basic_string& append(initializer_list<charT> il);

23 效果：调用 append(il.begin(), il.size())。
24 返回：*this。
void push_back(charT c);
25 效果：等效于 append(static_cast<size_type>(1), c)。

### 21.3.2.6.3 basic_string::assign [string.assign]

basic_string& assign(const basic_string& str);
1 效果：等效于 *this = str。
2 返回：*this。

basic_string& assign(basic_string&& str)
noexcept(allocator_traits<Allocator>::propagate_on_container_move_assignment::value ||
allocator_traits<Allocator>::is_always_equal::value);
3 效果：等效于 *this = std::move(str)。
4 返回：*this。

basic_string& assign(const basic_string& str, size_type pos,
size_type n = npos);
5 抛出：如果 pos > str.size()，则抛出 out_of_range。
6 效果：确定要赋值的字符串的有效长度 rlen 为 n 和 str.size() - pos 中的较小值，并调用 assign(str.data() + pos, rlen)。
7 返回：*this。

basic_string& assign(basic_string_view<charT, traits> sv);
8 效果：等效于：return assign(sv.data(), sv.size())；

template<class T>
basic_string& assign(const T& t, size_type pos, size_type n = npos);
9 抛出：如果 pos > sv.size()，则抛出 out_of_range。
10 效果：创建变量 sv，仿如通过 basic_string_view<charT, traits> sv = t。确定要赋值的字符串的有效长度 rlen 为 n 和 sv.size() - pos 中的较小值，并调用 assign(sv.data() + pos, rlen)。
11 备注：除非 is_convertible_v<const T&, basic_string_view<charT, traits>> 为 true 且 is_convertible_v<const T&, const charT*> 为 false，否则此函数不参与重载决议。
12 返回：*this。

basic_string& assign(const charT* s, size_type n);
13 要求：s 指向包含至少 n 个 charT 元素的数组。
14 抛出：如果 n > max_size()，则抛出 length_error。
15 效果：将 *this 控制的字符串替换为长度为 n 的字符串，其元素是 s 指向元素的副本。
16 返回：*this。

basic_string& assign(const charT* s);

