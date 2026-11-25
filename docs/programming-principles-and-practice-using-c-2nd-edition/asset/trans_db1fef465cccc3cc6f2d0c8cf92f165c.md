

请记住，我们让 istringstream 以常规方式处理常见的空白字符（例如，换行符和空格），因此不需要对这些字符做任何特殊处理。

这就留下一个神秘的函数：

```
Punct_stream::operator bool()
{
    return !(source.fail() || source.bad()) && buffer.good();
}
```

istream 的常规用法是测试 >> 的结果。例如：

```
while (ps>>s) { /* ... */ }
```

这意味着我们需要一种方法，将 ps>>s 的结果视为布尔值。ps>>s 的结果是一个 Punct_stream，因此我们需要一种方法将 Punct_stream 隐式转换为 bool。这就是 Punct_stream 的 operator bool() 所做的。名为 operator bool() 的成员函数定义了向 bool 的转换。特别是，如果 Punct_stream 上的操作成功，它将返回 true。

现在我们可以编写程序了：

```
int main()
{
    // given text input, produce a sorted list of all words in that text
    // ignore punctuation and case differences
    // eliminate duplicates from the output

    Punct_stream ps (cin);
    ps.whitespace(";.,?!()"{}"<>\&$#%^*-+=~|"); // note \" means " in string
    ps.case_sensitive(false);

    cout << "please enter words\n";
    vector<string> vs;
    for (string word; ps>>word; )
        vs.push_back(word); // read words

    sort(vs.begin(),vs.end()); // sort in lexicographical order
    for (int i=0; i<vs.size(); ++i) // write dictionary
        if (i==0 || vs[i]!=vs[i-1]) cout << vs[i] << "\n";
}
```

这将从输入中生成一个正确排序的单词列表。测试

```
if (i==0 || vs[i]!=vs[i-1])
```

将抑制重复项。将以下输入提供给此程序：

世界上只有两种编程语言：人们抱怨的语言，和人们不使用的语言。

它将输出

```
about
and
are
complain
don't
kind
languages
of
only
people
that
there
two
use
```

为什么我们得到 don't 而不是 don't？我们在 whitespace() 调用中遗漏了单引号。

注意：Punct_stream 在许多重要且有用的方面表现得像 istream，但它并非真正的 istream。例如，我们无法使用 rdstate() 查询其状态，eof() 未定义，我们也没有费心提供读取整数的 >>。重要的是，我们不能将 Punct_stream 传递给期望 istream 的函数。我们能定义一个真正的 istream 的 Punct_istream 吗？可以，但我们目前还没有完成这一高超技巧所需的编程经验、设计概念和语言特性（如果你——晚得多——想回到这个问题，你需要在专家级指南或手册中查找流缓冲区）。

你觉得 Punct_stream 易于阅读吗？你觉得解释易于跟随吗？你觉得自己能写出它吗？如果几天前你还是个真正的新手，诚实的答案很可能是“不，不，不！”甚至“不，不！不ooo！——你疯了？”我们理解——对最后一个问题/爆发的回答是“不，至少我们不这么认为。”本示例的目的是

- 展示一个比较现实的问题及其解决方案
- 展示用相对简单的手段可以实现什么
- 为一个看似简单的问题提供易于使用的解决方案
- 说明接口与实现之间的区别

要成为程序员，你需要阅读代码，而不仅仅是精心打磨的教育问题的解决方案。这是一个示例。再过几天或几周，这对你来说将变得易于阅读，你会寻找改进解决方案的方法。

思考这个示例的一种方法是将其视为相当于老师在英语初学者课程中加入一些地道的英语俚语，以增添些许色彩并活跃气氛。

## 11.8 还有更多内容

I/O 的细节似乎无穷无尽。很可能确实如此，因为它们仅受限于人类的创造力和任性。例如，我们尚未考虑自然语言所暗示的复杂性。英语中写作 12.5 的内容，在大多数其他欧洲语言中通常表示为 12,5。自然，C++ 标准库提供了处理该问题以及许多其他特定于自然语言的 I/O 方面的设施。你如何书写汉字？你如何比较使用马拉雅拉姆字符编写的字符串？有答案，但它们远超本书范围。如果你需要知道，请查阅更专业或更高级的书籍（例如 Langer, Standard C++ IOStreams and Locales，以及 Stroustrup, The C++ Programming Language）以及库和系统文档。查找“locale”；这通常是用于处理自然语言差异的设施所应用的术语。

复杂性的另一来源是缓冲：标准库 iostreams 依赖于名为 streambufs 的概念。对于使用 iostreams 进行高级工作——无论是出于性能还是功能考虑——这些 streambufs 是不可避免的。如果你感到需要定义自己的 iostreams 或将 iostreams 调整到新的数据源/接收器，请参阅 Stroustrup 的 The C++ Programming Language 第 38 章或你的系统文档。

