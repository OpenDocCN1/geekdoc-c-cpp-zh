

## 查看 StringBuilder 示例

为了说明 StringBuilder 类的工作原理，以下是本章前面介绍的 MarkVowels 程序的 StringBuilder 版本：

```
import java.util.Scanner;

public class StringBuilderApp
{
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args)
    {
        System.out.print("Enter a string: ");
        String s = sc.nextLine();

        StringBuilder sb = new StringBuilder(s);

        int vowelCount = 0;

        for (int i = 0; i < s.length(); i++)
        {
            char c = s.charAt(i);
            if ( (c == 'A') || (c == 'a')
                || (c == 'E') || (c == 'e')
                || (c == 'I') || (c == 'i')
                || (c == 'O') || (c == 'o')
                || (c == 'U') || (c == 'u') )
            {
                sb.setCharAt(i, '*');
            }
        }

        System.out.println();
        System.out.print(sb.toString());
    }
}
```

该程序使用 setCharAt 方法直接将找到的任何元音替换为星号。这比连接子字符串（即 String 版本程序的工作方式）高效得多。

## 使用 CharSequence 接口

Java API 包含一个名为 CharSequence 的有用接口。本章讨论的所有三个类——String、StringBuilder 和 StringBuffer——都实现了此接口。此方法主要存在是为了让你可以互换使用 String、StringBuilder 和 StringBuffer。

为此，String、StringBuilder 和 StringBuffer 类中的多个方法使用 CharSequence 作为参数类型。对于这些方法，你可以传递 String、StringBuilder 或 StringBuffer 对象。请注意，字符串字面量被视为 String 对象，因此你可以在需要 CharSequence 的任何地方使用字符串字面量。

如果你感兴趣，CharSequence 接口定义了四个方法：

- `char charAt(int)`: 返回指定位置的字符。
- `int length()`: 返回序列的长度。
- `subSequence(int start, int end)`: 返回由 start 和 end 参数指示的子字符串。
- `toString()`: 返回序列的 String 表示形式。

如果你倾向于将 CharSequence 用作方法的参数类型，以便该方法可与 String、StringBuilder 或 StringBuffer 对象一起使用，请注意，你只能使用这四个方法。

![](img/a7a3ea72276c112c1453bb006c12f3e8_390_0.png)

# 第 2 章：使用数组

## 本章内容

- 使用基本的一维数组
- 使用数组初始化器设置数组的初始值
- 将 for 循环与数组一起使用
- 使用二维数组
- 使用 Arrays 类

> 可能需要加薪……
> 哦，数组。抱歉。

数组是任何编程语言的重要方面，Java 也不例外。在本章中，你将了解使用数组所需的几乎所有内容。我将介绍普通的一维数组、多维数组，以及两个用于处理数组的类，名为 `Array` 和 `Arrays`。

## 理解数组

`array` 是一组变量，通过单个变量名与索引号组合来引用。数组的每个项目称为 `element`。数组中的所有元素必须属于同一类型。因此，数组本身具有一种类型，用于指定它可以包含哪种元素。例如，`int` 数组可以包含 `int` 值，而 `String` 数组可以包含字符串。

索引号写在变量名之后，并用方括号括起来。因此，如果变量名是 `x`，你可以使用类似 `x[5]` 的表达式来访问特定元素。

> **提示** 你可能会认为 `x[5]` 指的是数组中的第五个元素。但索引号从第一个元素的零开始，因此 `x[5]` 实际上指的是第六个元素。这个小细节是使用数组时出现问题的主要原因之一——特别是如果你是在从一而不是从零开始索引数组的语言中学习数组编程的。因此，在 Java 中，要习惯从零而不是从一开始计数。

数组的真正威力来自这样一个简单事实：你可以使用变量甚至完整表达式作为数组索引。例如，你可以不编写 x[5] 来引用特定数组元素，而是编写 x[1] 来引用由数组变量 i 指示的元素。在本章中，你将看到大量索引变量的示例。

在深入了解创建和使用数组的细节之前，以下是一些关于数组的额外小知识，供你思考：

- 数组本身是一个对象。你可以使用数组的变量名（不带索引）来引用整个数组对象，而不是引用数组的特定元素。因此，如果 x[5] 指的是数组的一个元素，那么 x 指的是数组本身。
- 数组在创建时具有固定长度。此长度决定了可以存储在数组中的元素数量。你可以用于任何数组的最大索引值比数组长度小一。因此，如果你创建一个包含 10 个元素的数组，可以使用 0 到 9 的索引值。
- 创建数组后，无法更改数组的长度。
- 你可以通过数组变量的 length 字段来访问数组的长度。例如，x.length 返回数组 x 的长度。

## 创建数组

在创建数组之前，必须声明一个引用数组的变量。此变量声明应指示数组存储的元素类型，后跟一组空方括号，如下所示：

```
String[] names;
```

此处声明了一个名为 names 的变量。其类型是 String 对象的数组。

![](img/a7a3ea72276c112c1453bb006c12f3e8_393_0.png)

为了确保让你尽可能困惑，Java 还允许你将方括号放在变量名上而不是类型上。以下两条语句都会创建 int 元素的数组：

```
int[] array1; // an array of int elements
int array2[]; // another array of int elements
```

这两条语句的效果完全相同。大多数 Java 程序员更喜欢将方括号放在类型上而不是变量名上。

![](img/a7a3ea72276c112c1453bb006c12f3e8_393_1.png)

仅凭该语句不会创建数组；它只是声明一个可以引用数组的变量。你实际上可以用两种方式创建数组：

- 使用 new 关键字后跟数组类型，这次在方括号中填入内容以指示数组可以容纳多少个元素。例如：

```
String[] names;
names = new String[10];
```

此处，创建了一个可以容纳 10 个字符串的 String 对象数组。此数组中的每个字符串都初始化为空字符串。

- 与任何其他变量一样，你可以将声明和创建合并为一条语句：

```
String[] names = new String[10];
```

此处，在一条语句中声明了数组变量并创建了数组。

如果你在编译时不知道数组需要多少个元素，可以使用变量或表达式作为数组长度。以下是一个方法中的例程，用于将玩家名称存储在字符串数组中。它首先询问用户团队中有多少名玩家。然后，它创建一个正确大小的数组：

```
System.out.print("How many players? ");
int count = sc.nextInt(); // sc is a Scanner
String[] players = new String[count];
```

## 初始化数组

初始化数组中值的一种方法是简单地逐个赋值：

```
String[] days = new String[7];
days[0] = "Sunday";
days[1] = "Monday";
days[2] = "Tuesday";
days[3] = "Wednesday";
days[4] = "Thursday";
days[5] = "Friday";
days[6] = "Saturday";
```

Java 有一种简写方式来创建数组并用常量值对其进行初始化：

```
String[] days = { "Sunday", "Monday", "Tuesday",
 "Wednesday", "Thursday",
 "Friday", "Saturday" };
```

