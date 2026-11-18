

## 25.4.2.2.2 num_put 虚函数

```
iter_type do_put(iter_type out, ios_base& str, char_type fill, long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, long long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, unsigned long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, unsigned long long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, signed long long val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, double val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, long double val) const;
iter_type do_put(iter_type out, ios_base& str, char_type fill, const void* val) const;
```

效果：将字符写入序列 out，按需格式化 val。在以下描述中，一个局部变量通过以下方式初始化：

```
locale loc = str.getloc();
```

此操作的详细过程分为几个阶段：

- 阶段 1：确定打印转换说明符 spec，并确定在假设当前语言环境为 "C" 语言环境的情况下，使用此转换说明符调用 printf(spec, val) 时 printf (30.11) 会打印的字符。
- 阶段 2：通过将阶段 1 确定的每个 char 使用 use_facet<numpunct<charT>>(str.getloc()) 成员返回的转换和值转换为 charT 来调整表示形式。
- 阶段 3：确定需要填充的位置。
- 阶段 4：将序列插入 out。

各阶段的详细描述如下。

返回：out。

### 阶段 1：阶段 1 的第一个操作是确定转换说明符。描述此确定过程的表格使用以下局部变量

```
fmtflags flags = str.flags();
fmtflags basefield = (flags & (ios_base::basefield));
fmtflags uppercase = (flags & (ios_base::uppercase));
fmtflags floatfield = (flags & (ios_base::floatfield));
fmtflags showpos = (flags & (ios_base::showpos));
fmtflags showbase = (flags & (ios_base::showbase));
fmtflags showpoint = (flags & (ios_base::showpoint));
```

用于描述阶段 1 的所有表格均为有序表格。也就是说，第一个条件为真的行适用。没有条件的行是当前面的行都不适用时的默认行为。

对于从非字符类型的整型转换，函数根据表 75 确定整型转换说明符。

| 状态 | stdio 等价 |
| --- | --- |
| basefield == ios_base::oct | %o |
| (basefield == ios_base::hex) && uppercase | %X |
| basefield == ios_base::hex | %x |
| 对于有符号整型 | %d |
| 对于无符号整型 | %u |

对于从浮点类型转换，函数根据表 76 确定浮点转换说明符。

| 状态 | stdio 等价 |
| --- | --- |
| floatfield == ios_base::fixed | %f |
| floatfield == ios_base::scientific && !uppercase | %e |
| floatfield == ios_base::scientific | %E |
| floatfield == (ios_base::fixed | ios_base::scientific) && !uppercase | %a |
| floatfield == (ios_base::fixed | ios_base::scientific) | %A |
| !uppercase | %g |
| 否则 | %G |

对于从整型或浮点类型转换，根据表 77 向转换说明符添加长度修饰符。

| 类型 | 长度修饰符 |
| --- | --- |
| long | l |
| long long | ll |
| unsigned long | l |
| unsigned long long | ll |
| long double | L |
| 否则 | 无 |

转换说明符可选的附加限定符如前置，如表 78 所示。

| 类型 | 状态 | stdio 等价 |
| --- | --- | --- |
| 整型 | showpos | + |
| | showbase | # |
| 浮点型 | showpos | + |
| | showpoint | # |

对于从浮点类型转换，如果 floatfield != (ios_base::fixed | ios_base::scientific)，则 str.precision() 被指定为转换说明中的精度。否则，不指定精度。

对于从 void* 转换，说明符为 %p。

阶段 1 结束时的表示形式由调用 printf(s, val) 所打印的 char 组成，其中 s 为上述确定的转换说明符。

### 阶段 2：除小数点 (.) 之外的任何字符 c 都通过 use_facet<ctype<charT>>(loc).widen( c ) 转换为 charT

局部变量 punct 通过 const numpunct<charT>& punct = use_facet<numpunct<charT>>(str.getloc()) 初始化；

