

和

```cpp
cout << '!' << setw(4) << setfill('#') << 12 << '\n' << "!" << 12 << '\n';
```

生成

!##12
!12

要显式设置浮点数的通用输出格式，请使用
b.setf(ios_base::fmtflags(0), ios_base::floatfield)
参见第 11 章。

## B.8 字符串操作

标准库在 <cctype> 中提供字符分类操作，在 <string> 中提供带有相关操作的字符串，在 <regex> 中提供正则表达式匹配，并在 <cstring> 中提供对 C 风格字符串的支持。

### B.8.1 字符分类

基本执行字符集中的字符可以按如下方式分类：

| 字符分类 |
| :--- |
| isspace(c) c 是否为空白字符（' '、'\t'、'\n' 等）？ |
| isalpha(c) c 是否为字母（'a'..'z'、'A'..'Z'）？（注：不包括 '_'。） |
| isdigit(c) c 是否为十进制数字（'0'..'9'）？ |
| isxdigit(c) c 是否为十六进制数字（十进制数字或 'a'..'f' 或 'A'..'F'）？ |
| isupper(c) c 是否为大写字母？ |
| islower(c) c 是否为小写字母？ |
| isalnum(c) c 是否为字母或十进制数字？ |
| iscntrl(c) c 是否为控制字符（ASCII 0..31 和 127）？ |
| ispunct(c) c 是否不是字母、数字、空白字符或不可见控制字符？ |
| isprint(c) c 是否可打印（ASCII ' '..'~'）？ |
| isgraph(c) c 是否为 isalpha(c) 或 isdigit(c) 或 ispunct(c)？（注：不包括空格。） |

此外，标准库提供了两个用于消除大小写差异的有用函数：

| 大小写转换 |
| --- |
| toupper(c) | c 或 c 的大写等效字符 |
| tolower(c) | c 或 c 的小写等效字符 |

扩展字符集（如 Unicode）受支持，但超出了本书的范围。

### B.8.2 字符串

标准库字符串类 string 是针对字符类型 char 的通用字符串模板 basic_string 的特化；也就是说，string 是 char 的序列：

| 字符串操作 |
| --- |
| s=s2 | 将 s2 赋值给 s；s2 可以是字符串或 C 风格字符串。 |
| s+=x | 在 s 末尾追加 x；x 可以是字符、字符串或 C 风格字符串。 |
| s[i] | 下标访问。 |
| s+s2 | 连接；结果是一个新字符串，包含 s 的字符后跟 s2 的字符。 |
| s==s2 | 字符串值比较；s 或 s2（但不能同时是）可以是 C 风格字符串。 |
| s!=s2 | 字符串值比较；s 或 s2（但不能同时是）可以是 C 风格字符串。 |
| s<s2 | 字符串值的字典序比较；s 或 s2（但不能同时是）可以是 C 风格字符串。 |
| s<=s2 | 字符串值的字典序比较；s 或 s2（但不能同时是）可以是 C 风格字符串。 |
| s>s2 | 字符串值的字典序比较；s 或 s2（但不能同时是）可以是 C 风格字符串。 |
| s>=s2 | 字符串值的字典序比较；s 或 s2（但不能同时是）可以是 C 风格字符串。 |
| s.size() | s 中的字符数。 |
| s.length() | s 中的字符数。 |

| 字符串操作（续） |
|---|
| s.c_str() | s 中字符的 C 风格字符串版本（以空字符结尾）。 |
| s.begin() | 指向第一个字符的迭代器。 |
| s.end() | 指向 s 结束位置之后一个位置的迭代器。 |
| s.insert(pos,x) | 在 s[pos] 之前插入 x；x 可以是字符串或 C 风格字符串。 |
| s.append(x) | 在 s 的最后一个字符之后插入 x；x 可以是字符串或 C 风格字符串。 |
| s.erase(pos) | 从 s[pos] 开始删除 s 的尾部字符。s 的大小变为 pos。 |
| s.erase(pos,n) | 从 s[pos] 开始删除 s 中的 n 个字符。s 的大小变为 max(pos,size-n)。 |
| s.push_back(c) | 追加字符 c。 |
| pos=s.find(x) | 在 s 中查找 x；x 可以是字符、字符串或 C 风格字符串；pos 是找到的第一个字符的索引，或 string::npos（s 末尾之外的位置）。 |
| in>>s | 从 in 读取一个单词到 s。 |

### B.8.3 正则表达式匹配

正则表达式功能位于 <regex> 中。主要函数如下：

