

| 函数 | 返回值 |
| --- | --- |
| CALL CATS (RESULT, A, B) | "BilboFrodo" |
| CALL CATS (RESULT, B, C, D) | "FrodoHobbitGandalf" |
| CALL CATS (RESULT, "Hello", D) | "HelloGandalf" |

## 函数：CALL CATT

**目的：** 将两个或多个字符串连接起来，仅在连接发生前删除尾随空格。为了帮助你记住这一点，可以将 CATT 结尾的 T 视为“尾随空格”或“修剪空格”。

### 语法：CALL CATT (result, string-1 <,string-n>)

`result` 是连接后的字符串。它可以是一个新变量，或者，如果它是现有变量，其他字符串将被添加到它中。请确保 **`result` 的长度足够长，以容纳连接后的结果**。否则，程序将终止，并且你会在日志中看到错误消息。

`string-1` 和 `string-n` 是要连接的字符串。在连接之前将删除尾随空格。

### 示例

- 对于这些示例，
- A = "Bilbo"（无空格）
- B = " Frodo"（前导空格）
- C = "Hobbit "（尾随空格）
- D = " Gandalf "（前导和尾随空格）

> **注意：** `result` 需要在调用 CALL 例程之前定义为字符变量（也许使用 LENGTH 语句）。

| 函数 | 返回值 |
| --- | --- |
| CALL CATT (RESULT, A, B) | "Bilbo Frodo" |
| CALL CATT (RESULT, B, C, D) | " FrodoHobbit Gandalf" |
| CALL CATT (RESULT, "Hello", D) | "Hello Gandalf" |

## 函数：CALL CATX

**目的：** 将两个或多个字符串连接起来，在连接发生前同时删除前导和尾随空格，并在每个字符串之间放置一个空格，或你选择的一个或多个字符。为了帮助你记住这一点，可以将 CATX 结尾的 X 视为“添加额外空格”。

### 语法：CALL CATX(separator, result, string-1 <,string-n>)

separator 是一个或多个字符，放在单引号或双引号中，用于分隔字符串。

result 是连接后的字符串。它可以是一个新变量，或者，如果它是现有变量，其他字符串将被添加到它中。请确保 result 的长度足够长，以容纳连接后的结果。否则，程序将终止，并且你会在日志中看到错误消息。

string-1 和 string-n 是要连接的字符串。在连接之前将删除前导和尾随空格，并在字符串之间放置一个空格。

### 示例

- 对于这些示例，
- A = "Bilbo"（无空格）
- B = " Frodo"（前导空格）
- C = "Hobbit "（尾随空格）
- D = " Gandalf "（前导和尾随空格）

**注意：** result 需要在调用 CALL 例程之前定义为字符变量（也许使用 LENGTH 语句）。

| 函数 | 返回值 |
| --- | --- |
| CALL CATX(" ", RESULT, A, B) | "Bilbo Frodo" |
| CALL CATX(" ", RESULT, B, C, D) | "Frodo Hobbit Gandalf" |
| CALL CATX(":", RESULT, "Hello", D) | "Hello:Gandalf" |
| CALL CATX(", ", RESULT, "Hello", D) | "Hello, Gandalf" |
| CALL CATX("***", RESULT, A, B) | "Bilbo***Frodo" |

## Program 1.28: 演示三个连接 CALL 例程

```
**Primary functions: CALL CATS, CALL CATT, CALL CATX;
data call_cat;
   String1 = "ABC";      * no spaces;
   String2 = "DEF ";     * three trailing spaces;
   String3 = " GHI";     * three leading spaces;
   String4 = " JKL ";    * three leading and trailing spaces;
   length Result1 - Result4 $ 20;
   call cats(Result1,String2,String4);
   call catt(Result2,String2,String1);
   call catx("*",Result3,String1,String3);
   call catx(",",Result4,String3,String1);
run;
title "Listing of Data Set CALL_CAT";
proc print data=call_cat noobs;
run;
```

## 说明

三个连接 CALL 例程各自执行连接操作。CATS CALL 例程删除前导和尾随空格；CATT CALL 例程在执行连接之前删除尾随空格；CATX CALL 例程与 CALL CATS 例程类似，只不过它在每个连接后的字符串之间插入一个分隔符字符（指定为第一个参数）。

