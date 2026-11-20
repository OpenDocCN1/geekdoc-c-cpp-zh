

另一个使用大写字母。第 15 行使用 %h 以大写字母打印 null。最后两个 printf 语句（第 16–17 行）使用 %% 在字符串中打印 % 字符，并使用 %n 打印平台特定的行分隔符。

| 转换字符 | 说明 |
| :--- | :--- |
| b 或 B | 对布尔或 Boolean 值打印 "true" 或 "false"。这些转换字符也可用于格式化任何引用的值。如果引用非 null，则输出 "true"；否则输出 "false"。当使用转换字符 B 时，输出以大写字母显示。 |
| h 或 H | 以十六进制格式打印对象哈希码值的字符串表示。如果对应的参数为 null，则打印 "null"。当使用转换字符 H 时，输出以大写字母显示。 |
| % | 打印百分号字符。 |
| n | 打印平台特定的行分隔符（例如，Windows 上的 \r\n 或 UNIX/Linux 上的 \n）。 |

图 G.10 | 其他转换字符。

```
// Fig. G.11: OtherConversion.java
// Using the b, B, h, H, % and n conversion characters.
public class OtherConversion
{
   public static void main( String[] args )
   {
      Object test = null;
      System.out.printf( "%b%n", false );
      System.out.printf( "%B%n", true );
      System.out.printf( "%b%n", "Test" );
      System.out.printf( "%B%n", test );
      System.out.printf( "Hashcode of \"Hello\" is %h%n", "Hello" );
      System.out.printf( "Hashcode of \"Hello\" is %H%n", "Hello" );
      System.out.printf( "Hashcode of null is %h%n", test );
      System.out.printf( "Printing a %% in a format string%n" );
      System.out.printf( "Printing a new line %nnext line starts here" );
   } // end main
} // end class OtherConversion
```

```
false
true
true
FALSE
Hashcode of "Hello" is 5e918d2
Hashcode of "Hello" is 42628b2
Hashcode of null is NULL
Printing a % in a format string
Printing a new line
next line starts here
```

图 G.11 | 使用 b、B、h、H、% 和 n 转换字符。（第 1 部分，共 2 部分。）

图 G.11 | 使用 b、B、h、H、% 和 n 转换字符。（第 2 部分，共 2 部分。）

> **常见编程错误 G.2**
> 在格式字符串中使用 % 而非 %% 来打印百分号字符可能会导致难以检测的逻辑错误。当 % 出现在格式字符串中时，它后面必须紧跟字符串中的转换字符。单个百分号可能会意外地后面跟着一个合法的转换字符，从而导致逻辑错误。

## G.9 带字段宽度和精度的打印

写入数据的字段大小由字段宽度指定。如果字段宽度大于要打印的数据，则数据默认在该字段中右对齐。我们将在 G.10 节讨论左对齐。你在格式说明符中将 % 与转换字符之间插入一个表示字段宽度的整数（例如，%4d）。图 G.12 打印两组各五个数字，右对齐那些位数少于字段宽度的数字。字段宽度会增加以打印比字段宽的值，并且负值的减号在字段中占用一个字符位置。另外，如果未指定字段宽度，数据将按其所需的精确位数打印。字段宽度可用于所有格式说明符，行分隔符（%n）除外。

```
1 // Fig. G.12: FieldWidthTest.java
2 // Right justifying integers in fields.
3
4 public class FieldWidthTest
5 {
6    public static void main( String[] args )
7    {
8       System.out.printf( "%4d%n", 1 );
9       System.out.printf( "%4d%n", 12 );
10      System.out.printf( "%4d%n", 123 );
11      System.out.printf( "%4d%n", 1234 );
12      System.out.printf( "%4d%n", 12345 ); // data too large
13
14      System.out.printf( "%4d%n", -1 );
15      System.out.printf( "%4d%n", -12 );
16      System.out.printf( "%4d%n", -123 );
17      System.out.printf( "%4d%n", -1234 ); // data too large
18      System.out.printf( "%4d%n", -12345 ); // data too large
19   } // end main
20 } // end class RightJustifyTest
```

图 G.12 | 在字段中右对齐整数。（第 1 部分，共 2 部分。）

```
1
12
123
1234
12345
-1
-12
-123
-1234
-12345
```

图 G.12 | 在字段中右对齐整数。（第 2 部分，共 2 部分。）

> **常见编程错误 G.3**
> 未提供足够大的字段宽度来处理要打印的值，可能会使其他正在打印的数据偏移并产生令人困惑的输出。了解你的数据！

printf 方法还提供了指定打印数据精度的功能。精度对不同类型具有不同的含义。当与浮点转换字符 e 和 f 一起使用时，精度是小数点后出现的位数。当与转换字符 g、a 或 A 一起使用时，精度是要打印的有效数字的最大位数。当与转换字符 s 一起使用时，精度是要从字符串中写入的字符的最大数量。要使用精度，请在百分号和转换说明符之间放置一个小数点（.），后跟一个表示精度的整数。图 G.13 演示了格式字符串中精度的用法。当用小于值中原始小数位数的精度打印浮点值时，该值会被四舍五入。另外，格式说明符 %.3g 表示用于显示浮点值的总位数为 3。因为该值在小数点左侧有三位数字，所以该值被四舍五入到个位。

```
1 // Fig. G.13: PrecisionTest.java
2 // Using precision for floating-point numbers and strings.
3
4 public class PrecisionTest
5 {
6    public static void main( String[] args )
7    {
8       double f = 123.94536;
9       String s = "Happy Birthday";
10
11      System.out.printf( "Using precision for floating-point numbers\n" );
12
13      System.out.printf( "%1$.3f|%n|%3.3f|%n|%3.3g|%n", f, f, f );
14
15      System.out.printf( "Using precision for strings\n" );
16      System.out.printf( "%1$.11s|%n", s );
17   } // end main
18 } // end class PrecisionTest
```

```
Using precision for floating-point numbers
123.945
1.239e+02
124

Using precision for strings
Happy Birth
```

图 G.13 | 对浮点数和字符串使用精度。（第 2 部分，共 2 部分。）

## G.10 在 printf 格式字符串中使用标志

可将各种标志与 printf 方法一起使用，以补充其输出格式化功能。格式字符串中可用七个标志（图 G.14）。

| 标志 | 说明 |
| :--- | :--- |
| -（减号） | 在指定字段内左对齐输出。 |
| +（加号） | 正值前显示加号，负值前显示减号。 |
| 空格 | 在未使用 + 标志打印的正值前打印一个空格。 |
| # | 与八进制转换字符 o 一起使用时，在输出值前加前缀 0。与十六进制转换字符 x 一起使用时，在输出值前加前缀 0x。 |
| 0（零） | 用前导零填充字段。 |
| ,（逗号） | 使用区域特定的千位分隔符（即，美国区域的 ','）来显示十进制和浮点数。 |
| ( | 将负数括在括号中。 |

图 G.14 | 格式字符串标志。

要在格式字符串中使用标志，请将其紧跟在百分号右侧。同一格式说明符中可以使用多个标志。图 G.15 演示了字符串、整数、字符和浮点数的右对齐和左对齐。第 9 行用作屏幕输出的计数机制。

图 G.16 打印一个正数和一个负数，分别带有和不带 + 标志。两种情况下都显示减号，加号仅在使用 + 标志时显示。

