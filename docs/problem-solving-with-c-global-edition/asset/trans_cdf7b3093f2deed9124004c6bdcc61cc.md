

## 运算符优先级

给定框中所有运算符的优先级相同。较高框中的运算符优先级高于较低框中的运算符。当运算符优先级相同时，一元运算符和赋值运算符从右到左执行。例如，x = y = z 表示 x = (y = z)。其他优先级相同的运算符从左到右执行。例如，x + y + z 表示 (x + y) + z。

| Operator | Description |
|---|---|
| :: | 作用域解析运算符 |
| . | 点运算符 |
| -> | 成员选择 |
| [] | 数组下标 |
| () | 函数调用 |
| ++ | 后置递增运算符（放置在变量之后） |
| -- | 后置递减运算符（放置在变量之后） |
| ++ | 前置递增运算符（放置在变量之前） |
| -- | 前置递减运算符（放置在变量之前） |
| ! | 非 |
| - | 一元负号 |
| + | 一元正号 |
| * | 解引用 |
| & | 取地址 |
| new | |
| delete | |
| delete[] | |
| sizeof | |
| * | 乘法 |
| / | 除法 |
| % | 余数（取模） |
| + | 加法 |
| - | 减法 |
| << | 插入运算符（输出） |
| >> | 提取运算符（输入） |
| < | 小于 |
| <= | 小于或等于 |
| > | 大于 |
| >= | 大于或等于 |
| == | 等于 |
| != | 不等于 |
| && | 逻辑与 |
| || | 逻辑或 |
| = | 赋值 |
| += | 加并赋值 |
| *= | 乘并赋值 |
| /= | 除并赋值 |
| -= | 减并赋值 |
| %= | 取模并赋值 |

## ASCII 字符集

仅显示可打印字符。字符编号 32 是空格。

