

```
ostream_iterator& operator=(const T& value);
ostream_iterator& operator*();
ostream_iterator& operator++();
ostream_iterator& operator++(int);
private:
basic_ostream<charT,traits>* out_stream; // exposition only
const charT* delim; // exposition only
};
}
```

## 27.6.2.1 ostream_iterator 构造函数和析构函数 [ostream.iterator.cons.des]

```
ostream_iterator(ostream_type& s);
```

- 1. 效果：用 addressof(s) 的地址初始化 out_stream，并将 delim 初始化为 null。

```
ostream_iterator(ostream_type& s, const charT* delimiter);
```

- 2. 效果：用 addressof(s) 的地址初始化 out_stream，并将 delim 初始化为 delimiter。

```
ostream_iterator(const ostream_iterator& x);
```

- 3. 效果：构造 x 的副本。

```
~ostream_iterator();
```

- 4. 效果：销毁迭代器。

## 27.6.2.2 ostream_iterator 操作 [ostream.iterator.ops]

```
ostream_iterator& operator=(const T& value);
```

- 1. 效果：仿如执行：
  ```
  *out_stream << value;
  if (delim != 0)
  *out_stream << delim;
  return *this;
  ```

```
ostream_iterator& operator*();
```

- 2. 返回：*this。

```
ostream_iterator& operator++();
```

```
ostream_iterator& operator++(int);
```

- 3. 返回：*this。

## 27.6.3 类模板 istreambuf_iterator [istreambuf.iterator]

- 1. 类模板 istreambuf_iterator 定义了一个输入迭代器（27.2.3），用于从其构造时所关联的 streambuf 读取连续字符。operator* 提供对当前输入字符的访问（如果有）。每次求值 operator++ 时，迭代器前进到下一个输入字符。如果到达流的末尾（streambuf_type::sgetc() 返回 traits::eof()），则迭代器变为等于流末尾迭代器值。默认构造函数 istreambuf_iterator() 和构造函数 istreambuf_iterator(0) 均构造适合用作范围末尾的流末尾迭代器对象。istreambuf_iterator 的所有特化都应具有平凡拷贝构造函数、constexpr 默认构造函数和平凡析构函数。

- 2. 对流末尾迭代器求值 operator*() 的结果是未定义的。对于任何其他迭代器值，返回一个 char_type 值。无法通过输入迭代器赋值字符。

```
namespace std {
template<class charT, class traits = char_traits<charT>>
class istreambuf_iterator {
public:
    using iterator_category = input_iterator_tag;
    using value_type = charT;
    using difference_type = typename traits::off_type;
    using pointer = unspecified;
    using reference = charT;
    using char_type = charT;
    using traits_type = traits;
    using int_type = typename traits::int_type;
    using streambuf_type = basic_streambuf<charT,traits>;
    using stream_type = basic_istream<charT,traits>;

    class proxy; // exposition only

    constexpr istreambuf_iterator() noexcept;
    istreambuf_iterator(const istreambuf_iterator&) noexcept = default;
    ~istreambuf_iterator() = default;
    istreambuf_iterator(istreambuf_type& s) noexcept;
    istreambuf_iterator(stream_type& s) noexcept;
    istreambuf_iterator(const proxy& p) noexcept;
    charT operator*() const;
    istreambuf_iterator& operator++();
    proxy operator++(int);
    bool equal(const istreambuf_iterator& b) const;

private:
    streambuf_type* sbuf; // exposition only
};

template <class charT, class traits>
bool operator==(const istreambuf_iterator<charT,traits>& a,
    const istreambuf_iterator<charT,traits>& b);
template <class charT, class traits>
bool operator!=(const istreambuf_iterator<charT,traits>& a,
    const istreambuf_iterator<charT,traits>& b);
}
```

