

效果：销毁类 ios_base 的一个对象。以 (fn)(erase_event, \*this, index) 的形式调用每个已注册的回调对 (fn, index)（27.5.3.6），时机使得从 fn 内部调用的任何 ios_base 成员函数都具有明确定义的结果。

## 27.5.4 类模板 fpos [fpos]

```
namespace std {
  template <class stateT> class fpos {
    public:
      // 27.5.4.1 Members
      stateT state() const;
      void state(stateT);
    private:
      stateT st; // exposition only
  };
}
```

### 27.5.4.1 fpos 成员 [fpos.members]

`void state(stateT s);`

1. 效果：将 s 赋给 st。

`stateT state() const;`

2. 返回：st 的当前值。

### 27.5.4.2 fpos 要求 [fpos.operations]

1. 允许使用表 127 中指定的操作。在该表中，
   - P 指 fpos 的一个实例，
   - p 和 q 指类型 P 的值，
   - o 指类型 streamoff，
   - 0 指类型 streamoff 的一个值，
   - r 指类型 streamoff 的一个值，
   - sz 指类型 streamsize 的一个值，且
   - i 指类型 int 的一个值。

表 127 — 位置类型要求

| 表达式 | 返回类型 | 操作语义 | 断言/注释 前置/后置条件 |
| :--- | :--- | :--- | :--- |
| P(i) | | | p == P(i)<br>注释：假设有一个析构函数。 |
| P p(i);<br>P p = i; | | | 后置：p == P(i)。 |
| P(o) | fpos | 从偏移量转换 | |
| O(p) | streamoff | 转换为偏移量 | P(0(p)) == p |
| p == q | 可转换为 bool | | == 是等价关系 |
| p != q | 可转换为 bool | !(p == q) | |
| q = p + o | fpos | + 偏移量 | q - p == o == p |
| p += o | | | |
| q = p - o | fpos | - 偏移量 | q + o == p |
| p -= o | | | |
| o = p - q | streamoff | 距离 | q + o == p |
| streamsize(o) | streamsize | 转换 | streamsize(0(sz)) == sz |
| 0(sz) | streamoff | 转换 | streamsize(0(sz)) == sz |

[注：每个实现都必须在 fpos 对象上提供重载运算符以满足 27.5.4.2 的要求。这些运算符是 fpos 的成员、全局运算符还是以其他方式提供，未指定。—— 结束注]

返回类型为 traits::pos_type 的值的流操作会将 P(0(-1)) 作为无效值返回以指示错误。如果将此值用作任何接受 traits::pos_type 类型值的 istream、ostream 或 streambuf 成员的参数，则该函数的行为未定义。

## 27.5.5 类模板 basic_ios [ios]

### 27.5.5.1 概览 [ios.overview]

```
namespace std {
  template <class charT, class traits = char_traits<charT> >
  class basic_ios : public ios_base {
  public:
    // types:
    typedef charT char_type;
    typedef typename traits::int_type int_type;
    typedef typename traits::pos_type pos_type;
    typedef typename traits::off_type off_type;
    typedef traits traits_type;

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

    // 27.5.5.2 Constructor/destructor:
    explicit basic_ios(basic_streambuf<charT,traits>* sb);
    virtual ~basic_ios();
  };
}
```

```
// 27.5.5.3 Members:
basic_ostream<charT,traits>* tie() const;
basic_ostream<charT,traits>& tie(basic_ostream<charT,traits>* tiestr);

basic_streambuf<charT,traits>* rdbuf() const;
basic_streambuf<charT,traits>* rdbuf(basic_streambuf<charT,traits>* sb);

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
void init(basic_streambuf<charT,traits>* sb);
void move(basic_ios& rhs);
void move(basic_ios&& rhs);
void swap(basic_ios& rhs) noexcept;
void set_rdbuf(basic_streambuf<charT, traits>* sb);

};
```

### 27.5.5.2 basic_ios 构造函数 [basic.ios.cons]

```
explicit basic_ios(basic_streambuf<charT,traits>* sb);
```

1. 效果：构造 basic_ios 类的一个对象，通过调用 init(sb) 为其成员对象赋初值。

```
basic_ios();
```