根据 SAS 文档，使用 CALL 例程比将连接运算符与 TRIM 和 LEFT 函数结合使用更高效。例如：

```
RESULT5 = TRIM(STRING2) || ' ' || TRIM(LEFT(STRING3));
```

RESULT5 将为："DEF GHI"

以下是数据集 CALL_CAT 的列表：

| 字符串1 | 字符串2 | 字符串3 | 字符串4 | 结果1 | 结果2 | 结果3 | 结果4 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ABC | DEF | GHI | JKL | DEFJKL | DEFABC | ABC GHI | GHI,JKL |

## “CAT” 函数（CAT、CATS、CATT、CATX 和 CATQ）

这五个连接函数与之前描述的连接 CALL 例程非常相似。但是，由于它们是函数而不是 CALL 例程，你需要在等号左侧命名要创建的新字符变量，并在等号右侧放置函数及其参数。与连接 CALL 例程一样，我们将一起描述这五个函数，然后使用单个程序来演示它们。

所有这些函数的一个非常有用的特性是，要连接的项目可以是字符或数值。而且，如果你包含数值项目，它们将被视为实际字符值，并且日志中不会打印转换消息。

## 函数：CAT

**目的：** 连接（合并）两个或多个字符串或数值，保留前导和/或尾随空格不变。此函数完成与连接运算符（||）相同的任务。但是，重要的是要意识到 CAT 函数和连接运算符在结果的默认长度上有所不同：使用运算符时，结果的默认长度是正在连接的字符串长度之和；使用 CAT 函数时，结果的默认长度是 200。这与许多 SAS®9 函数的默认长度一致。

### 语法：

```
CAT (item-1 , item-2 < ,item-n>)
```

item-1、item-2 < ,item-n> 是要连接的字符串或数值。这些参数也可以写成 CAT (OF C1-C5)，其中 C1-C5 表示变量列表。

**注意：** 在使用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。当你使用连接运算符时，结果字符串的长度是正在连接的值的长度之和。

### 示例

对于这些示例，
A = "Bilbo"（无空格）
B = " Frodo "（前导空格）
C = "Hobbit "（尾随空格）
D = " Gandalf "（前导和尾随空格）
C1-C5 是五个字符变量，其值分别为 'A'、'B'、'C'、'D' 和 'E'。

| 函数 | 返回值 |
| --- | --- |
| CAT(A, B) | "Bilbo Frodo" |
| CAT(B, C, D) | " FrodoHobbit Gandalf " |
| CAT("Hello", D) | "Hello Gandalf " |
| CAT(OF C1-C5) | "ABCDE" |
| CAT(830, 634, 7229) | "8306347229"（SAS 日志中没有数值到字符转换消息） |

## 函数：CATS

**目的：** 连接（合并）两个或多个字符串或数值，删除字符值上的前导和尾随空格。

### 语法：CATS (item-1, item-2 <,item-n>)

item-1、item-2 和 item-n 是要连接的字符串或数值。这些参数也可以写成 CATS (OF C1-C5)，其中 C1-C5 表示变量列表。

> **注意：** 在调用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。

### 示例

对于这些示例，

```
A = "Bilbo" (no blanks)
B = " Frodo " (leading blanks)
C = "Hobbit " (trailing blanks)
D = " Gandalf " (leading and trailing blanks)
C1-C5 are five character variables, with the values of 'A', 'B', 'C', 'D', and 'E' respectively.
```

| 函数 | 返回值 |
| --- | --- |
| CATS (A, B) | "BilboFrodo" |
| CATS (B, C, D) | "FrodoHobbitGandalf" |
| CATS ("Hello", D) | "HelloGandalf" |
| CATS (OF C1-C5) | "ABCDE" |
| CATS (830, 634, 7229) | "8306347229"（SAS 日志中没有数值到字符转换消息） |

## 函数：CATT

### 目的：

连接（合并）两个或多个字符串或数值，仅删除字符值上的尾随空格。

### 语法：

```
CATT (item-1, item-2 <,item-n>)
```

item-1、item-2 和 item-n 是要连接的字符串或数值。这些参数也可以写成 CATT (OF C1-C5)，其中 C1-C5 表示变量列表。

> 注意：在调用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。

