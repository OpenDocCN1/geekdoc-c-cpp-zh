

## § 22.4.5.1.1

```
Returns: do_get_date(s, end, str, err, t)
iter_type get_weekday(iter_type s, iter_type end, ios_base& str,
    ios_base::iostate& err, tm* t) const;
iter_type get_monthname(iter_type s, iter_type end, ios_base& str,
    ios_base::iostate& err, tm* t) const;
Returns: do_get_weekday(s, end, str, err, t) or do_get_monthname(s, end, str, err, t)
iter_type get_year(iter_type s, iter_type end, ios_base& str,
    ios_base::iostate& err, tm* t) const;
Returns: do_get_year(s, end, str, err, t)
iter_type get(iter_type s, iter_type end, ios_base& f,
    ios_base::iostate& err, tm* t, char format, char modifier = 0) const;
Returns: do_get(s, end, f, err, t, format, modifier)
iter_type get(iter_type s, iter_type end, ios_base& f,
    ios_base::iostate& err, tm* t, const char_type* fmt,
    const char_type* fmtend) const;
```

要求：[fmt, fmtend) 应为有效范围。

- 效果：函数首先计算 err = ios_base::goodbit。然后进入循环，每次迭代从 s 读取零个或多个字符。除非下文另有说明，否则当以下条件中首先满足任一条件时，循环终止：
  - 表达式 fmt == fmtend 的值为 true。
  - 表达式 err == ios_base::goodbit 的值为 false。
  - 表达式 s == end 的值为 true，此时函数计算 err = ios_base::eofbit | ios_base::failbit。
  - fmt 的下一个元素等于 '%'，可选地后跟一个修饰符字符，再后跟一个转换说明符字符 format，共同构成一个对 ISO/IEC 9945 函数 strptime 有效的转换规范。如果范围 [fmt,fmtend) 中的元素数量不足以明确确定转换规范是否完整且有效，则函数计算 err = ios_base::failbit。否则，函数计算 s = do_get(s, end, f, err, t, format, modifier)，其中当转换规范中没有可选修饰符时，modifier 的值为 '\0'。如果在表达式求值后 err == ios_base::goodbit 仍然成立，则函数将 fmt 递增以指向转换规范末尾之后，并继续循环。
  - 表达式 isspace(*fmt, f.getloc()) 的值为 true，此时函数首先递增 fmt 直到 fmt == fmtend || !isspace(*fmt, f.getloc()) 的值为 true，然后推进 s 直到 s == end || !isspace(*s, f.getloc()) 为 true，最后恢复循环。
  - 从 s 读取的下一个字符与 fmt 指向的元素在不区分大小写的比较中匹配，此时函数计算 ++fmt, ++s 并继续循环。否则，函数计算 err = ios_base::failbit。

[注意：函数使用 f 的语言环境中安装的 ctype<charT> 方面来确定有效的空白字符。函数执行不区分大小写比较的方式或是否在这样做时考虑多字符序列均未指定。]

返回：s

## 22.4.5.1.2 time_get 虚函数

[locale.time.get.virtuals]

```
dateorder do_date_order() const;
```

返回：一个枚举值，指示由日、月、年组成的日期格式的组件首选顺序。250) 如果由 'x' 指定的日期格式包含其他可变组件（例如，儒略日、周数、星期几），则返回 no_order。

```
iter_type do_get_time(iter_type s, iter_type end, ios_base& str, ios_base::iostate& err, tm* t) const;
```

效果：从 s 开始读取字符，直到提取出 time_put<>::put 用于生成 "%H:%M:%S" 格式所需的那些 struct tm 成员和其余格式字符，或者直到遇到错误或序列末尾。

返回：指向被识别为可能属于有效时间的最后一个字符之后的迭代器。

```
iter_type do_get_date(iter_type s, iter_type end, ios_base& str, ios_base::iostate& err, tm* t) const;
```

