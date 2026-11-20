

```java
String string1 = "Jane's Birthday is 05-12-75\n" +
        "Dave's Birthday is 11-04-68\n" +
        "John's Birthday is 04-28-73\n" +
        "Joe's Birthday is 12-17-77";
// match regular expression to string and print matches
Matcher matcher = expression.matcher(string1);

while (matcher.find()) {
    System.out.println(matcher.group());
}
}
}
```

Jane的生日是 05-12-75
Joe的生日是 12-17-77

### 图 14.24 | 类 Pattern 和 Matcher。（第 2 部分，共 2 部分）。

第 9–10 行通过调用其静态方法 compile 创建一个 Pattern。正则表达式中的点字符 "."（第 10 行）匹配除换行符外的任何单个字符。第 18 行为已编译的正则表达式和匹配序列（string1）创建 Matcher 对象。第 20–22 行使用 while 循环遍历 String。Matcher 方法 find（第 20 行）尝试将搜索对象的一部分与搜索模式匹配。每次调用 find 都从上次调用结束的位置开始，因此可以找到多个匹配项。Matcher 方法 lookingAt 的工作方式相同，但它始终从搜索对象的开头开始，如果存在匹配项，则始终会找到第一个匹配项。

> **常见编程错误 14.3**
> 方法 matches（来自类 String、Pattern 或 Matcher）仅在整个搜索对象与正则表达式匹配时才返回 true。方法 find 和 lookingAt（来自类 Matcher）在搜索对象的一部分与正则表达式匹配时返回 true。

第 21 行使用 Matcher 方法 group，它返回与搜索模式匹配的搜索对象中的 String。返回的 String 是由 find 或 lookingAt 调用最后匹配的那个。图 14.24 中的输出显示了在 string1 中找到的两个匹配项。

### 8 Java SE 8

如您在第 17.13 节中将看到，您可以将正则表达式处理与 Java SE 8 lambdas 和 streams 相结合，以实现强大的 String 和文件处理应用程序。

### 9 Java SE 9：新 Matcher 方法

Java SE 9 添加了多个新 Matcher 方法重载——appendReplacement、appendTail、replaceAll、results 和 replaceFirst。方法 appendReplacement 和 appendTail 只是替换 StringBuilder 而不是 StringBuffer。方法 replaceAll、results 和 replaceFirst 旨在与 lambdas 和 streams 一起使用。我们将在第 17 章中展示这三个方法。

## 14.8 总结

在本章中，您学习了用于选择 String 部分和操作 String 的更多 String 方法。您学习了 Character 类及其声明的一些用于处理 char 的方法。本章还讨论了 StringBuilder 类用于创建 String 的功能。本章末尾讨论了正则表达式，它提供了强大的功能来搜索和匹配符合特定模式的 String 部分。在下一章中，您将学习文件处理，包括如何存储和检索持久数据。

## 摘要

### 第 14.2 节 字符和字符串基础

- 字符常量的值（第 617 页）是其在 Unicode 中的整数值（第 617 页）。String 可以包含字母、数字和特殊字符，例如 +、-、*、/ 和 $。Java 中的 String 是类 String 的对象。String 字面量（第 618 页）在程序中用双引号括起来。

