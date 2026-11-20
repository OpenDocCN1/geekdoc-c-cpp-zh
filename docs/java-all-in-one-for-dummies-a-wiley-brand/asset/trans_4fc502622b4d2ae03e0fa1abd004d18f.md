
下面是一个简单的程序，用于以多种不同的格式打印当前日期：

```java
import java.util.*;
import java.text.*;
import java.time.format.*;

public class FormatDateTime
{
    public static void main(String[] args)
    {
        LocalDateTime now = LocalDateTime.now();
        printDate(now, "YYYY-MM-dd");
        printDate(now, "MM-dd-YYYY");
        printDate(now, "dd MMMM YYYY");
        printDate(now, "MMMM d, YYYY");
        printDate(now, "HH:mm");
        printDate(now, "h:mm a");
    }

    public static void printDate(LocalDateTime date, String pattern)
    {
        DateTimeFormatter f;
        f = DateTimeFormatter.ofPattern(pattern);
        pattern = (pattern + " ").substring(0, 14);
        System.out.println(pattern + " * " + date.format(f));
    }
}
```

运行此程序后，控制台输出将类似于下面所示：

| 格式 | 输出 |
|---|---|
| YYYY-MM-dd | 2013-10-09 |
| MM-dd-YYYY | 10-09-2013 |
| dd MMMM YYYY | 09 Oct 2013 |
| MMMM d, YYYY | October 9, 2013 |
| HH:mm | 20:29 |
| h:mm a | 8:29 PM |

![](img/a7a3ea72276c112c1453bb006c12f3e8_567_0.png)

你注意到我使用的这个格式技巧了吗？我强制 System.out.println() 模式打印 14 个字符长的字符串，以便所有日期都能对齐。填充是通过下面这行精妙的代码实现的：

```java
pattern = (pattern + " ").substring(0, 14);
```

这里向模式字符串添加了一个包含 14 个空格的字符串，然后从第一个字符开始截取一个长度为 14 个字符的子字符串。我认为输出中的良好间距会让你更容易看到每个模式字符串的效果。

## 查看有趣的生日计算器

现在你已经了解了处理日期-时间对象的技术，是时候来看一个完整的编程示例了。清单 5-1 展示了一个程序，它提示用户输入自己的生日，然后打印从该日期推断出的各种有趣信息，包括：

- 用户出生那天是星期几
- 用户的年龄（岁）
- 用户下一个生日的日期
- 距离用户下一个生日还有多少天
- 用户的半生日（距离生日六个月）

下面是 BirthdayFun 应用程序运行时的示例：

```
Today is October 9, 2013.
Please enter your birthday (yyyy-mm-dd) : 1959-12-15
December 15, 1959 was a very good day!
You were born on a TUESDAY.
You are 53 years young.
Your next birthday is December 15, 2013.
That's just days from now!
Your half-birthday is June 15.

Another? (Y or N) N
```

## 清单 5-1：BirthdayFun 应用程序

```java
import java.util.*;
import java.lang.*;
import java.time.format.*;
import java.time.temporal.*;

public class BirthdayFun
{
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        do
        {
            LocalDate birthDate;

            DateTimeFormatter fullFormat = 
            DateTimeFormatter.ofPattern("MMMM d, YYYY");
            DateTimeFormatter monthDayFormat =
            DateTimeFormatter.ofPattern("MMMM d");

            System.out.println("Today is "
                + LocalDate.now().format(fullFormat) + ".");
            System.out.println();
            System.out.print("Please enter your birthday "
                + "(yyyy-mm-dd): ");
            String input = sc.nextLine();
            try {
                birthDate = LocalDate.parse(input);
                if (birthDate.isAfter(LocalDate.now()))
                {
                    System.out.println("You haven't been born yet!");
                    continue;
                }
                System.out.println();
                System.out.println(birthDate.format(fullFormat)
                    + " was a very good birthday.");
                DayOfWeek birthdayDayOfWeek = birthDate.getDayOfWeek();
                System.out.println("You were born on a "
                    + birthdayDayOfWeek + ".");
                long years = birthDate.until(LocalDate.now(),
                    ChronoUnit.YEARS);
                System.out.println("You are " + years + " years young.");
                LocalDate nextBday = birthDate.plusYears(years + 1);
                System.out.print("Your next birthday is "
                    + nextBday.format(fullFormat) + ".");
                long wait = LocalDate.now().until(nextBday,
                    ChronoUnit.DAYS);
                System.out.print("That's just " + wait
                    + " days from now.");
                LocalDate halfBirthday = birthDate.plusMonths(6);
                System.out.println("Your half-birthday is "
                    + halfBirthday.format(monthDayFormat) + ".");
            } catch (DateTimeParseException ex) {
                System.out.println("Sorry, that is not a valid date.");
            } while(askAgain());
        }
    }

    private static boolean askAgain()
    {
        System.out.println();
        System.out.print("Another? (Y or N) ");
        String reply = sc.nextLine();

        if (reply.equalsIgnoreCase("Y"))
        {
            return true;
        }
        return false;
    }
}
```

