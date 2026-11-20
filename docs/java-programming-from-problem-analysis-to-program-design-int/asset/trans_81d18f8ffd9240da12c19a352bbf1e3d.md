
```
u = 12.5; //Line 2
v = 3.0; //Line 3
System.out.println("Line 4: " + u + " to " + "the power of " + v + " = " + Math.pow(u, v)); //Line 4
System.out.println("Line 5: Square root of " + "42.25 = " + Math.sqrt(42.25)); //Line 5
u = Math.pow(8.5, 2.0); //Line 6
System.out.println("Line 7: u = " + u); //Line 7
}
```

### 示例运行：

```
Line 1: 2 to the power of 6 = 64.0
Line 4: 12.5 to the power of 3.0 = 1953.125
Line 5: Square root of 42.25 = 6.5
Line 7: u = 72.25
```

前面的程序的工作原理如下。第 1 行的语句使用函数 pow 来确定并输出 2^6。第 2 行的语句将 u 设置为 12.5，第 3 行的语句将 v 设置为 3.0。第 4 行的语句确定并输出 u^v。第 5 行的语句使用 Math 类的方法 sqrt 来确定并输出 42.25 的平方根。第 6 行的语句确定并将 8.5^2 赋值给 u。第 7 行的语句输出 u 的值。

## 类（对象）名与类成员之间的点：注意事项

在第 2 章中，你学习了如何使用 Scanner 类的方法 nextInt 来输入下一个标记，该标记可以表示为整数。在前一节中，你学习了如何使用 Math 类的方法 pow。

考虑以下语句：

```
x = console.nextInt();
```

其中 x 是 int 类型的变量。注意 console 和 nextInt 之间的点；对象 console 的名称和方法 nextInt 的名称由点分隔。

在 Java 中，点（.）是一个称为成员访问运算符的运算符。

省略 console 和 nextInt 之间的点会导致语法错误。在语句中：

```
x = console.nextInt();
```

consoleNextInt 将成为一个新标识符。如果在程序中使用了 consoleNextInt，编译器（可能）会生成未声明标识符语法错误。同样，省略括号（如 console.nextInt）也会导致语法错误。

通常，多个方法和/或变量与特定类相关联，各自执行特定工作。在点表示法中，点分隔类变量名（即对象名）与成员或方法名。还值得注意的是，方法通过括号的存在与（引用）变量区分开来，且没有参数的方法必须有空括号（如 nextInt()）。例如，console 是（引用）变量的名称，nextInt 是方法的名称。

## 类 String

本节介绍如何使用 String 方法来操作字符串。首先，我们回顾在使用字符串和 String 类时通常使用的一些术语。

考虑以下语句：

```
String name;        //Line 1
name = "Lisa Johnson";  //Line 2
```

第 1 行的语句将 name 声明为 String 变量。第 2 行的语句创建字符串 "Lisa Johnson" 并将其赋值给 name。

在第 2 行的语句中，我们通常说 String 对象（或字符串 "Lisa Johnson"）被赋值给 String 变量或变量 name。实际上，如前所述，带有值 "Lisa Johnson" 的 String 对象会被实例化（如果尚未创建），并且对象的地址存储在 name 中。每当我们使用术语“字符串 name”时，我们指的是包含字符串 "Lisa Johnson" 的对象。同样，当我们使用术语（引用）变量 name 或 String 变量 name 时，我们只是指 name，其值是一个地址。

本节其余部分介绍 String 类的各种特性。在第 2 章中，你学习了可以使用运算符 + 连接两个字符串。String 类提供了各种方法，允许我们以多种方式处理字符串。例如，我们可以查找字符串的长度、提取字符串的一部分、在另一个字符串中查找特定字符串的位置、将数字转换为字符串，以及将数字字符串转换为数字。

与 String 类关联的每个方法都实现特定操作并具有特定名称。例如，用于确定字符串长度的方法名为 length，用于从另一个字符串中提取字符串的方法名为 substring。

如前一节“在程序中使用预定义类和方法”中所述，通常，要使用方法，你必须知道包含该方法的类的名称以及包含该类的包的名称；你必须导入该类；并且你必须知道方法名、其参数以及方法的功能。但是，因为 Java 系统会自动使 String 类可用，所以你不需要导入该类。因此，要使用 String 方法，你需要知道其名称、参数以及方法的功能。

请回顾，字符串（字面量）是 0 个或多个字符的序列，字符串字面量用双引号括起来。第一个字符的索引（位置）为 0，第二个字符的索引为 1，依此类推。字符串的长度是其中的字符数，而不是最大索引。

> 如果 length 表示字符串的长度且 length 不为零（即字符串不为 null），则 length - 1 给出字符串中最后一个字符的索引。

在 String 变量上使用 String 方法的一般表达式为：

```
StringVariable.StringMethodName(parameters)
```

在此语句中，变量名和方法名由点（.）分隔。例如，如果 name 是 String 变量，且 name = "Lisa Johnson"，则表达式

```
name.length()
```

的值为 12。

表 3-1 列出了 String 类的常用方法。假设 sentence 是一个 String。假设 sentence = "Programming with Java"。那么 sentence 中的每个字符及其位置如下：

| sentence = "Programming with Java"; | P | r | o | g | r | a | m | m | i | n | g | ' ' | w | i | t | h | ' ' | J | a | v | a |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |

### 表 3-1 常用的 String 方法

```
char charAt(int index)
//Returns the character at the position specified by index
//Example: sentence.charAt(3) returns 'g'

int indexOf(char ch)
//Returns the index of the first occurrence of the character
//specified by ch; If the character specified by ch does not
//appear in the string, it returns -1
//Example: sentence.indexOf('J') returns 17
//Example: sentence.indexOf('a') returns 5
```

### 表 3-1 常用的 String 方法（续）

```
int indexOf(char ch, int pos)
//Returns the index of the first occurrence of the character
//specified by ch; The parameter pos specifies where to
//begin the search; If the character specified by ch does not
//appear in the string, it returns -1
//Example: sentence.indexOf('a', 10) returns 18

int indexOf(String str)
//Returns the index of the first occurrence of the string
//specified by str; If the string specified by str does not
//appear in the string, it returns -1
//Example: sentence.indexOf("ing") returns 8

int indexOf(String str, int pos)
//Returns the index of the first occurrence of the String
//specified by str; The parameter pos specifies where to begin
//the search; If the string specified by str does not appear
//in the string, it returns -1
//Example: sentence.indexOf("a", 10) returns 18
// sentence.indexOf("Pr", 10) returns -1

String concat(String str)
//Returns the string that is this string concatenated with str
//Example: The expression " is fun."
// sentence.concat(" is fun.")
// returns the string "Programming with Java is fun."

int compareTo(String str)
//Compares two strings character by character
//Returns a negative value if this string is less than str
//Returns 0 if this string is same as str
//Returns a positive value if this string is greater than str

boolean equals(String str)
//Returns true if this string is same as str

int length()
//Returns the length of the string
//Example: sentence.length() returns 21, the number of characters in
// "Programming with Java"

String replace(char charToBeReplaced, char charReplacedWith)
//Returns the string in which every occurrence of
//charToBeReplaced is replaced with charReplacedWith
//Example: sentence.replace('a', '*') returns the string
// "Progr*mming with J*v*"
// Each occurrence of a is replaced with *
```
