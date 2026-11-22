

- 2. 获取并打印每个条目，按我们想要的输出类型进行适当格式化。
- 3. 处理完所有条目后，执行任何必要的清理和终止操作。同样，纯文本格式不需要特殊处理，但 RTF 版本需要一些结束控制语言。

将来我们可能希望以其他格式写入输出，因此通过设置一个 "switchbox" 来使其可扩展，即一个针对每个输出格式都有一个元素的哈希。每个元素指定要调用哪些函数来执行给定格式的每个输出生成阶段：一个初始化函数、一个条目写入函数和一个清理函数：

```
# switchbox containing formatting functions for each output format
my %switchbox = 
{
    "text" =>        # functions for plain text format
    {
        'init'  =>  undef,    # no initialization needed
        'entry' =>  \&text_format_entry,
        'cleanup' => undef    # no cleanup needed
    },
    "rtf" =>         # functions for RTF format
    {
        'init'  =>  \&rtf_init,
        'entry' =>  \&rtf_format_entry,
        'cleanup' => \&rtf_cleanup
    }
};
```

switchbox 的每个元素都以格式名称（"text" 或 "rtf"）为键。我们将编写脚本，以便在运行时在命令行上指定所需的格式：

```
% ./gen_dir.pl text
% ./gen_dir.pl rtf
```

通过这样设置 switchbox，如果需要，我们可以轻松添加对新格式的支持：

- 1. 为输出生成阶段编写三个格式化函数。
- 2. 向 switchbox 添加一个新元素，定义格式名称并指向输出函数。
- 3. 要以新格式生成输出，请调用 gen_dir.pl 并在命令行上指定格式名称。

以下是根据命令行上的第一个参数选择适当 switchbox 条目的代码。如果命令行上未指定格式名称或指定了无效名称，脚本将生成错误消息并显示允许的名称列表。否则，`$func_hashref` 将指向适当的 switchbox 条目：

```
my $formats = join (', ', sort keys (%switchbox));
# make sure one argument was specified on the command line
@ARGV == 1
or die "Usage: gen_dir.pl format_type\nAllowable formats: $formats\n";
```

```
# determine whether switchbox entry from argument on command line;
# if no entry is found, the format type is invalid
my $func_hashref = Switchbox($ARGV[0]);
```

```
defined ($func_hashref)
or die "Unknown format: $ARGV[0]\nAllowable formats: $formats\n";
```

格式选择代码基于这样一个事实：输出格式名称是 `%switchbox` 哈希中的键。如果给出了有效的格式名称，相应的 switchbox 条目将指向输出函数。如果给出了无效名称，则不存在任何条目。这使得无需将任何名称硬编码到格式选择代码中。这也意味着，如果你向 switchbox 添加新条目，代码会自动检测到它，无需进行任何更改。

如果在命令行上指定了有效的格式名称，前面的代码将设置 `$func_hashref`。其值是指向所选格式的输出打印函数的哈希引用。我们可以使用它来调用初始化函数、获取并打印条目，以及调用清理函数：

```
# invoke the initialization function if there is one
&{$func_hashref->{init}} if defined ($func_hashref->{init});
```

```
# fetch and print entries if there is an entry formatting function
if (defined ($func_hashref->{entry}))
{
my $sth = $dbh->prepare (qq(
SELECT * FROM member ORDER BY last_name, first_name
));
$sth->execute ();
while (my $entry_ref = $sth->fetchrow_hashref ('NAME_lc'))
{
# pass entry by reference to the formatting function
&{$func_hashref->{entry}} ($entry_ref);
}
}
```

```
# invoke the cleanup function if there is one
&{$func_hashref->{cleanup}} if defined ($func_hashref->{cleanup});
```

