

### 30.5.3.6 ios_base 回调 [ios.base.callback]

```cpp
void register_callback(event_callback fn, int index);
```

效果：注册对 (fn, index)，以便在调用 imbue() (30.5.5.3)、copyfmt() 或 ~ios_base() (30.5.3.7) 时，以 index 为参数调用函数 fn。已注册的函数在事件发生时按注册的相反顺序被调用。在回调函数活跃期间注册的函数，要等到下一个事件发生时才会被调用。

要求：函数 fn 不得抛出异常。

备注：相同的对不会合并。注册两次的函数会被调用两次。

### 30.5.3.7 ios_base 构造函数/析构函数 [ios.base.cons]

```cpp
ios_base();
```

效果：构造后，每个 ios_base 成员都具有不确定的值。对象的成员应在对象首次使用前或销毁前（以先发生者为准）通过调用 basic_ios::init 进行初始化；否则行为未定义。

```cpp
~ios_base();
```

效果：销毁 ios_base 类的一个对象。以 (fn)(erase_event, *this, index) 的形式调用每个已注册的回调对 (fn, index) (30.5.3.6)，其时机使得从 fn 内部调用的任何 ios_base 成员函数都具有明确定义的结果。

### 30.5.4 类模板 fpos [fpos]

```cpp
namespace std {
  template <class stateT> class fpos {
  public:
    // 30.5.4.1, members
    state state() const;
    void state(stateT);
  private:
    stateT st; // exposition only
  };
}
```

### 30.5.4.1 fpos 成员 [fpos.members]

```cpp
void state(stateT s);
```

效果：将 s 赋值给 st。

```cpp
stateT state() const;
```

返回：st 的当前值。

### 30.5.4.2 fpos 要求 [fpos.operations]

表 112 中指定的操作是允许的。在该表中，

- (1.1) — P 指 fpos 的一个实例，
- (1.2) — p 和 q 指类型 P 的值，
- (1.3) — O 指类型 streamoff，
- (1.4) — o 指类型 streamoff 的一个值，
- (1.5) — sz 指类型 streamsize 的一个值，以及
- (1.6) — i 指类型 int 的一个值。

### 表 112 — 位置类型要求

| 表达式 | 返回类型 | 操作语义 | 断言/注释 前置/后置条件 |
|---|---|---|---|
| P(i) | | | p == P(i).<br>注：假设有一个析构函数。 |
| P p(i);<br>P p = i; | | | 后置条件：p == P(i)。 |
| P(o) | fpos | 从偏移量转换 | |
| O(p) | streamoff | 转换为偏移量 | P(O(p)) == p |
| p == q | 可转换为 bool | | == 是等价关系 |
| p != q | 可转换为 bool | !(p == q) | |
| q = p + o<br>p += o | fpos | + 偏移量 | q - o == p |
| q = p - o<br>p -= o | fpos | - 偏移量 | q + o == p |
| o = p - q | streamoff | 距离 | q + o == p |
| streamsize(o) | streamsize | 转换 | streamsize(O(sz)) == sz |
| O(sz) | streamoff | 转换 | streamsize(O(sz)) == sz |

2 [ 注：每个实现都必须为 fpos 对象提供重载运算符，以满足 30.5.4.2 的要求。这些运算符是 fpos 的成员、全局运算符，还是以其他方式提供，未指定。— 结束注 ]

3 返回类型为 traits::pos_type 的值的流操作：P(0/-1) 作为无效值用于指示错误。如果此值用作任何接受 traits::pos_type 类型值的 istream、ostream 或 streambuf 成员的参数，则该函数的行为未定义。

### 30.5.5 类模板 basic_ios [ios]

### 30.5.5.1 概述 [ios.overview]

```cpp
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_ios : public ios_base {
public:
    using char_type      = charT;
    using int_type       = typename traits::int_type;
    using pos_type       = typename traits::pos_type;
    using off_type       = typename traits::off_type;
    using traits_type    = traits;

// 30.5.5.4, flags functions
explicit operator bool() const;
bool operator!() const;
iostate rdstate() const;
void clear(iostate state = goodbit);
void setstate(iostate state);
bool good() const;
bool eof() const;
bool fail() const;
bool bad() const;
iostate exceptions() const;

void exceptions(iostate except);

// 30.5.5.2, constructor/destructor
explicit basic_ios(basic_streambuf<charT, traits>* sb);
virtual ~basic_ios();

// 30.5.5.3, members
basic_ostream<charT, traits>* tie() const;
basic_ostream<charT, traits>* tie(basic_ostream<charT, traits>* tiestr);

basic_streambuf<charT, traits>* rdbuf() const;
basic_streambuf<charT, traits>* rdbuf(basic_streambuf<charT, traits>* sb);

basic_ios& copyfmt(const basic_ios& rhs);

char_type fill() const;
char_type fill(char_type ch);

locale imbue(const locale& loc);

char narrow(char_type c, char dfault) const;
char_type widen(char c) const;

basic_ios(const basic_ios&) = delete;
basic_ios& operator=(const basic_ios&) = delete;

protected:
basic_ios();
void init(basic_streambuf<charT, traits>* sb);
void move(basic_ios& rhs);
void swap(basic_ios& rhs) noexcept;
void set_rdbuf(basic_streambuf<charT, traits>* sb);

};
}
```

