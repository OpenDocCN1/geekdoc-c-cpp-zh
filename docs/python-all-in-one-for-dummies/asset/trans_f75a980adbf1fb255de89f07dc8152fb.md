
防护的事实是，计算机分不清单词和博洛尼亚三明治。因此，当你连接字符串时，计算机不会自动在你期望的地方插入空格。例如，在以下代码中，full_name 是前三个字符串的连接结果。

```
first_name = "Alan"
middle_init = "C"
last_name = "Simpson"
full_name = first_name + middle_init + last_name
print(full_name)
```

当你运行这段代码来打印 full_name 变量的内容时，你会发现 Python 确实将它们连接成了一个长字符串：

```
AlanCSimpson
```

这种输出本身并没有什么问题，只是我们通常会在单词和人名的各个部分之间加上空格。

因为 Python 不会自动在你认为应该有空格的地方插入空格，所以你需要自己添加。表示单个空格的最简单方法是使用一对引号，中间夹一个空格，如下所示：

```
" "
```

如果你忘记在引号之间加空格，如下所示，你的字符串中就不会有空格，因为引号之间没有空格：

```
""
```

如果你希望输出中有多个空格，可以在引号之间放入多个空格，但通常一个空格就足够了。在以下示例中，你在 first_name 和 last_name 之间加了一个空格。你还在 middle_init 后面加了一个句号和一个空格：

```
first_name = "Alan"
middle_init = "C"
last_name = "Simpson"
full_name = first_name + " " + middle_init + ". " + last_name
print(full_name)
```

这段代码的输出，即 full_name 变量的内容，看起来更像你习惯看到的姓名格式：

```
Alan C. Simpson
```

当然，作为将所有组件和空格连接到新字符串中的替代方案，你可以直接使用 f-string 按所需格式显示姓名，如下面的代码所示。唯一的区别是，你的代码中没有名为 full_name 的变量可用。

```
print(f"{first_name} {middle_init}. {last_name}")
```

## 获取字符串的长度

要确定字符串中有多少个字符，你可以使用内置的 len() 函数（length 的缩写）。长度包括空格，因为空格也是字符，每个空格的长度为 1。空字符串——即字符串中什么都没有，甚至没有空格——的长度为 0。

以下是一些示例。第一行中，你定义一个名为 s1 的变量，并将其赋值为空字符串（一对之间没有任何内容的引号）。s2 变量得到一个空格（一对之间有一个空格的引号）。s3 变量得到一个包含一些字母和空格的字符串。然后，三个 print() 函数分别显示每个字符串的长度：

```
s1 = ""
s2 = " "
s3 = "A B C"
print(len(s1))
print(len(s2))
print(len(s3))
```

执行该代码后的输出如下。当你明白 len() 将字符串的长度测量为字符串中的字符数（包括空格）时，输出就非常合理了：

```
0
1
5
```

## 使用常见字符串运算符

Python 提供了几个用于处理数据序列的运算符。Python 字符串（以及大多数其他编程语言中的字符串）中一个奇怪的地方是，在计数字符时，第一个字符算作 0 而不是 1。这对我们人类来说毫无意义，但计算机这样计数是因为这是最高效的方法。因此，即使图 1-13 中的字符串长度为 5 个字符，该字符串中的最后一个字符也是字母 E，因为第一个字符是编号 0。琢磨一下吧。

图 1-13：字符串中的字符位置从 0 开始，而不是 1。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_106_0.png)

表 1-4 总结了用于处理字符串的 Python 3 运算符。

| 运算符 | 用途 |
| :--- | :--- |
| x in s | 如果字符串 x 在字符串 s 的某处存在，则返回 True。 |
| x not in s | 如果 x 不在字符串 s 中，则返回 True。 |
| s * n or n * s | 将字符串 s 重复 n 次。 |
| s[i] | 字符串 s 中位置 i 处的字符。 |
| s[i:j] | 从字符串 x 中切片，从位置 i 处的字符开始，直到（但不包括）位置 j 处的字符。 |
| s[i:j:k] | 从 i 到 j 以步长 k 对 s 进行切片，其中 k 是任意字符之间的距离。例如，将 k 设置为 2 显示每隔一个字符。将 k 设置为 3 返回每第三个字符，以此类推。 |
| min(s) | 字符串 s 中最小（最低）的字符。 |
| max(s) | 字符串 s 中最大（最高）的字符。 |

图 1-14 显示了在 Jupyter Notebook 中使用字符串运算符的示例。当 print() 函数的输出看起来不正确时，请记住关于 Python 字符串的两个重要事实：

```
>> The first character is always number 0.
>> Every space counts as one character, so don't skip spaces when counting.
```

你可能已经注意到，min(s) 返回一个空格，这意味着空格字符是该字符串中最低的字符。但是，究竟是什么让空格比字母 a 或字母 a“低”呢？简单的答案是字母的 ASCII 编号。你在键盘上可以输入的每个字符，以及许多其他字符，都由美国信息交换标准代码（ASCII）分配了一个编号。

