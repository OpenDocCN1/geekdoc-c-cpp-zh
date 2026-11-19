

## 第 17.4 节

### 17.4（求级数和）
编写一个递归函数来计算以下级数：
f(n) = 1 + 1/4 + 1/9 + ... + 1/n^2

编写一个测试程序，显示 n = 1, 2, ..., 15 时的 f(n)。

### 17.5（求级数和）
编写一个递归函数来计算以下级数：
f(n) = 1/3 + 1/8 + 1/15 + ... + 1/(n(n + 2))

编写一个测试程序，显示 n = 1, 2, ..., 15 时的 f(n)。

### 17.6（求级数和）
编写一个递归函数来计算以下级数：
f(n) = 1 + 3/4 + 3/5 + 1/2 + ... + 3/(n + 2)

编写一个测试程序，显示 n = 1, 2, ..., 15 时的 f(n)。

### 17.7（回文串）
修改清单 17.3 RecursivePalindrome.cpp，使程序统计 isPalindrome 函数被调用的次数。（提示：使用全局变量，每次调用函数时将其递增。）

## 第 17.4 节

### 17.8（统计偶数和奇数位数）
编写一个递归函数，使用以下函数头显示整数中偶数和奇数位数的个数：
void evenAndOddCount(int value)

编写一个测试程序，提示用户输入一个整数，并显示其中偶数和奇数位数的个数。

### 17.9（逆序打印字符串中的字符）
编写一个递归函数，使用以下函数头在控制台上逆序显示字符串：
void reverseDisplay(const string & s)

例如，reverseDisplay("abcd") 显示 dcba。编写一个测试程序，提示用户输入一个字符串并显示其逆序。

### 17.10（字符串中指定字符的出现次数）
编写一个递归函数，使用以下函数头查找字符串中指定字母出现的次数：
int count(const string & s, char a)

例如，count("Welcome", 'e') 返回 2。编写一个测试程序，提示用户输入一个字符串和一个字符，并显示该字符在字符串中出现的次数。

### 17.11（使用递归计算整数中各位数字的乘积）
编写一个递归函数来计算整数中各位数字的乘积。使用以下函数头：
int productDigits(int n)

例如，productDigits(912) 返回 9 * 1 * 2 = 18。编写一个测试程序，提示用户输入一个整数并显示各位数字的乘积。

## 第 17.5 节

### 17.12（逆序打印字符串中的字符）
使用辅助函数将子字符串的高索引传递给函数，重写编程练习 17.9。辅助函数头如下：

```
void reverseDisplay(const string& s, int high)
```

### 17.13（查找数组中的最小数）
编写一个递归函数，返回数组中的最小整数。编写一个测试程序，提示用户输入五个整数的列表并显示最小整数。

### *17.14（查找字符串中的小写字母数量）
编写一个递归函数，返回字符串中小写字母的数量。你需要定义以下两个函数。第二个是递归辅助函数。

```
int getNumberOfLowercaseLetters(const string& s)
int getNumberOfLowercaseLetters(const string& s, int low)
```

编写一个测试程序，提示用户输入一个字符串并显示字符串中小写字母的数量。

### *17.15（字符串中空格字符的出现次数）
编写一个递归函数，返回字符串中空格字符的总数。你需要定义以下两个函数。第二个是递归辅助函数。

```
int numberOfSpaces(const string& s)
int numberOfSpaces(const string& s, int i)
```

编写一个测试程序，提示用户输入一个字符串，调用该函数，并显示字符串中空格的数量。

## 第 17.6 节

### *17.16（汉诺塔）
修改清单 17.7 TowersOfHanoi.cpp，使程序计算将 n 个盘子从塔 A 移动到塔 B 所需的移动次数。（提示：使用全局变量，每次调用函数时将其递增。）

## 综合练习

### ***17.17（字符串排列）
编写一个递归函数，打印字符串的所有排列。例如，对于字符串 abc，其排列为

- abc
- acb
- bac
- bca
- cab
- cba

（提示：定义以下两个函数。第二个是辅助函数。）

```
void displayPermutation(const string& s)
void displayPermutation(const string& s1, const string& s2)
```

第一个函数只是调用 displayPermutation("", s)。第二个函数使用循环将一个字符从 s2 移动到 s1，并用新的 s1 和 s2 递归调用自身。基本情况是 s2 为空，并将 s1 打印到控制台。

编写一个测试程序，提示用户输入一个字符串并显示其所有排列。