### 30.5.5.2 basic_ios 构造函数 [basic.ios.cons]

- 1. 效果：构造 basic_ios 类的一个对象，通过调用 init(sb) 为其成员对象赋予初始值。
   basic_ios();

- 2. 效果：构造 basic_ios 类的一个对象 (30.5.5.7)，其成员对象未初始化。该对象应在首次使用前或销毁前（以先发生者为准）通过调用 basic_ios::init 进行初始化；否则行为未定义。
   basic_ios();

- 3. 备注：析构函数不会销毁 rdbuf()。
   void init(basic_streambuf<charT, traits>* sb);

- 4. 后置条件：此函数的后置条件在表 113 中指示。

### 表 113 — basic_ios::init() 的效果

| 元素 | 值 |
|---|---|
| rdbuf() | sb |
| tie() | 0 |
| rdstate() | 如果 sb 不是空指针，则为 goodbit，否则为 badbit。 |
| exceptions() | goodbit |
| flags() | `skipws | dec` |
| width() | 0 |
| precision() | 6 |
| fill() | widen(' ') |
| getloc() | locale() 返回值的副本 |
| tie() | 一个空指针 |
| rdbuf() | 一个空指针 |
| parray | 一个空指针 |

### 30.5.5.3 成员函数

- 1. `basic_ostream<charT, traits>* tie() const;`
   返回：与流缓冲区控制的序列绑定（同步）的输出序列。

- 2. `basic_ostream<charT, traits>* tie(basic_ostream<charT, traits>* tiestr);`
   要求：如果 tiestr 不为空，则 tiestr 不得通过从 tiestr->tie() 开始遍历绑定流对象的链表而可达。

- 3. 后置条件：tiestr == tie()。

- 4. 返回：tie() 的先前值。

- 5. `basic_streambuf<charT, traits>* rdbuf() const;`
   返回：与流关联的 streambuf 的指针。

- 6. `basic_streambuf<charT, traits>* rdbuf(basic_streambuf<charT, traits>* sb);`
   后置条件：sb == rdbuf()。

- 7. 效果：调用 clear()。

- 8. 返回：rdbuf() 的先前值。

- 9. `locale imbue(const locale& loc);`
   效果：调用 ios_base::imbue(loc) (30.5.3.3)，并且如果 rdbuf() != 0，则调用 rdbuf()->pubimbue(loc) (30.6.3.2.1)。

- 10. 返回：ios_base::imbue() 的先前值。

- 11. `char narrow(char_type c, char dfault) const;`
   返回：use_facet<ctype<char_type> >(getloc()).narrow(c, dfault)

- 12. `char_type widen(char c) const;`
   返回：use_facet<ctype<char_type> >(getloc()).widen(c)

```cpp
char_type fill() const;
```

返回：用于将输出转换填充到指定字段宽度的字符。

```cpp
char_type fill(char_type fillch);
```

后置条件：traits::eq(fillch, fill())。

返回：fill() 的先前值。

```cpp
basic_ios& copyfmt(const basic_ios& rhs);
```

效果：如果 (this == &rhs) 则不执行任何操作。否则，按以下方式将 rhs 的相应成员对象赋值给 *this 的成员对象：

- 1. 以 (*fn)(erase_event, *this, index) 的形式调用每个已注册的回调对 (fn, index)；
- 2. 将 rhs 的相应成员对象赋值给 *this 的成员对象，但以下除外：
  - rdstate()、rdbuf() 和 exceptions() 保持不变；
  - 复制 pword 和 iword 指向的数组的内容，而非指针本身，296 且
  - 如果 *this 中任何新存储的指针值指向存储在 rhs 对象之外的对象，而这些对象在 rhs 销毁时被销毁，则新存储的指针值将被更改为指向新构造的对象副本；
- 3. 以 (*fn)(copyfmt_event, *this, index) 的形式调用从 rhs 复制的每个回调对；
- 4. 调用 exceptions(rhs.exceptions())。

> [ 注：第二次遍历回调对允许将复制的 pword 值清零，或对其引用对象进行深拷贝或引用计数，或采取其他特殊操作。— 结束注 ]

后置条件：此函数的后置条件在表 114 中指示。

### 表 114 — basic_ios::copyfmt() 的效果

| 元素 | 值 |
|---|---|
| rdbuf() | 不变 |
| tie() | rhs.tie() |
| rdstate() | 不变 |
| exceptions() | rhs.exceptions() |
| flags() | rhs.flags() |
| width() | rhs.width() |
| precision() | rhs.precision() |
| fill() | rhs.fill() |
| getloc() | rhs.getloc() |

返回：*this。

```cpp
void move(basic_ios& rhs);
```

后置条件：*this 将具有函数调用前 rhs 所具有的状态，但 rdbuf() 将返回 0。rhs 将处于有效但未指定的状态，但 rhs.rdbuf() 将返回与函数调用前相同的值，且 rhs.tie() 将返回 0。

296) 这暗示了无限量的复制，但实现可以跟踪数组中非零元素的最大值。

