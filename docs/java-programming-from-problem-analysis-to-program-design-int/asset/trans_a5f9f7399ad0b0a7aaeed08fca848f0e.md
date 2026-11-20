

```
System.out.println("Two decimal places :");
System.out.printf("Line 9: radius = %.2f, "
        + "height = %.2f, volume = %.2f, "
        + "PI = %.2f%n%n", radius, height, PI);
System.out.println("Three decimal places :");
System.out.printf("Line 11: radius = %.3f, "
        + "height = %.3f, volume = %.3f,%n"
        + "PI = %.3f%n%n", radius, height, PI);
System.out.println("Four decimal places :");
System.out.printf("Line 13: radius = %.4f, "
        + "height = %.4f, volume = %.4f,%n"
        + "PI = %.4f%n%n", radius, height, PI);
System.out.println("Line 14: radius = %.3f, "
        + "height = %.2f, PI = %.5f%n",
        radius, height, PI);
}
}
```

## 示例运行：

Two decimal places:
Line 9: radius = 12.67, height = 12.00, volume = 6051.80, PI = 3.14
Three decimal places:
Line 11: radius = 12.670, height = 12.000, volume = 6051.797,
PI = 3.142
Four decimal places:
Line 13: radius = 12.6700, height = 12.0000, volume = 6051.7969,
PI = 3.1416
Line 14: radius = 12.670, height = 12.00, PI = 3.14159

在此程序中，第 9 行的语句将 radius、height、体积和 PI 的值输出到两位小数。第 11 行的语句将 radius、height、体积和 PI 的值输出到三位小数。第 13 行的语句将 radius、height、体积和 PI 的值输出到四位小数。第 14 行的语句将 radius 的值输出到三位小数，将 height 的值输出到两位小数，并将 PI 的值输出到五位小数。

注意 radius 的值在第 11、13 和 14 行打印的方式。在第 11 行打印的 radius 值包含一个尾随 0。这是因为存储的 radius 值只有两位小数，在第三位小数处打印了一个 0。以类似的方式，height 的值在第 11、13 和 14 行打印。

另外，注意第 9、11 和 13 行的语句如何计算并将体积分别输出到两位、三位和四位小数。

请注意，在第 9、11、13 和 14 行打印的 PI 值是四舍五入后的结果。

在格式说明符中，通过使用宽度选项，您还可以指定用于输出表达式值的列数。例如，假设 num 是 int 变量，rate 是 double 变量。此外，假设：

```
num = 96;
rate = 15.50;
```

考虑以下语句：

```
System.out.println("123456789012345");        //Line 1
System.out.printf("%5d %n", num);               //Line 2
System.out.printf("%5.2f %n", rate);            //Line 3
System.out.printf("%5d%6.2f %n", num, rate);    //Line 4
System.out.printf("%5d %6.2f %n", num, rate);   //Line 5
```

第 1 行语句的输出显示列位置。第 2 行语句在五列中输出 num 的值。因为 num 的值是 96，我们只需要两列来输出 num 的值。（默认）输出是右对齐的，因此前三列留空。

第 3 行语句在五列中输出 rate 的值，并保留两位小数。请注意，小数点也需要占用一列。也就是说，浮点值的宽度说明符也包含一个用于小数点的列。

第 4 和 5 行的语句在五列中输出 num 的值，随后在六列中输出 rate 的值，并保留两位小数。这些语句的输出如下：

```
123456789012345
96
15.50
96 15.50
```

让我们仔细看一下第 4 和 5 行语句的输出。首先，考虑第 4 行的语句，即：

```
System.out.printf("%5d%6.2f %n", num, rate);
```

在此语句中，格式字符串是 "%5d%6.2f %n"。请注意，格式说明符 %5d 和 %6.2f 之间没有空格。因此，在前五列中输出 num 的值后，rate 的值从第 6 列开始输出（参见输出的第四行）。因为只需要五列来输出 rate 的值，且输出是右对齐的，所以第 6 列留空。

