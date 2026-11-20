

```java
// predicate method returns whether the state has no-fault insurance
public boolean isNoFaultState() {
   boolean noFaultState;

   // determine whether state has no-fault auto insurance
   switch (getState()) { // get AutoPolicy object's state abbreviation
      case "MA": case "NJ": case "NY": case "PA":
         noFaultState = true;
         break;

      default:
         noFaultState = false;
         break;
   }

   return noFaultState;
} // end method isNoFaultState
```

图 5.11 | 类 isNoFaultState，switch 策略。（第 2 部分，共 2 部分。）

在方法 isNoFaultState 中，switch 语句的控制表达式（第 51 行）是 AutoPolicy 方法 getState 返回的 String。switch 语句将控制表达式的值与 case 标签（第 52 行）进行比较，以确定保单是否在马萨诸塞州、新泽西州、纽约州或宾夕法尼亚州（即无过失州）持有。如果匹配，则第 53 行将局部变量 noFaultState 设置为 true，switch 语句终止；否则，default 分支将 noFaultState 设置为 false（第 56 行）。然后，方法 isNoFaultState 返回局部变量 noFaultState 的值。

为简单起见，我们没有在构造函数或 set 方法中验证 AutoPolicy 的数据，并假设州缩写始终为两个大写字母。此外，实际的 AutoPolicy 类可能包含许多其他实例变量和方法，用于存储账户持有人姓名、地址等数据。在练习 5.30 中，你将被要求通过验证其州缩写来增强类 AutoPolicy，使用你将在第 5.9 节学到的技术。

### 类 AutoPolicyTest

类 AutoPolicyTest（图 5.12）创建两个 AutoPolicy 对象（main 中的第 6–9 行）。第 12–13 行将每个对象传递给静态方法 policyInNoFaultState（第 18–25 行），该方法使用 AutoPolicy 方法来确定并显示它接收的对象是否代表无过失汽车保险州中的保单。

```java
// Fig. 5.12: AutoPolicyTest.java
// Demonstrating Strings in switch.

public class AutoPolicyTest {
   public static void main(String[] args) {
      // create two AutoPolicy objects
      AutoPolicy policy1 =
         new AutoPolicy(11111111, "Toyota Camry", "NJ");
```

图 5.12 | 在 switch 中演示字符串。（第 1 部分，共 2 部分。）

```java
AutoPolicy policy2 =
   new AutoPolicy(22222222, "Ford Fusion", "ME");
// display whether each policy is in a no-fault state
policyInNoFaultState(policy1);
policyInNoFaultState(policy2);
}
// method that displays whether an AutoPolicy
// is in a state with no-fault auto insurance
public static void policyInNoFaultState(AutoPolicy policy) {
   System.out.println("The auto policy:");
   System.out.printf(
      "Account #: %d; Car: %s; State %s %s %s%n%n",
      policy.getAccountNumber(), policy.getMakeAndModel(),
      policy.getState(),
      (policy.isNoFaultState() ? "is": "is not"),
      "a no-fault state");
}
```

自动保单：
账户 #: 11111111; 车: Toyota Camry;
州 NJ 是无过失州

自动保单：
账户 #: 22222222; 车: Ford Fusion;
州 ME 不是无过失州

图 5.12 | 在 switch 中演示字符串。（第 2 部分，共 2 部分）

## 5.8 break 和 continue 语句

除了选择语句和迭代语句外，Java 还提供 break 语句（我们在 switch 语句的上下文中讨论过）和 continue 语句（在本节和在线附录 L 中介绍）来改变控制流。前一节展示了如何使用 break 来终止 switch 语句的执行。本节讨论如何在迭代语句中使用 break。

### 5.8.1 break 语句

break 语句在 while、for、do...while 或 switch 中执行时，会导致立即退出该语句。执行继续于控制语句后的第一条语句。break 的常见用途是提前退出循环或跳过 switch 的其余部分（如图 5.9 所示）。

图 5.13 演示了一个退出 for 的 break 语句。当 for 语句中嵌套在第 8–10 行的 if 语句检测到 count 为 5 时，第 9 行的 break 语句执行。这会终止 for 语句，程序继续执行第 15 行（for 语句后立即），该行显示一条消息，指示循环终止时控制变量的值。循环体只完全执行了四次，而不是 10 次。

