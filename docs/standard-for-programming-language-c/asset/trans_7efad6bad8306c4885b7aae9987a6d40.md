

};

- 分面 num_get 用于从输入序列（例如 istream）中解析数值。

## 22.4.2.1.1 num_get 成员 [facet.num.get.members]

```
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, bool& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, long& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, long long& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned short& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned int& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned long& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned long long& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, float& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, double& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, long double& val) const;
iter_type get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, void*& val) const;
```

- 返回：do_get(in, end, str, err, val)。

## 22.4.2.1.2 num_get 虚函数 [facet.num.get.virtuals]

```
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, bool& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, long& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, long long& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned short& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned int& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned long& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, unsigned long long& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, float& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, double& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, long double& val) const;
iter_type do_get(iterator_type in, iterator_type end, ios_base& str,
    ios_base::iostate& err, void*& val) const;
```

- 效果：从 in 读取字符，并根据 str.flags()、use_facet<ctype<charT>>(loc) 和 use_facet<numpunct<charT>>(loc) 对其进行解释，其中 loc 是 str.getloc()。

此操作的详细过程分为三个阶段

- (2.1) — 阶段 1：确定转换说明符
- (2.2) — 阶段 2：从 `in` 提取字符，并确定与阶段 1 所确定的转换规范所期望的格式相对应的 `char` 值。
- (2.3) — 阶段 3：存储结果

各阶段的详细内容如下所示。

## 阶段 1：函数通过以下方式初始化局部变量

```
fmtflags flags = str.flags();
fmtflags basefield = (flags & ios_base::basefield);
fmtflags uppercase = (flags & ios_base::uppercase);
fmtflags boolalpha = (flags & ios_base::boolalpha);
```

对于转换为整型类型，函数根据表 73 所示确定整型转换说明符。该表是有序的。也就是说，条件为真的第一行适用。

| 状态 | stdio 等价项 |
|---|---|
| basefield == oct | %o |
| basefield == hex | %X |
| basefield == 0 | %i |
| 有符号整型类型 | %d |
| 无符号整型类型 | %u |

对于转换为浮点类型，说明符为 `%g`。

对于转换为 `void*`，说明符为 `%p`。

如有需要，长度修饰符会按表 74 所示添加到转换规范中。

| 类型 | 长度修饰符 |
|---|---|
| short | h |
| unsigned short | h |
| long | l |
| unsigned long | l |
| long long | ll |
| unsigned long long | ll |
| double | l |
| long double | L |

## 阶段 2：如果 `in == end`，则阶段 2 终止。否则，从 `in` 中取出一个 `charT`，并像下面这样初始化局部变量

```
char_type ct = *in;
char c = src[find(atoms, atoms + sizeof(src) - 1, ct) - atoms];
if (ct == use_facet<numpunct<charT> >(loc).decimal_point())
c = '.';
bool discard =
ct == use_facet<numpunct<charT> >(loc).thousands_sep()
&& use_facet<numpunct<charT> >(loc).grouping().length() != 0;
```

其中 src 和 atoms 的值定义如下：

```
static const char src[] = "0123456789abcdefxABCDEFX+-";
char_type atoms[sizeof(src)];
use_facet<ctype<charT>>(loc).widen(src, src + sizeof(src), atoms);
```

针对此 loc 值。

如果 discard 为 true，则如果 ',' 尚未累积，则会记住该字符的位置，但否则会忽略该字符。否则，如果 ',' 已经累积，则会丢弃该字符且阶段 2 终止。如果未丢弃，则会检查 c 是否允许作为阶段 1 返回的转换说明符的输入字段的下一个字符。如果是，则会累积它。

如果该字符被丢弃或累积，则通过 ++in 推进 in，处理返回到阶段 2 的开头。

## 阶段 3：阶段 2 中累积的字符序列（字段）按头文件 <cstdlib> 中声明的某个函数的规则转换为数值：

- (3.1) — 对于有符号整数值，使用函数 strtoll。
- (3.2) — 对于无符号整数值，使用函数 strtoull。
- (3.3) — 对于浮点值，使用函数 strtof。
- (3.4) — 对于双精度值，使用函数 strtod。
- (3.5) — 对于长双精度值，使用函数 strtold。

要存储的数值可以是以下之一：

- (3.6) — 零，如果转换函数未转换整个字段。
- (3.7) — 最大正（或负）可表示值，如果要转换为有符号整型类型的字段表示的值过大正（或负）而无法在 val 中表示。
- (3.8) — 最大正可表示值，如果要转换为无符号整型类型的字段表示的值无法在 val 中表示。
- (3.9) — 否则，为转换后的值。

生成的数值存储在 val 中。如果转换函数未转换整个字段，或者字段表示的值超出可表示值的范围，则将 ios_base::failbit 赋给 err。

- 4 检查数字分组。也就是说，会检查被丢弃的分隔符的位置是否与 use_facet<numpunct<charT>>(loc).grouping() 一致。如果不一致，则将 ios_base::failbit 赋给 err。

- 5 无论如何，如果阶段 2 的处理由 in == end 的测试终止，则执行 err |= ios_base::eofbit。

```
iter_type do_get(iter_type in, iter_type end, ios_base& str, ios_base::iostate& err, bool& val) const;
```

- 6 效果：如果 (str.flags()&ios_base::boolalpha) == 0，则输入将如同针对 long 那样进行，只是如果要将值存储到 val，则值按以下方式确定：如果要存储的值为 0，则存储 false。如果值为 1，则存储 true。否则，存储 true 并将 ios_base::failbit 赋给 err。

- 7 否则，目标序列仿佛通过调用 use_facet<numpunct<charT>>(str.getloc()) 获得的分面的 falsename() 和 truename() 成员来确定。范围 [in, end)（参见 23.2.3）中的连续字符会被获取，并且仅在必要时与目标序列中的相应位置匹配，以识别唯一匹配。输入迭代器 in 仅在获取字符时才与 end 进行比较。如果目标序列被唯一匹配，则 val 设置为相应的值。否则，存储 false 并将 ios_base::failbit 赋给 err。

