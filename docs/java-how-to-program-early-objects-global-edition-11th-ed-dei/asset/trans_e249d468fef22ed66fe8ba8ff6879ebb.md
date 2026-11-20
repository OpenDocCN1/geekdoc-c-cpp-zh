

"最外层" if...else 语句被跳过。许多程序员更喜欢将前面的嵌套 if...else 语句写成

```java
if (studentGrade >= 90) {
   System.out.println("A");
}
else if (studentGrade >= 80) {
   System.out.println("B");
}
else if (studentGrade >= 70) {
   System.out.println("C");
}
else if (studentGrade >= 60) {
   System.out.println("D");
}
else {
   System.out.println("F");
}
```

这两种形式除了间距和缩进（编译器会忽略这些）之外是相同的。后一种形式避免了代码向右的深层缩进。这种缩进通常会使源代码行留下的空间很少，迫使行被拆分。

### 4.6.2 悬空 else 问题

在全文中，我们始终将控制语句体用花括号（{ 和 }）括起来。这避免了一种称为“悬空 else”问题的逻辑错误。我们将在练习 4.27–4.29 中调查此问题。

### 4.6.3 块

if 语句通常期望其主体中只有一条语句。要在 if 的主体中（或 if...else 语句中 else 的主体中）包含多条语句，请将语句用花括号括起来。花括号内包含的语句（例如方法的主体）构成一个块。块可以放置在方法中任何可以放置单条语句的位置。以下示例在 if...else 语句的 else 部分中包含一个多语句块：

```java
if (grade > 60) {
   System.out.println("Passed");
}
else {
   System.out.println("Failed");
   System.out.println("You must take this course again.");
}
```

在这种情况下，如果 grade 小于 60，程序将执行 else 主体中的两条语句并打印

失败
你必须再次修读这门课程。

注意 else 子句中围绕两条语句的花括号。这些花括号很重要。如果没有花括号，语句

```java
System.out.println("You must take this course again.");
```

将位于 if...else 语句 else 部分主体之外，并且无论 grade 是否小于 60 都会执行。

语法错误（例如缺少花括号）会被编译器捕获。逻辑错误（例如，块中两个花括号都被遗漏）在执行时显现。致命逻辑错误会导致程序失败并提前终止。非致命逻辑错误允许程序继续执行，但会导致其产生错误结果。

正如块可以放置在任何可以放置单条语句的位置一样，也可以有空语句。回顾第 2.8 节，空语句通过在通常应放置语句的位置放置分号 (;) 来表示。

### 常见编程错误 4.1

在 if 或 if...else 语句的条件后放置分号会导致单选 if 语句出现逻辑错误，并导致双选 if...else 语句出现语法错误（当 if 部分包含实际主体语句时）。

### 4.6.4 条件运算符 (? :)

Java 提供了条件运算符 (? :)，可用于替代简单的 if...else 语句。这可以使你的代码更简洁、更清晰。条件运算符是唯一的三元运算符（即，它接受三个操作数）。操作数和 ?: 符号共同构成一个条件表达式。第一个操作数（? 左侧）是一个布尔表达式（即，求值为布尔值——true 或 false 的条件），第二个操作数（? 和 : 之间）是条件为 true 时条件表达式的值，第三个操作数（: 右侧）是条件为 false 时条件表达式的值。例如，以下语句打印 println 的条件表达式参数的值：

```java
System.out.println(studentGrade >= 60 ? "Passed" : "Failed");
```

如果布尔表达式 studentGrade > 60 为 true，此语句中的条件表达式求值为 "Passed"；如果为 false，则求值为 "Failed"。因此，带有条件运算符的此语句基本上执行与本节前面所示的 if...else 语句相同的功能。条件运算符的优先级较低，因此通常将整个条件表达式放在括号中。条件表达式可以用作较大表达式的部分，而 if...else 语句则不能。

### 错误预防提示 4.2

对 ?: 运算符的第二个和第三个操作数使用相同类型的表达式，以避免微妙的错误。

## 4.7 学生类：嵌套 if...else 语句

图 4.4–4.5 的示例演示了一个嵌套 if...else 语句，该语句根据学生在课程中的平均分确定学生的等级。

### 类 Student

类 Student（图 4.4）具有与类 Account（在第 3 章中讨论）相似的特性。类 Student 存储学生的姓名和平均分，并提供操作这些值的方法。

```java
// Fig. 4.4: Student.java
// Student class that stores a student name and average.
public class Student {
   private String name;
   private double average;

   // constructor initializes instance variables
   public Student(String name, double average) {
      this.name = name;

      // validate that average is > 0.0 and <= 100.0; otherwise,
      // keep instance variable average's default value (0.0)
      if (average > 0.0) {
         if (average <= 100.0) {
            this.average = average; // assign to instance variable
         }
      }
   }

   // sets the Student's name
   public void setName(String name) {
      this.name = name;
   }

   // retrieves the Student's name
   public String getName() {
      return name;
   }

   // sets the Student's average
   public void setAverage(double studentAverage) {
      // validate that average is > 0.0 and <= 100.0; otherwise,
      // keep instance variable average's current value
      if (average > 0.0) {
         if (average <= 100.0) {
            this.average = average; // assign to instance variable
         }
      }
   }

   // retrieves the Student's average
   public double getAverage() {
      return average;
   }

   // determines and returns the Student's letter grade
   public String getLetterGrade() {
      String letterGrade = ""; // initialized to empty String

      if (average > 90.0) {
         letterGrade = "A";
      }
      else if (average >= 80.0) {
         letterGrade = "B";
      }
      else if (average >= 70.0) {
         letterGrade = "C";
      }
      else if (average >= 60.0) {
         letterGrade = "D";
      }
      else {
         letterGrade = "F";
      }

      return letterGrade;
   }
}
```

### 图 4.4 | 存储学生姓名和平均分的学生类。（第 2 部分，共 2 部分）

该类包含：

- 类型为 String 的实例变量 name（第 4 行），用于存储 Student 的姓名
- 类型为 double 的实例变量 average（第 5 行），用于存储 Student 在课程中的平均分
- 一个构造函数（第 8–18 行），用于初始化 name 和 average——在第 5.9 节中，你将学习如何使用能够测试多个条件的逻辑运算符更简洁地表达第 13–14 行和第 34–35 行
- 方法 setName 和 getName（第 21–28 行），用于设置和获取 Student 的姓名
- 方法 setAverage 和 getAverage（第 31–44 行），用于设置和获取 Student 的平均分
- 方法 getLetterGrade（第 47–67 行），它使用嵌套 if...else 语句根据 Student 的平均分确定 Student 的等级

构造函数和方法 setAverage 均使用嵌套 if 语句（第 13–17 行和第 34–38 行）来验证用于设置平均分的值——这些语句确保该值大于 0.0 且小于或等于 100.0；否则，average 的值保持不变。每个 if 语句包含一个简单条件。如果第 13 行的条件为 true，则才会测试第 14 行的条件，并且仅当第 13 行和第 14 行的条件均为 true 时，第 15 行的语句才会执行。

### 软件工程观察 4.1

回顾第 3 章，不应从构造函数中调用方法（我们将在第 10 章“面向对象编程：多态性和接口”中解释原因）。因此，图 4.4 的第 13–17 行和第 34–38 行以及后续示例中存在重复的验证代码。

### 类 StudentTest

为了演示类 Student 的 getLetterGrade 方法中的嵌套 if...else 语句，类 StudentTest 的 main 方法（图 4.5）创建两个 Student 对象（第 5–