效果：从 s 开始读取字符，直到提取出 time_put<>::put 用于生成以下格式之一所需的那些 struct tm 成员和其余格式字符，或者直到遇到错误。格式取决于 date_order() 返回的值（如表 92 所示。

### 表 92 — do_get_date 格式效果

| date_order() | 格式 |
| --- | --- |
| no_order | "%m/%d/%y" |
| dmy | "%d/%m/%y" |
| mdy | "%m/%d/%y" |
| ymd | "%y/%m/%d" |
| ydm | "%y/%d/%m" |

实现还可以接受其他由实现定义的格式。

返回：指向被识别为可能属于有效日期的最后一个字符之后的迭代器。

```
iter_type do_get_weekday(iter_type s, iter_type end, ios_base& str,
ios_base::iostate& err, tm* t) const;
iter_type do_get_monthname(iter_type s, iter_type end, ios_base& str,
ios_base::iostate& err, tm* t) const;
```

效果：从 s 开始读取字符，直到提取出星期几或月份的（可能是缩写的）名称。如果找到一个缩写，其后跟着可能匹配全名的字符，则继续读取直到匹配全名或失败。它相应地设置适当的 struct tm 成员。

返回：指向被识别为有效名称一部分的最后一个字符之后的迭代器。

```
iter_type do_get_year(iter_type s, iter_type end, ios_base& str,
ios_base::iostate& err, tm* t) const;
```

250) 此函数仅作为常见格式的便利函数，在有效语言环境中可能返回 no_order。

效果：从 s 开始读取字符，直到提取出一个明确的年份标识符。是否接受两位数的年份号以及（如果接受）假设它们位于哪个世纪由实现定义。相应地设置 t->tm_year 成员。

返回：指向被识别为有效年份标识符一部分的最后一个字符之后的迭代器。

```
iter_type do_get(iter_type s, iter_type end, ios_base& f,
ios_base::iostate& err, tm* t, char format, char modifier) const;
```

要求：t 必须可解引用。

效果：函数首先计算 err = ios_base::goodbit。然后从 s 开始读取字符，直到遇到错误，或者直到提取并赋值了那些 struct tm 成员以及任何其余格式字符，这些成员和字符对应于适用于 ISO/IEC 9945 函数 strptime 的转换指令，该指令通过连接 '%'、修饰符字符（当非 NUL 时）和格式字符形成。当连接无法生成完整的有效指令时，函数保留 t 指向的对象不变并计算 err |= ios_base::failbit。在读取字符后如果 s == end 的值为 true，则函数计算 err |= ios_base::eofbit。

对于 %c、%x 或 %X 等复杂转换指令，或涉及可选修饰符 E 或 O 的指令，当函数无法从输入序列 [s,end) 中明确确定某些或所有 struct tm 成员时，它计算 err |= ios_base::eofbit。在这种情况下，这些 struct tm 成员的值未指定，且可能超出其有效范围。

备注：多次使用同一 struct tm 对象的地址调用 do_get() 是否会更新对象的当前内容或仅覆盖其成员尚未指定。可移植程序在调用函数前必须将对象清零。

返回：指向对于给定格式和修饰符可能属于有效输入序列的最后一个字符之后的迭代器。

## 22.4.5.2 类模板 time_get_byname [locale.time.get.byname]

```
namespace std {
  template <class charT, class InputIterator = istreambuf_iterator<charT> >
  class time_get_byname : public time_get<charT, InputIterator> {
  public:
    typedef time_base::dateorder dateorder;
    typedef InputIterator iter_type;

    explicit time_get_byname(const char*, size_t refs = 0);
    explicit time_get_byname(const string&, size_t refs = 0);
  protected:
    ~time_get_byname();
  };
}
```

## 22.4.5.3 类模板 time_put [locale.time.put]

```
namespace std {
  template <class charT, class OutputIterator = ostreambuf_iterator<charT> >
  class time_put : public locale::facet {
  public:
    typedef charT char_type;
```