- String 对象是不可变的（第 619 页）——创建后，其字符内容无法更改。
- String 方法 length（第 619 页）返回 String 中的字符数。
- String 方法 charAt（第 619 页）返回特定位置的字符。
- String 方法 regionMatches（第 621 页）比较两个字符串的部分是否相等。
- String 方法 equals 测试相等性。如果 String 的内容相等，则该方法返回 true，否则返回 false。方法 equals 对 String 使用字典序比较（第 623 页）。
- 当使用 == 比较原始类型值时，如果两个值相同，则结果为 true。当使用 == 比较引用时，如果两个引用指向同一个对象，则结果为 true。
- Java 将所有内容相同的字符串字面量视为单个 String 对象。
- String 方法 equalsIgnoreCase 执行不区分大小写的字符串比较。
- String 方法 compareTo 使用字典序比较，如果 String 相等则返回 0，如果调用 compareTo 的 String 小于参数 String 则返回负数，如果调用 compareTo 的 String 大于参数 String 则返回正数。
- String 方法 startsWith 和 endsWith（第 624 页）分别确定字符串是否以指定字符开头或结尾。
- String 方法 indexOf 定位字符串中字符或子字符串的第一次出现。String 方法 lastIndexOf 定位字符串中字符或子字符串的最后一次出现。
- String 方法 substring 复制并返回现有字符串对象的一部分。
- String 方法 concat（第 628 页）连接两个字符串对象并返回一个新字符串对象。
- String 方法 replace 返回一个新字符串对象，该对象将 String 中其第一个字符参数的每次出现替换为其第二个字符参数。此方法的重载版本使您可以替换子字符串而不是单个字符。
- String 方法 toUpperCase（第 630 页）返回一个新字符串，在原始字符串有小写字母的位置使用大写字母。String 方法 toLowerCase（第 630 页）返回一个新字符串，在原始字符串有大写字母的位置使用小写字母。
- String 方法 trim（第 630 页）返回一个新字符串对象，其中字符串开头和结尾的所有空白字符（例如，空格、换行符和制表符）已被删除。
- String 方法 toCharArray（第 630 页）返回一个包含字符串字符副本的 char 数组。
- String 类静态方法 valueOf 将其参数转换为字符串。

### 第 14.4 节 类 StringBuilder

类 StringBuilder 提供构造函数，使 StringBuilder 可以在没有字符且初始容量为 16 个字符的情况下初始化，在没有字符且初始容量由整数参数指定的情况下初始化，或使用 String 参数的字符副本及其初始容量为 String 参数中的字符数加 16 的情况下初始化。

- StringBuilder 方法 length（第 633 页）返回 StringBuilder 当前存储的字符数。StringBuilder 方法 capacity（第 633 页）返回在不分配更多内存的情况下可以存储在 StringBuilder 中的字符数。
- StringBuilder 方法 ensureCapacity（第 633 页）确保 StringBuilder 至少具有指定的容量。方法 setLength 增加或减少 StringBuilder 的长度。
- StringBuilder 方法 charAt（第 634 页）返回指定索引处的字符。方法 setCharAt（第 634 页）设置指定位置的字符。StringBuilder 方法 getChars（第 634 页）将 StringBuilder 中的字符复制到作为参数传递的字符数组中。
- StringBuilder 的重载 append 方法（第 635 页）将原始类型、字符数组、String、Object 或 CharSequence 值添加到 StringBuilder 的末尾。
- StringBuilder 的重载 insert 方法（第 637 页）将原始类型、字符数组、String、Object 或 CharSequence 值插入到 StringBuilder 的任何位置。

### 第 14.5 节 类 Character

- Character 方法 isDefined（第 640 页）确定字符是否在 Unicode 字符集中。
- Character 方法 isDigit（第 640 页）确定字符是否是定义的 Unicode 数字。
- Character 方法 isJavaIdentifierStart（第 640 页）确定字符是否可用作 Java 标识符的第一个字符。Character 方法 isJavaIdentifierPart（第 640 页）确定字符是否可用于标识符中。
- Character 方法 isLetter（第 640 页）确定字符是否是字母。Character 方法 isLetterOrDigit（第 640 页）确定字符是否是字母或数字。
- Character 方法 isLowerCase（第 640 页）确定字符是否是小写字母。Character 方法 isUpperCase（第 640 页）确定字符是否是大写字母。
- Character 方法 toLowerCase（第 640 页）将字符转换为其小写等效字符。Character 方法 toUpperCase（第 640 页）将字符转换为其大写等效字符。
- Character 方法 digit（第 641 页）将其字符参数转换为由其整数参数 radix（第 641 页）指定的数字系统中的整数。Character 方法 forDigit（第 641 页）将其整数参数 digit 转换为由其整数参数 radix 指定的数字系统中的字符。
- Character 方法 charValue（第 642 页）返回 Character 对象中存储的 char。Character 方法 toString 返回 Character 的 String 表示形式。

### 第 14.6 节 字符串标记化

- 类 String 的 split 方法（第 643 页）根据指定为参数的分隔符对 String 进行标记化，并返回包含标记的 String 数组（第 643 页）。