- 在（任意长的）数据流中搜索与正则表达式匹配的字符串 – 由 regex_search() 支持
- 将正则表达式与字符串（已知大小）进行匹配 – 由 regex_match() 支持
- 替换匹配项 – 由 regex_replace() 支持；本书未描述；请参阅专家级文本或手册

regex_search() 或 regex_match() 的结果是一组匹配项，通常表示为 smatch：

```cpp
regex row("^[^|]+{  \d+}( \d+)( \d+)$");   // data line
while (getline(in,line)) {   // check data line
    smatch matches;
    if (regex_match(line, matches, row))
        error("bad line", lineno);
}

// check row:
int field1 = from_string<int>(matches[1]);
int field2 = from_string<int>(matches[2]);
int field3 = from_string<int>(matches[3]);
// ...
}
```

正则表达式的语法基于具有特殊含义的字符（第 23 章）：

| 字符 | 含义 |
|---|---|
| . | 任意单个字符（通配符） |
| [ | 字符类 |
| { | 计数 |
| ( | 开始分组 |
| ) | 结束分组 |
| \\ | 下一个字符具有特殊含义 |
| * | 零个或多个 |
| + | 一个或多个 |
| ? | 可选（零个或一个） |
| \| | 替代（或） |
| ^ | 行首；否定 |
| $ | 行尾 |

| 模式 | 含义 |
|---|---|
| { n } | 正好 n 次 |
| { n, } | n 次或更多次 |
| { n,m } | 至少 n 次且最多 m 次 |
| * | 零个或多个，即 {0,} |
| + | 一个或多个，即 {1,} |
| ? | 可选（零个或一个），即 {0,1} |

| 字符类 |
| --- |
| alnum | 任何字母数字字符或下划线 |
| alpha | 任何字母字符 |
| blank | 任何不是行分隔符的空白字符 |
| cntrl | 任何控制字符 |
| d | 任何十进制数字 |
| digit | 任何十进制数字 |
| graph | 任何图形字符 |
| lower | 任何小写字符 |
| print | 任何可打印字符 |
| punct | 任何标点字符 |
| s | 任何空白字符 |
| space | 任何空白字符 |
| upper | 任何大写字符 |
| w | 任何单词字符（字母数字字符） |
| xdigit | 任何十六进制数字字符 |

多个字符类支持简写表示法：

| 字符类缩写 |
| --- |
| \d | 十进制数字 | [[::digit:]] |
| \l | 小写字符 | [[::lower:]] |
| \s | 空格（空格、制表符等） | [[::space:]] |
| \u | 大写字符 | [[::upper:]] |
| \w | 字母、十进制数字或下划线（_） | [[::alnum:]] |
| \D | 非 \d | [[^::digit:]] |
| \L | 非 \l | [[^::lower:]] |
| \S | 非 \s | [[^::space:]] |
| \U | 非 \u | [[^::upper:]] |
| \W | 非 \w | [[^::alnum:]] |

## B.9 数值计算

C++ 标准库为数学（科学、工程等）计算提供了最基本的构建块。

### B.9.1 数值限制

每个 C++ 实现都指定内置类型的属性，以便程序员可以使用这些属性来检查限制、设置哨兵值等。

从 <limits> 中，我们为每个内置或库类型 T 获得 numeric_limits<T>。

此外，程序员可以为用户定义的数值类型 X 定义 numeric_limits<X>。例如：

```cpp
class numeric_limits<float> {
public:
    static const bool is_specialized = true;

    static constexpr int radix = 2; // base of exponent (in this case, binary)
    static constexpr int digits = 24; // number of radix digits in mantissa
    static constexpr int digits10 = 6; // number of base-10 digits in mantissa

    static constexpr bool is_signed = true;
    static constexpr bool is_integer = false;
    static constexpr bool is_exact = false;

    static constexpr float min() { return 1.17549435E-38F; } // example value
    static constexpr float max() { return 3.40282347E+38F; } // example value
    static constexpr float lowest() { return -3.40282347E+38F; } // example value

    static constexpr float epsilon() { return 1.19209290E-07F; } // example value
    static constexpr float round_error() { return 0.5F; } // example value

    static constexpr float infinity() { return /* some value */; }
    static constexpr float quiet_NaN() { return /* some value */; }
    static constexpr float signaling_NaN() { return /* some value */; }
    static constexpr float denorm_min() { return min(); }

    static constexpr int min_exponent = -125; // example value
    static constexpr int min_exponent10 = -37; // example value
    static constexpr int max_exponent = +128; // example value
    static constexpr int max_exponent10 = +38; // example value
};
```