条目获取循环使用 `fetchrow_hashref()` 是有原因的。如果循环获取的是数组，每个格式化函数都必须知道列的顺序。可以通过访问 `$sth->{NAME}` 属性（其中包含按返回顺序排列的列名）来弄清楚这一点，但何必费事呢？通过使用哈希引用，格式化函数可以直接使用 `$entry_ref->{col_name}` 指定想要的列值。这种技术比使用名称属性要容易得多，并且可以用于我们想要生成的任何格式，因为我们知道我们需要的任何字段都将在哈希中。

剩下要做的就是为每个输出格式编写 switchbox 条目中命名的函数。

### 8.3.1.1 生成纯文本成员列表

对于文本输出格式，不需要初始化或清理调用。我们只需要一个条目格式化函数 text_format_entry()，它接受对成员条目的引用并打印成员的姓名。打印姓名的棘手之处在于处理后缀部分。诸如 "Jr." 或 "Sr." 之类的后缀应前加逗号和空格，而诸如 "II" 或 "III" 之类的后缀应仅前加空格：

- Michael Alvis IV
- Clarence Elgar, Jr.
- Bill Matthews, Sr.
- Mark York II

字母 'I'、'V' 和 'X' 是第 1 到第 39 代罗马数字中使用的唯一字母。我们不太可能需要超出该范围的任何数字，因此可以通过检查后缀值是否匹配以下模式来确定是否添加逗号：

```
/^[IVX]+$/
```

text_format_entry() 中将姓名各部分按正确顺序组合在一起的代码，我们在目录的 RTF 版本中也会用到。因此，与其在 rtf_format_entry() 中重复该代码，不如将其放入一个辅助函数中：

```
sub format_name
{
    my $entry_ref = shift;
    my $Name = $entry_ref->{first_name} . ' ' . $entry_ref->{last_name};
    if (defined ($entry_ref->{suffix})) # there is a name suffix
    {
        # no comma for suffixes of I, II, III, etc.
        $Name .= ',' unless $entry_ref->{suffix} =~ /^[IVX]+$/;
        $Name .= ' ' . $entry_ref->{suffix}
    }
    return ($Name);
}
```

有了 format_name()，打印条目的 text_format_entry() 函数的实现就变得几乎完全简单了：

```
sub text_format_entry
{
    printf "%s\n", format_name ($_[0]);
}
```

### 8.3.1.2 生成富文本格式目录

生成目录的 RTF 版本比生成年度会议节目的成员列表要稍微复杂一些。一方面，我们需要打印每个条目中的更多信息。另一方面，我们需要为每个条目输出一些 RTF 控制语言以实现所需的效果，并在文档的开头和结尾输出一些控制语言。最小的 RTF 文档框架如下：

```
{\rtf0
{\fonttbl {\f0 Times;}}
{\plain \f0 \fs24 }
...document content goes here...
}
```

文档以花括号（'{' 和 '}'）开始和结束，RTF 关键字以反斜杠开头，文档的第一个关键字必须是 \rtfn，其中 n 是文档使用的 RTF 规范的版本号。版本 0 对我们来说足够了。

在文档中，我们指定一个字体表以指示用于条目的字体。字体表信息列在一个组中，该组由包含前导 \fonttbl 关键字和一些字体信息的花括号组成。刚才显示的框架中的字体表将字体编号 0 定义为 Times。（我们只需要一种字体，但如果你想更花哨，可以使用更多。）

接下来的几个指令设置默认格式样式：\plain 选择纯文本格式，\f0 选择字体 0（在字体表中定义为 Times），\fs24 将字体大小设置为 12 点（\fs 后面的数字表示以半点为单位的大小）。无需设置页边距，因为大多数字处理器都会提供合理的默认值。

初始化和清理函数生成文档框架。它们如下所示（注意双反斜杠是为了在输出中得到单个反斜杠）：

```
sub rtf_init
{
    print "{\\rtf0\n";
    print "{\\fonttbl {\\f0 Times;}}\n";
    print "{\\plain \\f0 \\fs24\n";
}
```

```
sub rtf_cleanup
{

