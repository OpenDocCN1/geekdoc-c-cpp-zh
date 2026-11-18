

expected by the conversion specification determined in stage 1.

- (2.3) — 阶段 3：存储结果

3 阶段的详细信息如下所示。

## 阶段 1：函数通过以下方式初始化局部变量

```
fmtflags flags = str.flags();
fmtflags basefield = (flags & ios_base::basefield);
fmtflags uppercase = (flags & ios_base::uppercase);
fmtflags boolalpha = (flags & ios_base::boolalpha);
```

对于转换到整型类型，函数根据表 73 所示确定整型转换说明符。该表是有序的。也就是说，条件为真的第一行适用。

### 表 73 — 整型转换

| 类型 | stdio 等价项 |
| :--- | :--- |
| basefield == oct | %o |
| basefield == hex | %X |
| basefield == 0 | %i |
| 有符号整型类型 | %d |
| 无符号整型类型 | %u |

对于转换到浮点类型，说明符为 %g。

对于转换到 void*，说明符为 %p。

如有需要，长度修饰符会按表 74 所示添加到转换规范中。

### 表 74 — 长度修饰符

| 类型 | 长度修饰符 |
| :--- | :--- |
| short | h |
| unsigned short | h |
| long | l |
| unsigned long | l |
| long long | ll |
| unsigned long long | ll |
| double | l |
| long double | L |

## 阶段 2：如果 in == end，则阶段 2 终止。否则，从 in 中取出一个 charT，局部变量仿如下初始化

```
char_type ct = *in;
char c = src[find(atoms, atoms + sizeof(src) - 1, ct) - atoms];
if (ct == use_facet<numpunct<charT> >(loc).decimal_point())
    c = '.';
bool discard =
    ct == use_facet<numpunct<charT> >(loc).thousands_sep()
    && use_facet<numpunct<charT> >(loc).grouping().length() != 0;
```

其中 src 和 atoms 的值仿如下定义：

```
static const char src[] = "0123456789abcdefxABCDEFX+";
char_type atoms[sizeof(src)];
use_facet<ctype<charT> >(loc).widen(src, src + sizeof(src), atoms);
```

针对此 loc 值。

如果 discard 为 true，且 '.' 尚未累积，则会记住该字符的位置，但该字符本身会被忽略。否则，如果 '.' 已经累积，则丢弃该字符且阶段 2 终止。如果未被丢弃，则会检查 c 是否允许作为阶段 1 返回的转换说明符的输入字段的下一个字符。如果允许，则将其累积。

如果该字符被丢弃或累积，则 in 通过 ++in 推进，处理返回到阶段 2 的开头。

## 阶段 3：阶段 2 中累积的字符序列（字段）按头文件 <cstdlib> 中声明的某个函数的规则转换为数值：

- (3.1) — 对于有符号整数值，使用函数 strtoll。
- (3.2) — 对于无符号整数值，使用函数 strtoull。
- (3.3) — 对于 float 值，使用函数 strtof。
- (3.4) — 对于 double 值，使用函数 strtod。
- (3.5) — 对于 long double 值，使用函数 strtold。
- (3.6) 要存储的数值可以是以下之一：
- (3.7) — 零，如果转换函数未转换整个字段。
- (3.8) — 如果要转换为有符号整数类型的字段表示的值过大正（或负）而无法在 val 中表示，则为最大正（或负）可表示值。
- (3.9) — 否则为转换后的值。

所得数值存储在 val 中。如果转换函数未转换整个字段，或者字段表示的值超出可表示值的范围，则将 ios_base::failbit 赋给 err。

- 4 检查数字分组。也就是说，会检查被丢弃分隔符的位置是否与 use_facet<numpunct<charT> >(loc).grouping() 一致。如果不一致，则将 ios_base::failbit 赋给 err。

- 5 无论如何，如果阶段 2 的处理由 in == end 的测试终止，则执行 err |= ios_base::eofbit。

