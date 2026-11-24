

（或 string::npos，如果未找到字符）。例如，以下程序

![](img/072322c3be4443731901ac3fb2a79d1a_148_0.png)

输出

![](img/072322c3be4443731901ac3fb2a79d1a_148_1.png)

这是 theString 中首次出现小写字母 a 的位置。

以下是对 find 函数的更多调用示例，假设已执行以下代码段：

```
string str1;
string str2;

str1 = "Programming and Problem Solving";
str2 = "gram";
```

| 函数调用 | 函数返回的值 |
|---|---|
| str1.find("and") | 12 |
| str1.find("Programming") | 0 |
| str1.find("and") | string::npos |
| str1.find("Pro") | 0 |
| str1.find("ro" + str2) | 1 |
| str1.find("Pr" + str2) | string::npos |
| str1.find(' ') | 11 |

在第四个示例中，str1 中有两个子串 "Pro" 的副本，但 find 仅返回第一个副本的位置。还要注意，这些副本可以是独立的单词，也可以是单词的一部分——find 只是尝试匹配参数列表中给定的字符序列。最后一个示例表明，参数可以简单到只有一个字符，甚至是一个空格。

## substr 函数

substr 函数返回字符串的特定子串。假设 myString 是 string 类型，以下是示例函数调用：

```
myString.substr(5, 20)
```

第一个参数是无符号整数，指定字符串中的位置；第二个参数是无符号整数，指定所需子串的长度。函数返回从指定位置开始并延续第二个参数所指定字符数的字符串片段。请注意，substr 不会更改 myString。相反，它返回一个新的临时字符串值，该值是字符串一部分的副本。以下是一些示例，假设已执行以下语句：

```
myString = "Programming and Problem Solving";
```

| 函数调用 | 函数返回值中包含的字符串 |
|---|---|
| myString.substr(0, 7) | "Program" |
| myString.substr(7, 8) | "ming and" |
| myString.substr(10, 0) | "" |
| myString.substr(24, 40) | "Solving" |
| myString.substr(40, 24) | 无；程序因执行错误消息而终止 |

在第三个示例中，指定长度为 0 会产生空字符串作为结果。第四个示例显示，如果第二个参数指定的字符数多于起始位置后存在的字符数，会发生什么情况：substr 返回从起始位置到字符串末尾的字符。最后一个示例说明，第一个参数（位置）不能超过字符串的末尾。

因为 substr 返回 string 类型的值，你可以将其与连接运算符 (+) 一起使用，以复制字符串片段并将它们连接起来形成新字符串。find 和 length 函数在确定要作为参数传递给 substr 的字符串片段的位置和结束位置时很有用。

以下是一个使用 find 和 substr 将字符串拆分为部分的程序。

![](img/072322c3be4443731901ac3fb2a79d1a_149_0.png)

```
index = name.find(' ');
cout << "First Name: " << name.substr(0, index) << endl;
name = name.substr(index+1, name.length()-1);
index = name.find(' ');
cout << "Middle Name: " << name.substr(0, index) << endl;
name = name.substr(index+1, name.length()-1);
cout << "Last Name: " << name;
return 0;
}
```

输出：

![](img/072322c3be4443731901ac3fb2a79d1a_150_0.png)

该程序使用 find 定位第一个空格，并使用 substr 提取从第一个字符开始、延伸到第一个空格之前的子串。该子串存储在 firstName 中。原始字符串被重新定义为包含第一个空格之后直到末尾的字符串。该过程重复以提取中间名。剩余字符串存储在 lastName 中。也许这个过程看起来很平凡—毕竟，我们本可以直接创建三个单独的字符串。但是，在第 4 章中，当我们研究如何从键盘读取字符串时，这个通用算法在将输入字符串拆分为不同部分时将证明很有用。

## 访问字符串中的字符：at 函数

有时，直接按位置访问字符非常有用。C++ 允许我们轻松做到这一点。可以使用 at 函数访问字符串中的单个字符。以下是对该函数的示例调用：

```
someCharVariable = someString.at(somePosition);
```

