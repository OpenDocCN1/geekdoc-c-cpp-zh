

### 24.3.2.7.9 basic_string::compare [string.compare]

```
int compare(basic_string_view<charT, traits> sv) const noexcept;
```

- 1 效果：确定要比较的字符串的有效长度 rlen 为 size() 和 sv.size() 中较小者。然后该函数通过调用 traits::compare(data(), sv.data(), rlen) 比较两个字符串。

- 2 返回：若比较结果非零，则返回该非零结果。否则，返回表 63 中指示的值。

表 63 — compare() 的结果

| 条件 | 返回值 |
|---|---|
| size() < sv.size() | < 0 |
| size() == sv.size() | 0 |
| size() > sv.size() | > 0 |

```
int compare(size_type pos1, size_type n1, basic_string_view<charT, traits> sv) const;
```

- 3 效果：等效于：
  return basic_string_view<charT, traits>(data(), size()).substr(pos1, n1).compare(sv);

```
template<class T>
int compare(size_type pos1, size_type n1, const T& t,
size_type pos2, size_type n2 = npos) const;
```

- 4 效果：等效于：
  basic_string_view<charT, traits> sv = t;
  return basic_string_view<charT, traits>(data(), size()).substr(pos1, n1).compare(sv.substr(pos2, n2));

- 5 备注：除非 is_convertible_v<const T&,
  basic_string_view<charT, traits>> 为 true 且 is_convertible_v<const T&, const charT*>
  为 false，否则此函数不参与重载决议。

```
int compare(const basic_string& str) const noexcept;
```

- 6 效果：等效于：return compare(basic_string_view<charT, traits>(str));

```
int compare(size_type pos1, size_type n1, const basic_string& str) const;
```

- 7 效果：等效于：return compare(pos1, n1, basic_string_view<charT, traits>(str));

```
int compare(size_type pos1, size_type n1,
const basic_string& str,
size_type pos2, size_type n2 = npos) const;
```

- 8 效果：等效于：
  return compare(pos1, n1, basic_string_view<charT, traits>(str), pos2, n2);

```
int compare(const charT* s) const;
```

- 9 返回：compare(basic_string(s))。

```
int compare(size_type pos, size_type n1, const charT* s) const;
```

- 10 返回：basic_string(*this, pos, n1).compare(basic_string(s))。

```
int compare(size_type pos, size_type n1, const charT* s, size_type n2) const;
```

- 11 返回：basic_string<...>

## 24.3.3 basic_string 非成员函数 [string.nonmembers]

### 24.3.3.1 operator+ [string.op+]

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const basic_string<charT, traits, Allocator>& lhs,
          const basic_string<charT, traits, Allocator>& rhs);
```

- 1 返回：basic_string<charT, traits, Allocator>(lhs).append(rhs)。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const basic_string<charT, traits, Allocator>& lhs,
          const charT* rhs);
```

- 2 返回：std::move(lhs.append(rhs))。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 3 返回：basic_string<charT, traits, Allocator>(rhs.insert(0, lhs))。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const charT* lhs, basic_string<charT, traits, Allocator>&& rhs);
```

- 4 返回：std::move(lhs.append(rhs))。[注：或等价地，std::move(rhs.insert(0, lhs))。]
— 结束注]

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 5 返回：basic_string<charT, traits, Allocator>(lhs) + rhs。
- 6 备注：使用 traits::length()。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const charT* lhs, basic_string<charT, traits, Allocator>&& rhs);
```

- 7 返回：std::move(rhs.insert(0, lhs))。
- 8 备注：使用 traits::length()。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(charT lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 9 返回：basic_string<charT, traits, Allocator>(1, lhs) + rhs。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(charT lhs, basic_string<charT, traits, Allocator>&& rhs);
```

- 10 返回：std::move(rhs.insert(0, 1, lhs))。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const basic_string<charT, traits, Allocator>& lhs, const charT* rhs);
```

- 11 返回：lhs + basic_string<charT, traits, Allocator>(rhs)。
- 12 备注：使用 traits::length()。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const basic_string<charT, traits, Allocator>&& lhs, const charT* rhs);
```

- 13 返回：std::move(lhs.append(rhs))。
- 14 备注：使用 traits::length()。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(const basic_string<charT, traits, Allocator>& lhs, charT rhs);
```