## 27.6.3.1 类模板 istreambuf_iterator::proxy [istreambuf.iterator.proxy]

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class istreambuf_iterator<charT,traits>::proxy { // exposition only
    charT keep_;
    basic_streambuf<charT,traits>* sbuf_;
    proxy(charT c, basic_streambuf<charT,traits>* sbuf)
    : keep_(c), sbuf_(sbuf) { }
public:
    charT operator*() { return keep_; }
};
}
```

- 1. 类 istreambuf_iterator<char, traits>::proxy 仅用于说明。实现可以提供等效功能而无需提供此名称的类。类 istreambuf_iterator<charT, traits>::proxy 提供一个临时占位符，作为 post- 的返回值

## 27.6.3.2 istreambuf_iterator 构造函数

本节中每个 istreambuf_iterator 构造函数，当且仅当说明专用成员 sbuf_ 用空指针值初始化时，才构造一个流末尾迭代器。

- 1. constexpr istreambuf_iterator() noexcept;
- 2. 效果：用 nullptr 初始化 sbuf_。
- 3. istreambuf_iterator(stream_type& s) noexcept;
- 4. 效果：用 s.rdbuf() 初始化 sbuf_。
- 5. istreambuf_iterator(stream_type* s) noexcept;
  效果：用 s 初始化 sbuf_。
- istreambuf_iterator(const proxy& p) noexcept;
  效果：用 p.sbuf_ 初始化 sbuf_。

## 27.6.3.3 istreambuf_iterator 操作

```
charT operator*() const
```

- 1. 返回：通过 streambuf 成员 sbuf_->sgetc() 获得的字符。

```
istreambuf_iterator& operator++();
```

- 2. 效果：仿如执行 sbuf_->sbumpc()。
- 3. 返回：*this。

```
proxy operator++(int);
```

- 4. 返回：proxy(sbuf_->sbumpc(), sbuf_)。

```
bool equal(const istreambuf_iterator& b) const;
```

- 5. 返回：当且仅当两个迭代器都位于流末尾，或都不位于流末尾时返回 true，无论它们使用哪个 streambuf 对象。

```
template <class charT, class traits> bool operator==(const istreambuf_iterator<charT,traits>& a, const istreambuf_iterator<charT,traits>& b);
```

- 6. 返回：a.equal(b)。

```
template <class charT, class traits> bool operator!=(const istreambuf_iterator<charT,traits>& a, const istreambuf_iterator<charT,traits>& b);
```

- 7. 返回：!a.equal(b)。

## 27.6.4 类模板 ostreambuf_iterator

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class ostreambuf_iterator {
public:
    using iterator_category = output_iterator_tag;
    using value_type = void;
    using difference_type = void;
    using pointer = void;
    using reference = void;
    using char_type = charT;
    using traits_type = traits;
    using streambuf_type = basic_streambuf<charT,traits>;
    using ostream_type = basic_ostream<charT,traits>;

    ostreambuf_iterator(ostream_type& s) noexcept;
    ostreambuf_iterator(streambuf_type* s) noexcept;
    ostreambuf_iterator& operator=(charT c);

    ostreambuf_iterator& operator*();
    ostreambuf_iterator& operator++();
    ostreambuf_iterator& operator++(int);
    bool failed() const noexcept;

private:
    streambuf_type* sbuf_; // exposition only
};
```

类模板 ostreambuf_iterator 将连续字符写入其构造时所关联的输出流。无法从输出迭代器获取字符值。

## 27.6.4.1 ostreambuf_iterator 构造函数

- ostreambuf_iterator(ostream_type& s) noexcept;
  - 1. 要求：s.rdbuf() 不得为空指针。
  - 2. 效果：用 s.rdbuf() 初始化 sbuf_。
- ostreambuf_iterator(streambuf_type* s) noexcept;
  - 3. 要求：s 不得为空指针。
  - 4. 效果：用 s 初始化 sbuf_。

## 27.6.4.2 ostreambuf_iterator 操作

- ostreambuf_iterator& operator=(charT c);
  - 1. 效果：如果 failed() 返回 false，则调用 sbuf_->sputc(c)；否则无效。
  - 2. 返回：*this。
- ostreambuf_iterator& operator*();
  - 3. 返回：*this。
- ostreambuf_iterator& operator++();
- ostreambuf_iterator& operator++(int);
  - 4. 返回：*this。
- bool failed() const noexcept;
  - 5. 返回：如果在任何先前的成员 operator= 使用中，对 sbuf_->sputc() 的调用返回了 traits::eof()，则返回 true；否则返回 false。

## 27.7 范围访问

- 除了通过包含 <iterator> 头文件可用外，27.7 中的函数模板在包含以下任一头文件时也可用：<array>、<deque>、<forward_list>、<list>、<map>、<regex>、<set>、<string>、<string_view>、<unordered_map>、<unordered_set> 和 <vector>。

```
template <class C> constexpr auto begin(C& c) -> decltype(c.begin());
template <class C> constexpr auto begin(const C& c) -> decltype(c.begin());
```

- 返回：c.begin()。

```
template <class C> constexpr auto end(C& c) -> decltype(c.end());
template <class C> constexpr auto end(const C& c) -> decltype(c.end());
```

- 返回：c.end()。

```
template <class T, size_t N> constexpr T* begin(T (&array)[N]) noexcept;
```

- 返回：array。

```
template <class T, size_t N> constexpr T* end(T (&array)[N]) noexcept;
```

- 返回：array + N。

```
template <class C> constexpr auto cbegin(const C& c) noexcept(noexcept(std::begin(c))) -> decltype(std::begin(c));
```

- 返回：std::begin(c)。

```
template <class C> constexpr auto cend(const C& c) noexcept(noexcept(std::end(c))) -> decltype(std::end(c));
```

- 返回：std::end(c)。

```
template <class C> constexpr auto rbegin(C& c) -> decltype(c.rbegin());
template <class C> constexpr auto rbegin(const C& c) -> decltype(c.rbegin());
```

- 返回：c.rbegin()。

```
template <class C> constexpr auto rend(C& c) -> decltype(c.rend());
template <class C> constexpr auto rend(const C& c) -> decltype(c.rend());
```

- 返回：c.rend()。

```
template <class T, size_t N> constexpr reverse_iterator<T*> rbegin(T (&array)[N]);
```

- 返回：reverse_iterator<T*>(array + N)。

```
template <class T, size_t N> constexpr reverse_iterator<T*> rend(T (&array)[N]);
```

- 返回：reverse_iterator<T*>(array)。

```
template <class E> constexpr reverse_iterator<const E*> rbegin(initializer_list<E> il);
```

- 返回：reverse_iterator<const E*>(il.end())。

```
template <class E> constexpr reverse_iterator<const E*> rend(initializer_list<E> il);
```

- 返回：reverse_iterator<const E*>(il.begin())。

```
template <class C> constexpr auto crbegin(const C& c) -> decltype(std::rbegin(c));
```

- 返回：std::rbegin(c)。

