

long v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
long long v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
unsigned long) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
unsigned long long) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
double v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
long double v) const;
virtual iter_type do_put(iter_type, ios_base&, char_type fill,
);
};
}

1 facet num_put 用于将数值格式化为字符序列，例如 ostream。

## 22.4.2.2.1 num_put 成员 [facet.num.put.members]

- iter_type put(iter_type out, ios_base& str, char_type fill,
  bool val) const;
- iter_type put(iter_type out, ios_base& str, char_type fill,
  long val) const;
- iter_type put(iter_type out, ios_base& str, char_type fill,
  long long val) const;
- iter_type put(iter_type out, ios_base& str, char_type fill,
  unsigned long) const;
- iter_type put(iter_type out, ios_base& str, char_type fill,
  unsigned long long) const;
- iter_type put(iter_type out, ios_base& str, char_type fill,
  double val) const;
- iter_type put(iter_type out, ios_base& str, char_type fill,
  long double val) const;
- iter_type put(iter_type out, ios_base& str, char_type fill,
  const void* val) const;

1 返回：do_put(out, str, fill, val)。

## 22.4.2.2.2 num_put 虚函数 [facet.num.put.virtuals]

- iter_type do_put(iter_type out, ios_base& str, char_type fill,
  long val) const;
- iter_type do_put(iter_type out, ios_base& str, char_type fill,
  long long val) const;
- iter_type do_put(iter_type out, ios_base& str, char_type fill,
  unsigned long) const;
- iter_type do_put(iter_type out, ios_base& str, char_type fill,
  unsigned long long) const;
- iter_type do_put(iter_type out, ios_base& str, char_type fill,
  double val) const;
- iter_type do_put(iter_type out, ios_base& str, char_type fill,
  long double val) const;
- iter_type do_put(iter_type out, ios_base& str, char_type fill,
  const void* val) const;

效果：将字符写入序列 out，按需格式化 val。在以下描述中，一个局部变量使用

```
locale loc = str.getloc();
```

此操作的详细信息分几个阶段进行：

- 阶段 1：确定 printf 转换说明符 spec，并确定在当前语言环境为 "C" 语言环境的情况下，使用该转换说明符调用 printf(spec, val) 时 printf (27.9.2) 将打印的字符。
- 阶段 2：通过将阶段 1 确定的每个 char 转换为 charT，使用 use_facet< numpunct<charT> >(str.getloc()) 成员返回的转换和值来调整表示形式。
- 阶段 3：确定需要填充的位置。
- 阶段 4：将序列插入到 out。

各阶段的详细描述如下。

返回：out。

阶段 1：阶段 1 的第一个操作是确定转换说明符。描述此确定的表格使用以下局部变量

```
fmtflags flags = str.flags();
fmtflags basefield = (flags & (ios_base::basefield));
fmtflags uppercase = (flags & (ios_base::uppercase));
fmtflags floatfield = (flags & (ios_base::floatfield));
fmtflags showpos = (flags & (ios_base::showpos));
fmtflags showbase = (flags & (ios_base::showbase));
```

用于描述阶段 1 的所有表格都是有序的。也就是说，第一个条件为真的行适用。没有条件的行是在前面的行都不适用时的默认行为。

对于从非字符类型的整型转换，函数按表 87 所示确定整型转换说明符。

| 状态 | stdio 等效项 |
| :--- | :--- |
| basefield == ios_base::oct | %o |
| (basefield == ios_base::hex) & !uppercase | %x |
| (basefield == ios_base::hex) | %X |
| 对于有符号整型 | %d |
| 对于无符号整型 | %u |

对于从浮点类型转换，函数按表 88 所示确定浮点转换说明符。

对于从整型或浮点类型转换，按表 89 所示在转换说明符中添加长度修饰符。

| 状态 | stdio 等效项 |
|---|---|
| floatfield == ios_base::fixed | %f |
| floatfield == ios_base::scientific && !uppercase | %e |
| floatfield == ios_base::scientific | %E |
| floatfield == (ios_base::fixed \| ios_base::scientific) && !uppercase | %a |
| floatfield == (ios_base::fixed \| ios_base::scientific) | %A |
| !uppercase | %g |
| 否则 | %G |

| 类型 | 长度修饰符 |
|---|---|
| long | l |
| long long | ll |
| unsigned long | l |
| unsigned long long | ll |
| long double | L |
| 否则 | none |

转换说明符可按表 90 所示添加以下可选的附加限定符。