在字符串中，第一个字符位于位置 1，第二个字符位于位置 2，以此类推。因此，somePosition 的值必须大于等于 0 且小于等于字符串长度减 1。例如，如果 inputStr 是字符串对象，letter 是 char 变量，则语句

```
letter = inputStr.at(2);
```

访问字符串中位置 2 处的字符（第三个字符）并将其复制到 letter。使用超出允许范围的值调用 at 会生成错误消息。

## 转换为小写和大写

在处理字符数据时，你有时可能需要将小写字母转换为大写，或者反之。幸运的是，进行这些转换所需的编程技术很简单——只需调用一个库函数即可。通过头文件 <cctype>，标准库提供了两个名为 toupper 和 tolower 的值返回函数。以下是它们的描述：

| 头文件 | 函数 | 函数类型 | 函数值 |
|---|---|---|---|
| <cctype> | toupper(ch) | char | ch 的大写等价字符；如果 ch 是小写字母；否则为 ch |
| <cctype> | tolower(ch) | char | ch 的小写等价字符；如果 ch 是大写字母；否则为 ch |

*从技术上讲，参数和返回值均为 int 类型。从概念上讲，这些函数操作字符数据。

每个函数返回的值，如果条件不满足，就是原始字符。例如，tolower('M') 返回字符 'm'，而 tolower('+') 返回 '+'。

以下程序使用 toupper 确保字符串的第一个字母是大写。访问第一个字母并将其更改为大写。然后将字符串与删除第一个字符后的原始字符串进行连接。

![](img/072322c3be4443731901ac3fb2a79d1a_151_0.png)

输出：

![](img/072322c3be4443731901ac3fb2a79d1a_151_1.png)

下表总结了本章中我们研究过的字符串和字符操作。

| 函数调用（s 为 string 类型） | 参数类型 | 结果类型 | 结果（返回的值） |
| :--- | :--- | :--- | :--- |
| s.length() | 无 | string::size_type | 字符串中的字符数。 |
| s.find(arg) | string、字符串字面量或 char | string::size_type | 在 s 中找到 arg 的起始位置；如果未找到，结果为 string::npos。 |
| s.substr(pos, len) | | string | 从 s 的位置 pos 开始的最多 len 个字符的子串。如果 len 太大，则表示“直到字符串 s 的末尾”。如果 pos 太大，程序将因异常终止。 |
| s.at(pos) | | char | 返回 s 中位置 pos 处的字符。如果 pos 太大，程序执行将终止。 |
| toupper(ch) | char | char | 如果 ch 是小写，则返回 ch 的大写；否则 ch 保持不变。 |
| tolower(ch) | char | char | 如果 ch 是大写，则返回 ch 的小写；否则 ch 保持不变。 |

*从技术上讲，如果 pos 太大，程序会生成所谓的越界异常。除非我们编写额外的程序代码来显式处理此异常，否则程序会简单地终止并显示诸如 ABNORMAL PROGRAM TERMINATION 之类的消息。使用 C++ 中更高级的功能，可以在程序停止之前捕获此类错误并采取纠正措施。

## 软件工程提示：先理解再修改

当你试图让程序运行并遇到错误时，很想开始修改程序的部分内容以使其工作。别这样！你几乎总是会让事情变得更糟。理解导致错误的原因并仔细思考解决方案至关重要。你唯一应该尝试的是用不同的数据运行程序，以确定意外行为的模式。

没有魔法技巧可以自动修复程序。如果编译器告诉你缺少分号或右花括号，你需要检查程序并准确确定问题所在。也许你不小心输入了冒号而不是分号。或者可能有一个多余的左花括号。

如果问题的来源不明显，一个好的经验法则是离开电脑，去别处安静地查看程序的打印副本。研究表明，那些完全在电脑之外进行调试的人，实际上能在更短的时间内让程序运行，并且最终产生比那些继续在机器上工作的人更好的程序——这再次证明，人类的思维仍然没有机械的替代品。

![](img/072322c3be4443731901ac3fb2a79d1a_152_0.png)

来源：Basili, V. R., 和 Selby, R. W., "Comparing the Effectiveness of Software Testing Strategies," IEEE Trans. on Software Engineering SE-13, no. 12 (1987): 1278-1296.