```
s = "Abracadabra Hocus Pocus you're a turtle dove"
# Is there a lowercase letter t that's contained in s?
print("T" in s)
print("t" in s)
# Is there an uppercase letter T that's contained in s?
print("T" in s)
print("t" in s)
print("t" not in s)
# Print each character in a row
print("---" * 15)
print(s)
print("---" * 15)
# Print character in string x
print(s[0])
print(s[1])
# Print characters 32 - 30 from string x
print(s[32:30])
# Print every third character in a starting at zero
print(s[::3])
# Print every third character in a starting at one
print(s[1::3])
# Print lowest character is (a space is lower than the letter a)
print(min(s))
# Print the highest character is s
print(max(s))
# Where is the first uppercase P?
print(s.index("P"))
# Where is the first uppercase P after character 10?
print(s.index("P", 10))
# Note that the returned value still starts counting from zero
print(s[26])
# How many lowercase letters a are in string s?
print(s.count("a"))
print(s.count("z"))
True
False
A
turtle
AddMuppy Tt vv
y
28
5
```

图 1-14：在 Jupyter Notebook 中尝试字符串运算符。

图 1-15 显示了一个包含许多常见字符 ASCII 编号的图表。空格和标点字符比大写字母 A“低”，因为它们的 ASCII 编号更小。大写字母比小写字母“低”，因为它们的 ASCII 编号更小。你是否在想分配给编号 0–31 的字符发生了什么？这些编号也有字符，但它们是控制字符，基本上不可打印且不可见，例如当你按住 Ctrl 键并按下另一个键时。

Python 提供了两个用于处理 ASCII 的函数。ord() 函数以字符作为输入，并返回该字符的 ASCII 编号。例如，print(ord("A")) 返回 65，因为大写字母 A 在 ASCII 图表中是字符 65。chr() 函数则正好相反。你给它一个数字，它返回该数字对应的 ASCII 字符。例如，print(chr(65)) 显示 A，因为 A 在 ASCII 图表中是字符 65。

我在此示例中使用 ASCII 是因为该字符集中的字符相对较少。Unicode 是当今最流行的字符集。它包含与 ASCII 完全相同的字符，此外还有大多数键盘上找不到的许多字符。例如，字符 00A3 是英国英镑符号。要在 Python 中打印 Unicode 字符，请在引号中将数字括起来，前面加上 \u。例如，print('\u00A3') 告诉 Python 打印 Unicode 字符 00A3，即英国英镑符号。

| 编号 | 字符 | 编号 | 字符 | 编号 | 字符 |
|---|---|---|---|---|---|
| 32 | [空格] | 65 | A | 97 | a |
| 33 | ! | 66 | B | 98 | b |
| 34 | " | 67 | C | 99 | c |
| 35 | # | 68 | D | 100 | d |
| 36 | $ | 69 | E | 101 | e |
| 37 | % | 70 | F | 102 | f |
| 38 | & | 71 | G | 103 | g |
| 39 | ' | 72 | H | 104 | h |
| 40 | ( | 73 | I | 105 | i |
| 41 | ) | 74 | J | 106 | j |
| 42 | * | 75 | K | 107 | k |
| 43 | + | 76 | L | 108 | l |
| 44 | , | 77 | M | 109 | m |
| 45 | - | 78 | N | 110 | n |
| 46 | . | 79 | O | 111 | o |
| 47 | / | 80 | P | 112 | p |
| 48 | 0 | 81 | Q | 113 | q |
| 49 | 1 | 82 | R | 114 | r |
| 50 | 2 | 83 | S | 115 | s |
| 51 | 3 | 84 | T | 116 | t |
| 52 | 4 | 85 | U | 117 | u |
| 53 | 5 | 86 | V | 118 | v |
| 54 | 6 | 87 | W | 119 | w |
| 55 | 7 | 88 | X | 120 | x |
| 56 | 8 | 89 | Y | 121 | y |
| 57 | 9 | 90 | Z | 122 | z |
| 58 | : | 91 | [ | 123 | { |
| 59 | ; | 92 | \\ | 124 | \| |
| 60 | < | 93 | ] | 125 | } |
| 61 | = | 94 | ^ | 126 | ~ |
| 62 | > | 95 | _ | 127 | DEL |
| 63 | ? | 96 | ` | 128 | € |
| 64 | @ | | | | |

图 1-15：常见字符的 ASCII 编号。

## 使用方法操作字符串

Python 3 中的每个字符串都被视为一个 _str 对象_（发音为“字符串对象”）。缩写词 _str_ 代表 _string_，这使 Python 3 与早期版本的 Python 有所区别，早期版本将字符串称为 string 对象（即完整拼写 _string_ 而非缩写）。这种命名约定是混淆的主要来源，尤其是对初学者而言。只需记住，在 Python 3 中，_str 全部关于字符串。

Python 提供了许多 _str 方法_（也称为 _字符串方法_）来帮助你处理 str 对象。str 对象方法的一般语法如下：

```
string.methodname(params)
```

其中，_string_ 是你要分析的字符串，_methodname_ 是表 1-5 中的方法名称，_params_ 是你需要传递给方法的任何参数（如果需要）。表 1-5 第一列中的首字母 _s_ 表示“任何字符串”，可以是引号括起来的字符串字面量，也可以是包含字符串的变量名。
