

## 使用 switch 语句

当有多个选项且必须从中选择一个选项时，可以使用 `switch` 语句。根据所选选项，将执行特定任务。这里的任务表示一条或多条语句。使用 `switch` 语句的一般语法如下：

```
switch (variable) {
    case value 1: statements 1;
    case value 2: statements 2;
    case value 3: statements 3;
    :
    case value n : statements n;
    [default : default_statements;]
}
```

在上述语法中，根据变量的值，将执行特定任务（语句）。如果变量值等于 `value1`，将执行 statements1；如果变量值为 `value2`，将执行 statements2，以此类推。如果变量值不等于 `value1`、`value2` 等，则不会执行任何语句。在这种情况下，控制权将转移到 `default` 子句，并执行 `default_statements` 集合。在上述语法中，默认语句被方括号 `[]` 括起来，因为它是可选的。应记住，不能将所有数据类型与 switch 语句一起使用。只能使用 `char`、`int`、`byte`、`short` 和 `string` 类型。清单 16 展示了如何在 `SwitchDemo.java` 文件中使用 switch 语句（可以在光盘的 code/chapter 4 文件夹中找到 `SwitchDemo.java` 文件）：

### 清单 16：使用 switch 语句

```
class SwitchDemo {
    public static void main(String args[]) {
        char country='i'; // country is set to 'i'
        switch(country) {
            case 'a': System.out.println("America");
            case 'c': System.out.println("Canada");
            case 'i': System.out.println("India");
            case 'e': System.out.println("England");
            default: System.out.println("No Country");
        }
    }
}
```

在清单 16 中，声明了一个名为 `country` 的 `char` 类型变量，并将其初始化为 `i`。根据变量 `country` 中存储的值，当值为 `a` 时显示 `America`；当值为 `c` 时显示 `Canada`；当值为 `i` 时显示 `India`；当值为 `e` 时显示 `England`。如果 country 的值不是指定的值（`a`、`c`、`i` 或 `e`）之一，则将显示默认语句中的值。图 16 显示了清单 16 的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_267_0.png)

### 图 16：显示 SwitchDemo 类的输出

图 16 显示的输出与预期不符。你本期望它显示 India，但它却显示了从 India 开始的每条语句。这里的问题是，可能是什么原因？变量 country 的值设置为 ‘i’，因此应该显示 India，但你发现它执行了 India 之后的其余语句。出现此问题的原因是，一旦显示 India，控制权就无法退出 switch 语句。为此，程序中应使用 break 语句（清单 16），它允许程序在显示 India 后退出 switch 语句，如清单 17 所示（可以在光盘的 code/chapter 4 文件夹中找到 SwitchBreakDemo.java 文件程序）：

### 清单 17：使用 switch break 语句

```
class SwitchBreakDemo {
public static void main(String args[]) {
char country='i'; // country is set to 'i'
switch(country) {
case 'a': System.out.println("America");
break;
case 'c': System.out.println("Canada");
case 'i': System.out.println("India");
break;
case 'e': System.out.println("England");
break;
default: System.out.println("No Country");
}
}
}
```

在清单 17 中，i 变为 true，因此 JVM 显示 India 然后执行 break，从而终止 switch 块。图 17 显示了 SwitchBreakDemo 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_267_1.png)

### 图 17：显示 SwitchBreakDemo 类的输出

在图 17 中，这次只显示了 India。这是因为使用了 break 语句。

至此，你已学习了各种选择语句。现在让我们看看另一类用于重复执行一段语句的控制流语句。这类控制流语句称为迭代语句。让我们在下一节中讨论迭代语句。

## 使用迭代语句

将同一代码片段重复执行多次称为迭代。迭代背后的基本逻辑是，一系列语句会重复执行，直到满足某个条件。当该条件为假时，迭代终止，循环完成。Java 中有多种类型的迭代语句可用。迭代语句在 Java 中也称为循环。本节讨论的迭代语句如下：

- while 循环
- do-while 循环
- for 循环
- for each 循环
- 嵌套循环

现在让我们详细讨论迭代语句的类型。

### 使用 while 循环

while 循环的功能是在条件评估为 true 之前执行特定的语句块。一旦条件变为 false，循环即终止。使用 while 循环的一般语法如下：

```
while (conditional expression is true) {
Statements to be executed;
}
```

在上述语法中，首先测试条件。如果条件为 true，则随后的语句将重复执行，直到条件不再为 true。一旦条件变为 false，循环即终止。while 块内必须有一个递增/递减语句，以使评估结果返回 false；否则，将创建一个无限循环。清单 18 展示了如何在 WhileDemo.java 文件中使用 while 循环（可以在光盘的 code\chapter 4 文件夹中找到 WhileDemo.java 文件）：

### 清单 18：使用 while 循环语句

```
class WhileDemo {
public static void main(String args[]) {
int i=1; // setting the value to 1
while(i<=20) {
System.out.println(i); // display i
i=i+2; // increment the value by 2
}
}
}
```

在清单 18 中，使用 while 循环显示前十个奇数。首先，将变量 i 设置为 1。要显示奇数，i 在每次迭代中递增 2。当评估结果为 false 时，即一旦 i 的值超过 20，循环即终止。图 18 显示了清单 18 的输出。

![](img/f9857ae7ef08568f471b41c07cb64954_269_0.png)

### 图 18：显示 WhileDemo 程序的输出

在图 18 中，使用 while 循环显示了 1 到 20 的奇数。现在让我们看看另一种称为 do-while 循环的循环，它几乎与 while 循环相同，但略有不同。与 while 循环不同，do-while 循环始终会至少执行一次语句代码，因为条件表达式在循环末尾进行评估。让我们在下一小节中了解 do-while 循环。

### 使用 do-while 循环

do-while 循环的工作方式与 while 循环类似，只要条件为 true，就会执行一组语句。如果条件变为 false，执行流程将退出 do-while 循环。但是，在 do-while 循环中，与循环关联的语句至少会执行一次。使用 do-while 循环的一般语法如下：

```
do{
statements;
} while(condition);
```

在上述语法中，语句代码后跟 while 关键字和一个测试表达式。如果评估结果为 true，控制权将返回到 do 关键字，并继续执行，直到评估结果为 false。清单 19 展示了如何在 DoWhileDemo.java 文件中使用 do-while 循环（可以在光盘的 code/chapter 4 文件夹中找到 DoWhileDemo.java 文件）：

### 清单 19：使用 do-while 循环语句

```
class DoWhileDemo {
public static void main(String args[]) {
int i=2; // setting the value to 2
do{
System.out.println(i); // display i
i=i+2; // increment the value by 2
} while(i<=20);
}
}
```