| 类型 | 状态 | stdio 等效项 |
|---|---|---|
| 整型 | flags & showpos | + |
| | flags & showbase | # |
| 浮点型 | flags & showpos | + |
| | flags & showpoint | # |

对于从浮点类型转换，如果 floatfield != (ios_base::fixed \| ios_base::scientific)，则 str.precision() 在转换规范中指定为精度。否则，不指定精度。

对于从 void* 转换，说明符为 %p。

阶段 1 结束时的表示形式由调用 printf(s, val) 将打印的字符组成，其中 s 是上述确定的转换说明符。

阶段 2：除小数点 (.) 之外的任何字符 c 都通过 use_facet<ctype<charT> >(loc).widen( c ) 转换为 charT。

```
const numpunct<charT>& punct = use_facet< numpunct<charT> >(str.getloc());
```

对于算术类型，punct.thousands_sep() 字符按 punct.do_grouping() 返回的值使用 22.4.3.1.2 中描述的方法插入到序列中。

小数点字符 (,) 被 punct.decimal_point() 替换。

阶段 3：一个局部变量初始化为

```
fmtflags adjustfield= (flags & (ios_base::adjustfield));
```

任何填充的位置按表 91 确定。

| 状态 | 位置 |
| :--- | :--- |
| adjustfield == ios_base::left | 在后填充 |
| adjustfield == ios_base::right | 在前填充 |
| adjustfield == internal 且表示中出现符号 | 在符号后填充 |
| adjustfield == internal 且阶段 1 后的表示以 0x 或 0X 开头 | 在 x 或 X 后填充 |
| 否则 | 在前填充 |

如果 str.width() 非零且阶段 2 后序列中的 charT 数量少于 str.width()，则在指示的填充位置向序列添加足够的填充字符，使序列长度达到 str.width()。将调用 str.width(0)。

阶段 4：阶段 3 结束时的 charT 序列通过以下方式输出

```
*out++ = c
```

```
iter_type do_put(iter_type out, ios_base& str, char_type fill, bool val) const;
```

返回：如果 str.flags() & ios_base::boolalpha == 0，则返回 do_put(out, str, fill, (int)val)；否则，获取一个字符串 s，仿佛通过 string_type s = val ? use_facet<ctype<charT> >(loc).truename() : use_facet<ctype<charT> >(loc).falsename()；然后通过 *out++ = c 将 s 中的每个字符 c 插入到 out，并返回 out。

## 22.4.3 数值标点符号 Facet

## 22.4.3.1 类模板 numpunct

```
namespace std { template <class charT> class numpunct : public locale::facet { public: typedef charT char_type; typedef basic_string<charT> string_type; explicit numpunct(size_t refs = 0); char_type decimal_point() const; char_type thousands_sep() const; string grouping() const;
string_type truename() const;
string_type falsename() const;

static locale::id id;

protected:
    ~numpunct(); // virtual
    virtual char_type do_decimal_point() const;
    virtual char_type do_thousands_sep() const;
    virtual string_type do_grouping() const;
    virtual string_type do_truename() const;
    virtual string_type do_falsename() const; // for bool
};
```

numpunct<> 指定数值标点符号。表 81 (22.3.1.1) 要求的特化，即 numpunct<char> 和 numpunct<wchar_t>，提供经典的 "C" 数值格式，即它们包含与 "C" 语言环境中包含的信息等效的信息，或其宽字符对应物，仿佛通过调用 widen 获得。

数值格式的语法如下，其中 digit 表示由 fmtflags 参数值指定的基数集，thousands-sep 和 decimal-point 是相应 numpunct<charT> 成员的结果。整数值的格式为：

```
integer ::= [sign] units
sign ::= plusminus
plusminus ::= '+' | '-'
units ::= digits [thousands-sep units]
digits ::= digit [digits]
```

浮点数值具有：

```
floatval ::= [sign] units [decimal-point [digits]] [e [sign] digits] |
             decimal-point digits [e [sign] digits]
e ::= 'e' | 'E'
```

其中，thousands-seps 之间的数字数量由 do_grouping() 指定。对于解析，如果数字部分不包含千位分隔符，则不应用分组约束。

## 22.4.3.1.1 numpunct 成员 [facet.numpunct.members]

- 1 返回：do_decimal_point()
  char_type decimal_point() const;

- 2 返回：do_thousands_sep()
  char_type thousands_sep() const;

- 3 返回：do_grouping()
  string grouping() const;

- 4 返回：分别为 do_truename() 或 do_falsename()。
  string_type truename() const;
  string_type falsename() const;

246) 转换规范 #o 生成一个前导 0，该 0 不是填充字符。