```java
// Fig. 5.13: BreakTest.java
// break statement exiting a for statement.
public class BreakTest {
   public static void main(String[] args) {
      int count; // control variable also used after loop terminates

      for (count = 1; count <= 10; count++) { // loop 10 times
         if (count == 5) {
            break; // terminates loop if count is 5
         }

         System.out.printf("%d ", count);
      }

      System.out.printf("%nBroke out of loop at count = %d%n", count);
   }
}
```

1 2 3 4
在 count = 5 时跳出循环

图 5.13 | 退出 for 语句的 break 语句。

### 5.8.2 continue 语句

continue 语句在 while、for 或 do...while 中执行时，会跳过循环体中剩余的语句，并继续执行循环的下一次迭代。在 while 和 do...while 语句中，程序在 continue 语句执行后立即评估循环继续测试。在 for 语句中，增量表达式先执行，然后程序评估循环继续测试。

图 5.14 使用 continue（第 7 行）在嵌套 if 确定 count 的值为 5 时跳过第 10 行的语句。当 continue 语句执行时，程序控制继续执行 for 语句（第 5 行）中的控制变量增量。

```java
// Fig. 5.14: ContinueTest.java
// continue statement terminating an iteration of a for statement.
public class ContinueTest {
   public static void main(String[] args) {
      for (int count = 1; count <= 10; count++) { // loop 10 times
         if (count == 5) {
            continue; // skip remaining code in loop body if count is 5
         }

         System.out.printf("%d ", count);
      }

      System.out.printf("%nUsed continue to skip printing 5%n");
   }
}
```

图 5.14 | 终止 for 语句一次迭代的 continue 语句。（第 1 部分，共 2 部分。）

1 2 3 4 6 7 8 9 10
使用 continue 跳过打印 5

图 5.14 | 终止 for 语句一次迭代的 continue 语句。（第 2 部分，共 2 部分。）

在第 5.3 节中，我们指出 while 在大多数情况下可以替代 for。但当 while 中的增量表达式位于 continue 语句之后时，情况并非如此。在这种情况下，增量不会在程序评估迭代继续条件之前执行，因此 while 的执行方式与 for 不同。

> **软件工程观察 5.1**
> 有些程序员认为 break 和 continue 违反了结构化程序设计。使用结构化程序设计技术可以实现相同的效果，因此那些程序员不使用 break 或 continue。

> **软件工程观察 5.2**
> 在实现高质量软件工程和实现最佳软件性能之间存在张力。有时其中一个目标是以牺牲另一个目标为代价实现的。对于除最性能密集的情况以外的所有情况，请应用以下准则：首先，使你的代码简单且正确；然后，仅在必要时才使其快速和小巧。

## 5.9 逻辑运算符

if、if...else、while、do...while 和 for 语句都需要一个条件来确定如何继续程序的控制流。迄今为止，我们只学习了简单条件，例如 count <= 10、number != sentinelValue 和 total > 1000。简单条件是用关系运算符 >、<、>= 和 <= 以及相等运算符 == 和 != 表示的，每个表达式只测试一个条件。为了在决策过程中测试多个条件，我们在单独的语句或嵌套 if...else 语句中执行这些测试。有时，控制语句需要更复杂的条件来确定程序的控制流。

Java 的逻辑运算符使你能够将简单条件组合成更复杂的条件。逻辑运算符是 &&（条件 AND）、||（条件 OR）、&（布尔逻辑 AND）、|（布尔逻辑包含 OR）、^（布尔逻辑异或 OR）和 !（逻辑 NOT）。[注意：当 &、| 和 ^ 运算符应用于整型操作数时，它们也是按位运算符。我们将在在线附录 K 中讨论按位运算符。]

### 5.9.1 条件 AND (&&) 运算符

假设我们希望在程序的某个点确保在选择某条执行路径之前，两个条件都为真。在这种情况下，我们可以使用 &&（条件 AND）运算符，如下所示：

```java
if (gender == FEMALE && age >= 65) {
    ++seniorFemales;
}
```

该语句包含两个简单条件。条件 gender == FEMALE 将变量 gender 与常量 FEMALE 进行比较，以确定一个人是否为女性。该

