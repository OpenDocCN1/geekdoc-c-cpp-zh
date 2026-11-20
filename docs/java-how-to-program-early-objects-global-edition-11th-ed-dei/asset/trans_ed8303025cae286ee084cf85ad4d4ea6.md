
条件 age > 65 可能会被求值，以确定一个人是否为老年人。if 语句考虑组合条件

```
gender == FEMALE && age > 65
```

当且仅当两个简单条件都为 True 时，该条件为真。在这种情况下，if 语句的主体将 seniorFemales 加 1。如果其中一个或两个简单条件为 false，程序将跳过递增。

同样，以下条件确保成绩在 1–100 范围内：

```
grade >= 1 && grade <= 100
```

当且仅当 grade 大于或等于 1 且 grade 小于或等于 100 时，该条件为真。一些程序员发现，与添加冗余括号相比，前面的组合条件更易读，如：

```
(grade >= 1) && (grade <= 100)
```

图 5.15 中的表格总结了 && 运算符，显示了 expression1 和 expression2 的 false 和 true 值的所有四种可能组合。此类表格称为真值表。Java 对包含关系运算符、相等运算符或逻辑运算符的所有表达式求值为 false 或 true。

| expression1 | expression2 | expression1 && expression2 |
|---|---|---|
| false | false | false |
| false | true | false |
| true | false | false |
| true | true | true |

图 5.15 | &&（条件 AND）运算符真值表。

### 5.9.2 条件 OR (||) 运算符

现在假设我们希望在选择某条执行路径之前，确保两个条件中有一个或两个都为真。在这种情况下，我们使用 ||（条件 OR）运算符，如以下程序段所示：

```
if ( (semesterAverage >= 90) || (finalExam >= 90) ) {
 System.out.print( "Student grade is A" );
 }
```

该语句也包含两个简单条件。条件 semesterAverage >= 90 用于求值，以确定学生是否因整个学期的扎实表现而值得在课程中获得 A。条件 finalExam >= 90 用于求值，以确定学生是否因期末考试的出色表现而值得在课程中获得 A。然后 if 语句考虑组合条件

```
(semesterAverage >= 90) || (finalExam >= 90)
```

如果其中一个或两个简单条件为真，则授予学生 A。只有当两个简单条件都为 false 时，消息“Student grade is A”才不会被打印。图 5.16 是运算符条件 OR (||) 的真值表。运算符 && 的优先级高于运算符 ||。两个运算符都从左到右结合。

| expression1 | expression2 | expression1 || expression2 |
|---|---|---|
| false | false | false |
| false | true | true |
| true | false | true |
| true | true | true |

图 5.16 ||（条件 OR）运算符真值表。

### 5.9.3 复杂条件的短路求值

包含 && 或 || 运算符的表达式的部分仅在确定条件为真或假之前进行求值。因此，表达式

```
(gender == FEMALE && (age >= 65)
```

的求值在 gender 不等于 FEMALE 时立即停止（即，整个表达式为 false），并在 gender 等于 FEMALE 时继续（即，如果条件 age > 65 为真，整个表达式仍可能为真）。条件 AND 和条件 OR 表达式的此特性称为短路求值。

> 常见编程错误 5.8
> 在使用 && 的表达式中，一个条件——我们称其为依赖条件——可能要求另一个条件为真，才能使依赖条件的求值有意义。在这种情况下，应将依赖条件放在 && 运算符之后，以防止运行时错误。考虑表达式 ((i != 0) && (10 / i == 2))。依赖条件 (10 / i == 2) 必须出现在 && 之后，以防止除以零的可能性。

### 5.9.4 布尔逻辑 AND (&) 和布尔逻辑包含 OR (|) 运算符

布尔逻辑 AND (&) 和布尔逻辑包含 OR (|) 运算符与 && 和 || 运算符相同，区别在于 & 和 | 运算符始终对两个操作数求值（即，它们不执行短路求值）。因此，表达式

```
(gender == 1) & (age >= 65)
```

无论 gender 是否等于 1，都会对 age >= 65 求值。如果右操作数具有所需的副作用（即对变量值的修改），这很有用。例如，

```
(birthday == true) || ++age >= 65
```

保证会对条件 ++age >= 65 求值。因此，无论整个表达式为真还是假，变量 age 都会递增。