2. 效果：构造 basic_ios 类（27.5.3.7）的一个对象，其成员对象未初始化。该对象应在首次使用或销毁之前（以先发生者为准）通过调用 basic_ios::init 进行初始化；否则行为未定义。

```
~basic_ios();
```

3. 备注：析构函数不会销毁 rdbuf()。

```
void init(basic_streambuf<charT,traits>* sb);
```

后置条件：此函数的后置条件在表 128 中指示。

表 128 — basic_ios::init() 效果

| 元素 | 值 |
|---|---|
| rdbuf() | sb |
| tie() | 0 |
| rdstate() | 如果 sb 不是空指针，则为 goodbit，否则为 badbit。 |
| exceptions() | goodbit |
| flags() | skipws \| dec |
| width() | 0 |
| precision() | 6 |
| fill() | widen( ' ' ); |
| getloc() | locale() 返回值的副本 |
| iarray | 空指针 |
| parray | 空指针 |

### 27.5.5.3 成员函数 [basic.ios.members]

`basic_ostream<charT,traits>* tie() const;`

1. 返回：与流缓冲区控制的序列绑定（同步）的输出序列。

`basic_ostream<charT,traits>* tie(basic_ostream<charT,traits>* tiestr);`

2. 要求：如果 tiestr 不为空，则 tiestr 不得通过从 tiestr->tie() 开始遍历绑定流对象链表而可达。
3. 后置条件：tiestr == tie()。
4. 返回：tie() 的先前值。

`basic_streambuf<charT,traits>* rdbuf() const;`

5. 返回：与流关联的 streambuf 的指针。

`basic_streambuf<charT,traits>* rdbuf(basic_streambuf<charT,traits>* sb);`

6. 后置条件：sb == rdbuf()。
7. 效果：调用 clear()。
8. 返回：rdbuf() 的先前值。

`locale imbue(const locale& loc);`

9. 效果：调用 ios_base::imbue(loc)（27.5.3.3），并且如果 rdbuf()!=0 则调用 rdbuf()->pubimbue(loc)（27.6.3.2.1）。
10. 返回：ios_base::imbue() 的先前值。

`char narrow(char_type c, char dfault) const;`

11. 返回：use_facet< ctype<char_type> >(getloc()).narrow(c,dfault)

`char_type widen(char c) const;`

12. 返回：use_facet< ctype<char_type> >(getloc()).widen(c)

`char_type fill() const;`

13. 返回：用于将输出转换填充（填充）到指定字段宽度的字符。

```
char_type fill(char_type fillch);
```

14. 后置条件：traits::eq(fillch, fill())
15. 返回：fill() 的先前值。

```
basic_ios& copyfmt(const basic_ios& rhs);
```

16. 效果：如果 (this == &rhs) 则不执行任何操作。否则，按如下方式将 rhs 的相应成员对象赋给 *this 的成员对象：
1. 以 (fn)(erase_event, *this, index) 的形式调用每个已注册的回调对 (fn, index)；
2. 将 rhs 的相应成员对象赋给 *this 的成员对象，但以下除外：
   - rdbuf()、rdstate() 和 exceptions() 保持不变；
   - pword 和 iword 所指向的数组的内容被复制，而非指针本身；302 且
   - 如果 *this 中任何新存储的指针值指向 rhs 对象之外的对象，且这些对象在 rhs 销毁时被销毁，则新存储的指针值将被修改为指向新构造的对象副本；
3. 以 (fn)(copyfmt_event, *this, index) 的形式调用从 rhs 复制的每个回调对；
4. 调用 exceptions(rhs.except())。

17. 注：第二次遍历回调对允许将复制的 pword 值清零，或对其引用对象进行深拷贝或引用计数，或采取其他特殊操作。

18. 后置条件：此函数的后置条件在表 129 中指示。

表 129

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

19. 返回：*this。

```
void move(basic_ios& rhs);
void move(basic_ios&& rhs);
```

20. 后置条件：*this 应具有函数调用前 rhs 所具有的状态，但 rdbuf() 应返回 0。rhs 应处于有效但未指定的状态，但 rhs.rdbuf() 应返回与函数调用前相同的值，且 rhs.tie() 应返回 0。

```
void swap(basic_ios& rhs) noexcept;
```

392) 这暗示了无限量的复制，但实现可以跟踪数组中非零元素的最大值。