现在考虑第 5 行的语句。在这里，格式字符串是 "%5d %6.2f %n"。请注意，格式说明符 %5d 和 %6.2f 之间有一个空格。因此，在前五列中输出 num 的值后，第六列留空。rate 的值从第 7 列开始输出（参见输出的第五行）。因为只需要五列来输出 rate 的值，且输出是右对齐的，所以第 7 列也留空。

在格式说明符中，如果宽度选项中的列数少于输出表达式值所需的列数，则输出将扩展到所需的列数。也就是说，输出不会被截断。例如，以下语句的输出：

```
System.out.printf( "%2d", 8756 );
```

是：

```
8756
```

尽管只指定了两列来输出 8756，而 8756 需要四列。

示例 3-6 进一步说明了 printf 方法的用法。

## 示例 3-6

以下程序说明了如何使用 printf 方法和格式说明符来格式化输出：

```
public class FormattingOutputWithprintf
{
   public static void main( String[] args )
   {
      int num = 763; // Line 1
      double x = 658.75; // Line 2
      String str = "Java Program."; // Line 3

      System.out.println( "1234567890123456789"
         + "01234567890" ); // Line 4
      System.out.printf( "%5d%7.2f%5s\n",
         num, x, str ); // Line 5
      System.out.printf( "%15s%6d%9.2f\n",
         str, num, x ); // Line 6
      System.out.printf( "%8.2f%7d%15s\n",
         x, num, str ); // Line 7

      System.out.printf( "num = %5d\n", num ); // Line 8
      System.out.printf( "x = %10.2f\n", x ); // Line 9
      System.out.printf( "str = %15s\n", str ); // Line 10
      System.out.printf( "%10s%7d\n",
         "Program No.", 4 ); // Line 11
   }
}
```

## 示例运行：

```
123456789012345678901234567890
763 658.75 Java Program.
Java Program. 763 658.75
658.75 763 Java Program.
num = 763
x = 658.75
str = Java Program.
Program No. 4
```

大部分情况下，前面的输出不言自明。让我们考虑其中的一些语句。请注意，对于每个输出语句，输出都是右对齐的。

第 4 行的语句输出示例运行的第一行，该行显示列位置。第 5 到 11 行的语句生成其余的输出行。让我们考虑第 5 行的语句，即：

```
System.out.printf("%5d%7.2f%15s%n", num, x, str);
```

在此语句中，格式字符串是 "%5d%7.2f%15s%n"，参数列表是 num、x、str。num 的值在五列中输出，x 的值在七列中输出并保留两位小数，str 的值在 15 列中输出。因为只需要三列来输出 num 的值，所以前两列留空。格式说明符 %5d 和 %7.2f 之间没有空格；因此，x 的输出从第 6 列开始。因为只需要六列来输出 x 的值，而格式说明符 %7.2f 指定七列，所以第 6 列留空。再次，格式说明符 %7.2f 和 %15s 之间没有空格。str 所指向对象的值的输出从第 13 列开始。引用变量 str 引用值为 "Java Program." 的 String 对象。因为格式说明符 %15s 指定 15 列，而只需要 13 列来输出字符串 "Java Program."，所以前两列（第 13 和 14 列）留空。格式说明符 %n 将插入点定位到下一行的开头。第 6 和 7 行的语句工作方式类似。

让我们考虑第 8 行的语句，即：

```
System.out.printf("num = %5d%n", num);
```

请注意，在此语句中，格式字符串 "num = %5d%n" 由一个字符串和格式说明符组成。该语句首先输出字符串 "num = "，这需要六列。然后，从第 7 列开始，在五列中输出 num 的值。因为只需要三列来输出 num 的值，所以第 7 和 8 列留空。

如果格式说明符中指定的列数多于输出结果所需的列数，则（默认）输出是右对齐的。但是，诸如名称之类的字符串通常是左对齐的。要强制输出左对齐，可以使用格式说明符标志。如果标志设置为 '-'，则结果的输出是左对齐的。