- 15 返回：lhs + basic_string<charT, traits, Allocator>(1, rhs)。

```
template<class charT, class traits, class Allocator>
basic_string<charT, traits, Allocator>
operator+(basic_string<charT, traits, Allocator>&& lhs, charT rhs);
```

- 16 返回：std::move(lhs.append(1, rhs))。

### 24.3.3.2 operator== [string.operator==]

```
template<class charT, class traits, class Allocator>
bool operator==(const basic_string<charT, traits, Allocator>& lhs,
const basic_string<charT, traits, Allocator>& rhs) noexcept;
```

- 1 返回：lhs.compare(rhs) == 0。

```
template<class charT, class traits, class Allocator>
bool operator==(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 2 返回：rhs == lhs。

```
template<class charT, class traits, class Allocator>
bool operator==(const basic_string<charT, traits, Allocator>& lhs, const charT* rhs);
```

- 3 要求：rhs 指向至少包含 traits::length(rhs) + 1 个 charT 元素的数组。
- 4 返回：lhs.compare(rhs) == 0。

### 24.3.3.3 operator!= [string.op!=]

```
template<class charT, class traits, class Allocator>
bool operator!=(const basic_string<charT, traits, Allocator>& lhs,
const basic_string<charT, traits, Allocator>& rhs) noexcept;
```

- 1 返回：!(lhs == rhs)。

```
template<class charT, class traits, class Allocator>
bool operator!=(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 2 返回：rhs != lhs。

```
template<class charT, class traits, class Allocator>
bool operator!=(const basic_string<charT, traits, Allocator>& lhs, const charT* rhs);
```

- 3 要求：rhs 指向至少包含 traits::length(rhs) + 1 个 charT 元素的数组。
- 4 返回：lhs.compare(rhs) != 0。

### 24.3.3.4 operator<

```
template<class charT, class traits, class Allocator>
bool operator<(const basic_string<charT, traits, Allocator>& lhs,
             const basic_string<charT, traits, Allocator>& rhs) noexcept;
```

- 1 返回：lhs.compare(rhs) < 0。

```
template<class charT, class traits, class Allocator>
bool operator<(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 2 返回：rhs.compare(lhs) > 0。

```
template<class charT, class traits, class Allocator>
bool operator<(const basic_string<charT, traits, Allocator>& lhs,
             const charT* rhs);
```

- 3 返回：lhs.compare(rhs) < 0。

### 24.3.3.5 operator>

```
template<class charT, class traits, class Allocator>
bool operator>(const basic_string<charT, traits, Allocator>& lhs,
             const basic_string<charT, traits, Allocator>& rhs) noexcept;
```

- 1 返回：lhs.compare(rhs) > 0。

```
template<class charT, class traits, class Allocator>
bool operator>(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 2 返回：rhs.compare(lhs) < 0。

```
template<class charT, class traits, class Allocator>
bool operator>(const basic_string<charT, traits, Allocator>& lhs,
             const charT* rhs);
```

- 3 返回：lhs.compare(rhs) > 0。

### 24.3.3.6 operator<=

```
template<class charT, class traits, class Allocator>
bool operator<=(const basic_string<charT, traits, Allocator>& lhs,
             const basic_string<charT, traits, Allocator>& rhs) noexcept;
```

- 1 返回：lhs.compare(rhs) <= 0。

```
template<class charT, class traits, class Allocator>
bool operator<=(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 2 返回：rhs.compare(lhs) >= 0。

```
template<class charT, class traits, class Allocator>
bool operator<=(const basic_string<charT, traits, Allocator>& lhs,
             const charT* rhs);
```

- 3 返回：lhs.compare(rhs) <= 0。