使用 C++ 时，你也可能遇到 C 标准 printf()/scanf() 系列 I/O 函数。如果遇到，请在 §27.6、§B.11.2 或 Kernighan 和 Ritchie 的优秀 C 教材（The C Programming Language）或网上无数来源中查找。每种语言都有自己的 I/O 设施；它们各不相同，大多有特点，但大多数以各种奇怪的方式反映了我们在第 10 章和第 11 章中介绍的相同基本概念。

标准库 I/O 设施在附录 B 中总结。

相关主题图形用户界面（GUI）在第 12 章至第 16 章中描述。

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_440_0.png)

## 练习

- 1. 启动一个名为 Test_output.cpp 的程序。声明一个整数 birth_year 并将其赋值为你出生的年份。
- 2. 以十进制、十六进制和八进制形式输出你的 birth_year。
- 3. 为每个值标记所使用的进制名称。
- 4. 你是否使用制表符将输出对齐成列？如果没有，请执行此操作。
- 5. 现在输出你的年龄。
- 6. 出现问题了吗？发生了什么？将输出修复为十进制。
- 7. 回到第 2 步，使你的输出为每个输出显示进制。
- 8. 尝试以八进制、十六进制等读取：
  ```cpp
  cin >> a >> oct >> b >> hex >> c >> d;
  cout << a << '\t' << b << '\t' << c << '\t' << d << '\n';
  ```
  使用以下输入运行此代码：
  ```
  1234 1234 1234 1234
  ```
  解释结果。
- 9. 编写一些代码，三次打印数字 1234567.89，首先使用 defaultfloat，然后是 fixed，最后是 scientific 形式。哪种输出形式为用户提供了最准确的表示？解释原因。
- 10. 为你自己和至少五位朋友制作一个简单的表格，包括姓、名、电话号码和电子邮件地址。尝试不同的字段宽度，直到你对表格的呈现效果满意为止。

## 复习

- 1. 为什么 I/O 对程序员来说很棘手？
- 2. 符号 << hex 有什么作用？
- 3. 十六进制数在计算机科学中用于什么？为什么？
- 4. 列出你可能希望为格式化整数输出实现的一些选项。
- 5. 什么是操纵符？
- 6. 十进制的前缀是什么？八进制呢？十六进制呢？
- 7. 浮点值的默认输出格式是什么？
- 8. 什么是字段？
- 9. 解释 setprecision() 和 setw() 的作用。
- 10. 文件打开模式的用途是什么？
- 11. 以下哪个操纵符不会“粘住”：hex, scientific, setprecision(), showbase, setw？
- 12. 字符 I/O 和二进制 I/O 有什么区别？
- 13. 举例说明什么时候使用二进制文件而不是文本文件可能更有益。
- 14. 举出 stringstream 有用的两个例子。
- 15. 什么是文件位置？
- 16. 如果将文件位置定位在文件末尾之后会发生什么？
- 17. 什么时候你会更喜欢面向行的输入而不是类型特定的输入？
- 18. isalnum(c) 有什么作用？

## 术语

- binary
- character
- classification
- decimal
- defaultfloat
- file positioning
- fixed
- hexadecimal
- irregularity
- line-oriented input
- manipulator
- nonstandard separator
- noshowbase
- octal
- output formatting
- regularity
- scientific
- setprecision()
- showbase

## 习题

- 1. 编写一个程序，读取文本文件并将其输入转换为全小写，生成一个新文件。
- 2. 编写一个程序，给定文件名和一个单词，输出包含该单词的每一行及其行号。提示：getline()。
- 3. 编写一个程序，从文件中删除所有元音（“disemvowels”）。例如，Once upon a time! 变为 nc pn tm!。出乎意料的是，结果通常仍然可读；试着在你的朋友身上试试。
- 4. 编写一个名为 multi_input.cpp 的程序，提示用户使用 0 和 0x 进制后缀以八进制、十进制或十六进制的任意组合输入多个整数；正确解释这些数字；并将它们转换为十进制形式。然后你的程序应该以适当间距的列输出这些值，如下所示：
  0x43 hexadecimal converts to 67 decimal
  0123 octal converts to 83 decimal
  65 decimal converts to 65 decimal
- 5. 编写一个程序，读取字符串，并为每个字符串输出每个字符的字符分类，如 §11.6 中介绍的字符分类函数所定义。请注意，一个字符可以有多个分类（例如，x 既是字母也是字母数字字符）。
- 6. 编写一个程序，将标点符号替换为空白字符。考虑 .（句点）、;（分号）、,（逗号）、?（问号）、-（破折号）、’（单引号