| Code | Character | Code | Character | Code | Character | Code | Character |
|---|---|---|---|---|---|---|---|
| 32 |  | 56 | 8 | 80 | P | 104 | h |
| 33 | ! | 57 | 9 | 81 | Q | 105 | i |
| 34 | " | 58 | : | 82 | R | 106 | j |
| 35 | # | 59 | ; | 83 | S | 107 | k |
| 36 | $ | 60 | < | 84 | T | 108 | l |
| 37 | % | 61 | = | 85 | U | 109 | m |
| 38 | & | 62 | > | 86 | V | 110 | n |
| 39 | ' | 63 | ? | 87 | W | 111 | o |
| 40 | ( | 64 | @ | 88 | X | 112 | p |
| 41 | ) | 65 | A | 89 | Y | 113 | q |
| 42 | * | 66 | B | 90 | Z | 114 | r |
| 43 | + | 67 | C | 91 | [ | 115 | s |
| 44 | , | 68 | D | 92 | \\ | 116 | t |
| 45 | - | 69 | E | 93 | ] | 117 | u |
| 46 | . | 70 | F | 94 | ^ | 118 | v |
| 47 | / | 71 | G | 95 | _ | 119 | w |
| 48 | 0 | 72 | H | 96 | ` | 120 | x |
| 49 | 1 | 73 | I | 97 | a | 121 | y |
| 50 | 2 | 74 | J | 98 | b | 122 | z |
| 51 | 3 | 75 | K | 99 | c | 123 | { |
| 52 | 4 | 76 | L | 100 | d | 124 | \| |
| 53 | 5 | 77 | M | 101 | e | 125 | } |
| 54 | 6 | 78 | N | 102 | f | 126 | ~ |
| 55 | 7 | 79 | O | 103 | g | | |

## 一些库函数

以下列表按函数的用途组织，而非按其所属的库组织。函数声明给出了参数的数量和类型以及返回值的类型。在大多数情况下，函数声明仅给出参数的类型而不给出参数名。（有关此类函数声明的说明，请参见第 4 章中的“函数声明的替代形式”部分。）

### 算术函数

| Function Declaration | Description | Header File |
|---|---|---|
| `int abs(int);` | 绝对值 | cstdlib |
| `long labs(long);` | 绝对值 | cstdlib |
| `double fabs(double);` | 绝对值 | cmath |
| `double sqrt(double);` | 平方根 | cmath |
| `double pow(double, double);` | 返回第一个参数的第二个参数次幂。 | cmath |
| `double exp(double);` | 返回 e（自然对数的底）的参数次幂。 | cmath |
| `double log(double);` | 自然对数（ln） | cmath |
| `double log10(double);` | 以 10 为底的对数 | cmath |
| `double ceil(double);` | 返回大于或等于其参数的最小整数。 | cmath |
| `double floor(double);` | 返回小于或等于其参数的最大整数。 | cmath |

### 输入和输出成员函数

| Form of a Function Call | Description | Header File |
|---|---|---|
| `Stream_Var.open (External_File_Name);` | 将名为 *External_File_Name* 的文件与名为 *Stream_Var* 的流相连。*External_File_Name* 是一个字符串值。 | `fstream` |
| `Stream_Var.fail ( );` | 如果流 *Stream_Var* 上的先前操作（例如 open）失败，则返回 *真*。 | `fstream or iostream` |
| `Stream_Var.close ( );` | 断开流 *Stream_Var* 与其连接的文件。 | `fstream` |
| `Stream_Var.bad ( );` | 如果流 *Stream_Var* 已损坏，则返回 *真*。 | `fstream or iostream` |
| `Stream_Var.eof ( );` | 如果程序尝试读取连接到输入流 *Stream_Var* 的文件中最后一个字符之后的内容，则返回 *真*。否则，返回 *假*。 | `fstream or iostream` |
| `Stream_Var.get (Char_Variable);` | 从输入流 *Stream_Var* 读取一个字符，并将 *Char_Variable* 设置为该字符。不 *跳过* 空白字符。 | `fstream or iostream` |
| `Stream_Var.getline (String_Var, Max_Characters +1);` | 从流 *Stream_Var* 读取一行输入，并将生成的字符串放入 *String_Var*。如果该行长度超过 *Max_Characters*，则仅读取前 *Max_Characters* 个字符。*String_Var* 的声明大小应为 *Max_Characters +1* 或更大。 | `fstream or iostream` |
| `Stream_Var.peek ( );` | 从输入流 *Stream_Var* 读取一个字符并返回该字符。但读取的字符 *不* 从输入流中删除；下一次读取将读取相同的字符。 | `fstream or iostream` |

### 输入和输出成员函数（续）

| Form of a Function Call | Description | Header File |
|---|---|---|
| `Stream_Var.put (Char_Exp);` | 将 Char_Exp 的值写入输出流 Stream_Var。 | fstream or iostream |
| `Stream_Var.putback (Char_Exp);` | 将 Char_Exp 的值放入输入流 Stream_Var，使该值成为从流中读取的下一个输入值。流连接的文件不会更改。 | fstream or iostream |
| `Stream_Var.precision (Int_Exp);` | 指定发送到输出流 Stream_Var 的浮点值小数点后输出的位数。 | fstream or iostream |
| `Stream_Var.width (Int_Exp);` | 设置输出到流 Stream_Var 的下一个值的字段宽度。 | fstream or iostream |
| `Stream_Var.setf(Flag);` | 为向流 Stream_Var 格式化输出设置标志。可能的标志列表请参见显示 6.5。 | fstream or iostream |
| `Stream_Var.unsetf(Flag);` | 为向流 Stream_Var 格式化输出取消设置标志。可能的标志列表请参见显示 6.5。 | fstream or iostream |

### 字符函数

对于所有这些函数，参数的实际类型是 `int`，但出于大多数目的，你可以将参数类型视为 `char`。如果返回值是 `int` 类型的值，则必须执行显式或隐式类型转换才能获得 `char`。

| Function Declaration | Description | Header File |
|---|---|---|
| `bool isalnum(char);` | 如果其参数满足 `isalpha` 或 `isdigit`，则返回 `true`。否则，返回 `false`。 | cctype |
| `bool isalpha(char);` | 如果其参数是大写或小写字母，则返回 `true`。对于其他参数，也可能返回 `true`。详细信息取决于实现。否则，返回 `false`。 | cctype |
| `bool isdigit(char);` | 如果其参数是数字，则返回 `true`。否则，返回 `false`。 | cctype |
| `bool ispunct(char);` | 如果其参数是可打印字符且不满足 `isalnum` 且不是空白字符，则返回 `true`。（这些字符被视为标点字符。）否则，返回 `false`。 | cctype |
| `bool isspace(char);` | 如果其参数是空白字符（例如空格、制表符或换行符），则返回 `true`。否则，返回 `false`。 | cctype |
| `bool iscntrl(char);` | 如果其参数是控制字符，则返回 `true`。否则，返回 `false`。 | cctype |
| `bool islower(char);` | 如果其参数是小写字母，则返回 `true`。否则，返回 `false`。 | cctype |
| `bool isupper(char);` | 如果其参数是大写字母，则返回 `true`。否则，返回 `false`。 | cctype |
| `int tolower(char);` | 返回其参数的小写形式。如果没有小写形式，则返回不变的参数。 | cctype |
| `int toupper(char);` | 返回其参数的大写形式。如果没有大写形式，则返回不变的参数。 | cctype |