对于算术类型，根据 punct.do_grouping() 返回的值，使用 25.4.3.1.2 中描述的方法将 punct.thousands_sep() 字符插入序列。小数点字符 (.) 被替换为 punct.decimal_point()

### 阶段 3：局部变量按以下方式初始化

```
fmtflags adjustfield = (flags & (ios_base::adjustfield));
// 240)
```

填充位置根据表 79 确定。

| 状态 | 位置 |
| --- | --- |
| adjustfield == ios_base::left | 填充在后 |
| adjustfield == ios_base::right | 填充在前 |
| adjustfield == internal 且表示中出现符号 | 填充在符号之后 |
| adjustfield == internal 且阶段 1 后的表示以 0x 或 0X 开头 | 填充在 x 或 X 之后 |
| 否则 | 填充在前 |

如果 str.width() 非零且阶段 2 后序列中的 charT 数量少于 str.width()，则在指示的填充位置向序列添加足够的填充字符，使序列长度达到 str.width()。会调用 str.width(0)。

### 阶段 4：阶段 3 结束时的 charT 序列通过以下方式输出

```
*out++ = c
```

```
iter_type do_put(iter_type out, ios_base& str, char_type fill, bool val) const;
```

返回：如果 str.flags() & ios_base::boolalpha == 0，则返回 do_put(out, str, fill, (int)val)；否则，获取一个字符串 s，仿佛通过 string_type s = val ? use_facet<numpunct<charT>>(loc).truename() : use_facet<numpunct<charT>>(loc).falsename()；

然后通过 *out++ = c 将 s 中的每个字符 c 插入 out 并返回 out。

## 25.4.3.1 数值标点语环 [facet.numpunct]

### 25.4.3.1.1 类模板 numpunct [locale.numpunct]

```
namespace std {
  template <class charT>
  class numpunct : public locale::facet {
  public:
    using char_type = charT;
    using string_type = basic_string<charT>;
    explicit numpunct(size_t refs = 0);
    char_type decimal_point() const;
    char_type thousands_sep() const;
    string grouping() const;
  }
}
```

```
string_type truename() const;
string_type falsename() const;

static locale::id id;

protected:
    ~numpunct(); // virtual
    virtual char_type do_decimal_point() const;
    virtual char_type do_thousands_sep() const;
    virtual string do_grouping() const;
    virtual string_type do_truename() const; // for bool
    virtual string_type do_falsename() const; // for bool
};
```

- 1 numpunct<> 指定数值标点。表 69 (25.3.1.1.1) 要求的特化，即 numpunct<char> 和 numpunct<wchar_t>，提供经典的 "C" 数值格式，即它们包含与 "C" 语言环境中包含的信息等价的信息，或其宽字符对应物，仿佛通过调用 widen 获得。

- 2 数值格式的语法如下，其中 digit 表示由 fmtflags 参数值指定的基数集，thousands-sep 和 decimal-point 是相应 numpunct<charT> 成员的结果。整数值的格式为：

```
integer ::= [sign] units
sign ::= plusminus
plusminus ::= '+' | '-'
units ::= digits [thousands-sep units]
digits ::= digit [digits]
```

浮点值的格式为：

```
floatval ::= [sign] units [decimal-point [digits] [e [sign] digits] |
e ::= 'e' | 'E'
```

其中 thousands-sep 之间的数字数量由 do_grouping() 指定。对于解析，如果部分中的数字不包含千位分隔符，则不应用分组约束。

### 25.4.3.1.2 numpunct 成员 [facet.numpunct.members]

```
char_type decimal_point() const;
```

- 1 返回：do_decimal_point()。

```
char_type thousands_sep() const;
```

- 2 返回：do_thousands_sep()。

```
string grouping() const;
```

- 3 返回：do_grouping()。

```
string_type truename() const;
string_type falsename() const;
```

- 4 分别返回：do_truename() 或 do_falsename()。