下面的段落解释了该程序中最重要的几行：

- 2 该程序使用来自三个包的类：java.time、java.time.format 和 java.time.temporal。
- 8 使用 Scanner 获取用户输入。Scanner 被定义为类变量，以便 main 和 askAgain 方法都可以访问它。
- 14 birthdate 变量用于存储用户输入的出生日期。
- 16 该程序使用两个格式化工具：fullFormat 以全文本格式格式化日期（例如 December 15, 1959），而 monthDayFormat 仅将日期格式化为月和日。
- 21 此行显示当前月份。
- 21 此行显示当前日期。
- 31 解析用户输入的字符串。
- 32 if 语句确保用户没有输入未来的日期。
- 40 显示用户输入的日期。
- 42 计算并显示星期几。
- 46 通过确定当前日期与出生日期之间的年份差来计算该人的年龄。
- 50 通过将该人的年龄加上 1 年并加到原始出生日期上，计算该人的下一个生日日期。
- 54 计算距离该人下一个生日还有多少天。
- 59 通过在原始出生日期上加上六个月来计算该人的半生日。

## 第 6 章：使用 BigDecimal

### 本章内容

- 了解 Java 中 double 运算的问题
- 使用 BigDecimal 类解决 double 问题
- 使用 BigDecimal 创建对象
- 使用 BigDecimal 对象进行运算
- 发现 BigDecimal 的其他用途

你可能会认为，运算是任何编程语言都应该擅长的领域之一。毕竟，计算机最初被构想为巨大的计算机器。

不幸的是，Java 并不总是按照你希望的方式进行运算。在本章中，你将了解原因。然后，你将使用一个专门为此目的设计的特殊类来绕过 Java 固有的运算限制：BigDecimal 类。BigDecimal 使用起来很麻烦，但几乎任何进行财务计算的程序都应该使用它。

### 看看为什么 Java 无法进行加法运算

每个男学生（和女学生）都知道，十个便士等于一角钱。你可以编写一个 Java 程序来证明这个简单的断言。我创建了一个名为 dime 的 double 变量，并将其赋值为 0.10。接着，我创建了另一个名为 penny 的 double 变量，并将其赋值为 0.01。然后，我编写了一个 for 循环，将 penny 十次加到第三个名为 tenPennies 的 double 变量中。最后，我使用 if 语句来查看十个便士是否真的等于一角钱。该程序的代码如清单 6-1 所示。

## 清单 6-1：新数学

```java
public class TenPennies
{
    public static void main (String[] args)
    {
        System.out.println("Welcome to the New Math..." +
            "Or, Why Java Can't Add");
        double penny = 0.01; // this is a penny
        double dime = 0.10; // this is a dime
        double tenPennies = 0;
        for (int i = 0; i < 10; i++) // add up 10 pennies
           tenPennies += penny;

        System.out.print("A dime is " + dime);
        System.out.print("Ten pennies is " +
           tenPennies);

        if (tenPennies == dime)
           System.out.print("Ten pennies is equal to a dime.");
        else
           System.out.print(
           "Ten pennies is NOT equal to a dime!");
    }
}
```

现在下注吧：0.01 加十次等于 0.10 吗？以下是该程序的控制台输出：

```
Welcome to The New Math . . . Or, Why Java Can't Add
A dime is 0.1
Ten pennies is 0.0999999999999999
Ten pennies is NOT equal to a dime!
```

显然不是。不知何故，Java 得出的结果是 0.0999999999999999，而不是 0.10，虽然 0.0999999999999999 很接近 0.10，但这两个值不相等。

### 双重麻烦

这里的根本问题是，Java 的 double 类型以二进制（基数 2）而非十进制（基数 10）存储数值。我们中的数学家知道，在任何计数系统中，某些分数值都无法精确表示。十进制中最著名的这类值是 1/3。拿出一个口袋计算器，用 1 除以 3，然后将结果乘以 3。你本应得到 1，但你会得到 0.999 ...（你的计算器能显示多少个 9，就有多少个 9）。

事实证明，每个计数系统都有一组不同的无法精确表示的分数。在二进制中，问题分数之一是 1/10。因此，double 和 float 类型无法准确表示 0.1。

在大多数情况下，你不会注意到这些错误，因为它们微不足道，并且通常被四舍五入所掩盖。尝试这段代码：

```java
float val = 0.1f;
System.out.println(val);
```