```
iter_type do_get(iter_type in, iter_type end, ios_base& str, ios_base::iostate& err, bool& val) const;
```

- 6 影响：如果 (str.flags()&ios_base::boolalpha) == 0，则输入处理方式与 long 相同，只是如果要将值存储到 val，则值按以下方式确定：如果要存储的值为 0，则存储 false。如果值为 1，则存储 true。否则存储 true 并将 ios_base::failbit 赋给 err。

- 7 否则，目标序列仿如下确定：通过调用 use_facet<numpunct<charT> >(str.getloc()) 获得的 facet 的成员 falsename() 和 truename()。会获取范围 [in, end)（参见 26.2.3）中的连续字符，并仅在必要时与目标序列中的相应位置匹配，以识别唯一匹配。仅在需要获取字符时才将输入迭代器 in 与 end 进行比较。如果目标序列被唯一匹配，则 val 设置为相应的值。否则存储 false 并将 ios_base::failbit 赋给 err。

- 8 in 迭代器始终指向最后一个成功匹配字符之后的一个位置。如果设置了 val，则 err 设置为 str.goodbit；或者，如果在寻找另一个字符进行匹配时发现 (in == end)，则设置为 str.eofbit。如果未设置 val，则 err 设置为 str.failbit；或者，如果失败的原因是 (in == end)，则设置为 (str.failbit|str.eofbit)。[示例：对于 true: "a" 和 false: "abb"，输入序列 "a" 得到 val == true 和 err == str.eofbit；输入序列 "abc" 得到 err = str.failbit，且 in 结束于 'c' 元素。对于目标 true: "1" 和 false: "0"，输入序列 "1" 得到 val == true 和 err == str.goodbit。对于空目标 ("")，任何输入序列都得到 err == str.failbit。— 示例结束]

返回：in。

## 25.4.2.2 类模板 num_put [locale.num.put]

```
namespace std {
template <class charT, class OutputIterator = ostreambuf_iterator<charT>>
class num_put : public locale::facet {
public:
using char_type = charT;
using iter_type = OutputIterator;

explicit num_put(size_t refs = 0);
iter_type put(iter_type s, ios_base& f, char_type fill, bool v) const;
iter_type put(iter_type s, ios_base& f, char_type fill, long v) const;
iter_type put(iter_type s, ios_base& f, char_type fill, long long v) const;
iter_type put(iter_type s, ios_base& f, char_type fill, unsigned long v) const;
iter_type put(iter_type s, ios_base& f, char_type fill, unsigned long long v) const;
iter_type put(iter_type s, ios_base& f, char_type fill, double v) const;
iter_type put(iter_type s, ios_base& f, char_type fill, long double v) const;
iter_type put(iter_type s, ios_base& f, char_type fill, const void* v) const;
static locale::id id;
protected:
~num_put();
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, bool v) const;
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, long v) const;
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, long long v) const;
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, unsigned long v) const;
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, unsigned long long v) const;
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, double v) const;
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, long double v) const;
virtual iter_type do_put(iter_type s, ios_base& f, char_type fill, const void* v) const;
};
}
```

facet num_put 用于将数值格式化为字符序列，例如 ostream。

### 25.4.2.2.1 num_put 成员 [facet.num.put.members]

```
iter_type put(iter_type out, ios_base& str, char_type fill, bool val) const;
iter_type put(iter_type out, ios_base& str, char_type fill, long val) const;
iter_type put(iter_type out, ios_base& str, char_type fill, long long val) const;
iter_type put(iter_type out, ios_base& str, char_type fill, unsigned long val) const;
iter_type put(iter_type out, ios_base& str, char_type fill, unsigned long long val) const;
iter_type put(iter_type out, ios_base& str, char_type fill, double val) const;
iter_type put(iter_type out, ios_base& str, char_type fill, long double val) const;
iter_type put(iter_type out, ios_base& str, char_type fill, const void* val) const;
```

返回：do_put(out, str, fill, val)。