- ***17.18（游戏：数独）附录 VLA 给出了一个求解数独问题的程序。使用递归重写它。
- ***17.19（游戏：多个八皇后解）使用递归重写清单 17.8。
- ***17.20（游戏：多个数独解）修改编程练习 17.18，以显示数独谜题的所有可能解。
- *17.21（十进制转二进制）编写一个递归函数，将十进制数转换为字符串形式的二进制数。函数头是：

```
string decimalToBinary(int value)
```

编写一个测试程序，提示用户输入一个十进制数并显示其二进制等效值。

- *17.22（十进制转十六进制）编写一个递归函数，将十进制数转换为字符串形式的十六进制数。函数头是：

```
string decimalToHex(int value)
```

编写一个测试程序，提示用户输入一个十进制数并显示其十六进制等效值。

- *17.23（二进制转十进制）编写一个递归函数，将字符串形式的二进制数解析为十进制整数。函数头是：

```
int binaryToDecimal(const string& binaryString)
```

编写一个测试程序，提示用户输入一个二进制字符串并显示其十进制等效值。

- *17.24（十六进制转十进制）编写一个递归函数，将字符串形式的十六进制数解析为十进制整数。函数头是：

```
int hexToDecimal(const string& hexString)
```

编写一个测试程序，提示用户输入一个十六进制字符串并显示其十进制等效值。

## 附录

- 附录 A
- C++ 关键字
- 附录 B
- ASCII 字符集
- 附录 C
- 运算符优先级图表
- 附录 D
- 进制数制
- 附录 E
- 位运算

本页故意留空

## C++ 关键字

以下关键字保留供 C++ 语言使用。它们不应用于 C++ 中预定义用途以外的任何目的。

| asm | do | inline | short | typedef |
|---|---|---|---|---|
| auto | double | int | signed | typename |
| bool | dynamic_cast | long | sizeof | union |
| break | else | mutable | static | unsigned |
| case | enum | namespace | static_cast | using |
| catch | explicit | new | struct | virtual |
| char | extern | operator | switch | void |
| class | false | private | template | volatile |
| const | float | protected | this | wchar_t |
| const_cast | for | public | throw | while |
| continue | friend | register | true | typedef |
| default | goto | reinterpret_cast | try | |
| delete | if | return | | |

请注意，以下十一个 C++ 关键字并非必需。并非所有 C++ 编译器都支持它们。然而，它们为某些 C++ 运算符提供了更易读的替代方案。

| 关键字 | 等效运算符 |
|---|---|
| and_eq | && |
| bitand | & |
| bitor | \| |
| compl | ~ |
| not | ! |
| not_eq | != |
| or | \|\| |
| or_eq | \|= |
| xor | ^ |
| xor_eq | ^= |

本页故意留空

## ASCII 字符集

表 B.1 和 B.2 显示了 ASCII 字符及其对应的十进制和十六进制代码。字符的十进制或十六进制代码是其行索引和列索引的组合。例如，在表 B.1 中，字母 A 位于第 6 行第 5 列，因此其十进制等效值为 65；在表 B.2 中，字母 A 位于第 4 行第 1 列，因此其十六进制等效值为 41。

### 表 B.1 按十进制索引排列的 ASCII 字符集

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | nul | soh | stx | etx | eot | enq | ack | bel | bs | ht |
| 1 | nl | vt | ff | cr | so | si | dle | dcl | dc2 | dc3 |
| 2 | dc4 | nak | syn | etb | can | em | sub | esc | fs | gs |
| 3 | rs | us | sp | ! | " | # | $ | % | & | ' |
| 4 | ( | ) | * | + | , | - | . | / | 0 | 1 |
| 5 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; |
| 6 | < | = | > | ? | @ | A | B | C | D | E |
| 7 | F | G | H | I | J | K | L | M | N | O |
| 8 | P | Q | R | S | T | U | V | W | X | Y |
| 9 | Z | [ | \ | ] | ^ | _ | ` | a | b | c |
| 10 | d | e | f | g | h | i | j | k | l | m |
| 11 | n | o | p | q | r | s | t | u | v | w |
| 12 | x | y | z | { | \| | } | ~ | del | | |

### 表 B.2 按十六进制索引排列的 ASCII 字符集

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | nul | soh | stx | etx | eot | enq | ack | bel | bs | ht | nl | vt | ff | cr | so | si |
| 1 | dle | dc1 | dc2 | dc3 | dc4 | nak | syn | etb | can | em | sub | esc | fs | gs | rs | us |
| 2 | sp | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
| 3 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ? |
| 4 | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
| 5 | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \ | ] | ^ | _ |
| 6 | ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
| 7 | p | q | r | s | t | u | v | w | x | y | z | { | \| | } | ~ | del |