> 错误预防提示 5.11
> 为清晰起见，避免在条件中使用具有副作用（例如赋值）的表达式。它们会使代码更难理解，并可能导致微妙的逻辑错误。

> **错误预防提示 5.12**
>
> 通常不应在条件中使用赋值 (=) 表达式。每个条件都必须产生布尔值；否则，会发生编译错误。在条件中，仅当将布尔表达式赋给布尔变量时，赋值才会编译。

### 5.9.5 布尔逻辑异或 (^)

包含布尔逻辑异或 (^) 运算符的简单条件 *当且仅当* 其一个操作数为真且另一个为假时为真。如果两者都为真或两者都为假，则整个条件为 false。图 5.17 是布尔逻辑异或运算符 (^) 的真值表。该运算符保证对 *两个* 操作数求值。

| expression1 | expression2 | expression1 ^ expression2 |
|---|---|---|
| false | false | false |
| false | true | true |
| true | false | true |
| true | true | false |

**图 5.17** | ^（布尔逻辑异或）运算符真值表。

### 5.9.6 逻辑非 (!) 运算符

!（逻辑非，也称为逻辑否定或逻辑补）运算符“反转”条件的含义。与逻辑运算符 &&、||、& 和 ^ 不同，它们是组合两个条件的 **二元** 运算符，而逻辑否定运算符是只有一个条件作为操作数的 **一元** 运算符。该运算符放在条件之前，以在原始条件（不带逻辑否定运算符）为 false 时选择执行路径，如以下程序段所示：

```java
if ( ! ( grade == sentinelValue ) ) {
    System.out.printf("The next grade is %d\n", grade);
}
```

仅当 grade 不等于 sentinelValue 时，才执行 printf 调用。条件 grade == sentinelValue 周围的括号是必需的，因为逻辑否定运算符的优先级 **高于** 相等运算符。

在大多数情况下，您可以通过使用适当的关系或相等运算符以不同的方式表达条件来避免使用逻辑否定。例如，前面的语句也可以写成如下形式：

```java
if ( grade != sentinelValue ) {
    System.out.printf("The next grade is %d\n", grade);
}
```

这种灵活性可以帮助您以更方便的方式表达条件。图 5.18 是逻辑否定运算符的真值表。

| expression | !expression |
| :--- | :--- |
| false | true |
| true | false |

图 5.18 | !（逻辑非）运算符真值表。

### 5.9.7 逻辑运算符示例

图 5.19 使用逻辑运算符生成本节讨论的真值表。输出显示了求值的布尔表达式及其结果。我们使用 %b 格式说明符根据布尔表达式的值显示单词“true”或单词“false”。第 7–11 行生成 && 的真值表。第 14–18 行生成 || 的真值表。第 21–25 行生成 & 的真值表。第 28–33 行生成 | 的真值表。第 36–41 行生成 ^ 的真值表。

```java
// Fig. 5.19: LogicalOperators.java
// Logical operators.

public class LogicalOperators {
   public static void main(String[] args) {
      // create truth table for && (conditional AND) operator
      System.out.printf("%s%n%s: %b%n%s: %b%n%s: %b%n%s: %b%n",
         "Conditional AND (&&)", "false && false", (false && false),
         "false && true", (false && true),
         "true && false", (true && false),
         "true && true", (true && true));

      // create truth table for || (conditional OR) operator
      System.out.printf("%s%n%s: %b%n%s: %b%n%s: %b%n%s: %b%n",
         "Conditional OR (||", "false || false", (false || false),
         "false || true", (false || true),
         "true || false", (true || false),
         "true || true", (true || true));

      // create truth table for & (boolean logical AND) operator
      System.out.printf("%s%n%s: %b%n%s: %b%n%s: %b%n%s: %b%n",
         "Boolean logical AND (&)", "false & false", (false & false),
         "false & true", (false & true),
         "true & false", (true & false),
         "true & true", (true & true));

      // create truth table for | (boolean logical inclusive OR) operator
      System.out.printf("%s%n%s: %b%n%s: %b%n%s: %b%n%s: %b%n",
         "Boolean logical inclusive OR (|)", "false | false", (false | false),
         "false | true", (false | true),
         "true | false", (true | false),
         "true | true", (true | true));
   }
}
```

图 5.19 | 逻辑运算符。（第 1 部分，共 2 部分。）
