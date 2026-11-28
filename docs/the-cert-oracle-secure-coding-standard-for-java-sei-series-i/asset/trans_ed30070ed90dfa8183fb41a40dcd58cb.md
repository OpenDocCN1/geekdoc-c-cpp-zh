

由于这种无序属性通常出乎意料，不得直接与 NaN 进行比较。当程序员编写比较浮点值而不考虑 NaN 语义的代码时，可能会出现问题。例如，未能考虑输入可能为 NaN 值的输入验证检查可能会产生意外结果。有关更多信息，请参见规则 NUM08-J。

### Noncompliant Code Example

这个非合规代码示例尝试直接与 NaN 进行比较。根据 NaN 的语义，与 NaN 的所有比较都会返回 false（!= 运算符除外，它返回 true）。因此，此比较始终返回 false，"result is NaN" 消息永远不会被打印。

```java
public class NaNComparison {
    public static void main(String[] args) {
        double x = 0.0;
        double result = Math.cos(1/x); // returns NaN if input is infinity
        if (result == Double.NaN) { // comparison is always false!
            System.out.println("result is NaN");
        }
    }
}
```

### Compliant Solution

这个合规解决方案使用 Double.isNaN() 方法来检查表达式是否对应于 NaN 值。

```java
public class NaNComparison {
    public static void main(String[] args) {
        double x = 0.0;
        double result = Math.cos(1/x); // returns NaN when input is infinity
        if (Double.isNaN(result)) {
            System.out.println("result is NaN");
        }
    }
}
```

### Risk Assessment

与 NaN 值的比较可能导致意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM07-J | 低 | 可能 | 中等 | P4 | L3 |

### Automated Detection

浮点比较运算符的自动化检测非常直接。对无序结果的可能性是否已被正确处理进行可靠判断在一般情况下是不可行的。启发式检查可能很有用。

### Bibliography

- [FindBugs 2008] FE: 测试 NaN 相等性注定失败
- [JLS 2005] §4.2.3，浮点类型、格式和值

## NUM08-J. 检查浮点输入中的异常值

浮点数可以采用三个异常值：无穷大、负无穷大和 NaN（非数字）。这些值是由异常或其他无法解析的浮点运算产生的，例如除以零。这些异常值也可以通过 Double.valueOf(String s) 等方法直接从用户输入中获得。未能检测和处理此类异常值可能导致行为不一致。

方法 Double.valueOf(String s) 可以根据其规范返回 NaN 或无限双精度数。程序必须确保所有浮点输入（尤其是从用户处获得的输入）都不包含意外的异常值。可使用方法 Double.isNaN(double d) 和 Double.isInfinite(double d) 为此目的。

NaN 值尤其成问题，因为它们是无序的。也就是说，表达式 NaN == NaN 始终返回假。有关更多信息，请参见规则 NUM07-J。

### Noncompliant Code Example

这个非合规代码示例在未验证的情况下接受用户数据。

```java
double currentBalance; // User's cash balance
void doDeposit(String userInput) {
  double val;
  try {
    val = Double.valueOf(userInput);
  } catch (NumberFormatException e) {
    // Handle input format error
  }
  if (val >= Double.MAX_VALUE - currentBalance) {
      // Handle range error
  }
  currentBalance += val;
}
```

当为 val 输入异常值并随后在计算或作为控制值使用时，此代码将产生意外结果。例如，用户可以在命令行上输入字符串 infinity 或 NaN，这些字符串将由 Double.valueOf(String s) 解析为无穷大或 NaN 的浮点表示。使用这些值的所有后续计算都将无效，可能导致运行时异常或启用拒绝服务攻击。

在这个非合规代码示例中，为 val 输入 NaN 会导致 currentBalance 被设置为 NaN，从而损坏其值。如果此值用于其他表达式，则每个结果值也都将变为 NaN，可能损坏重要数据。

### Compliant Solution

这个合规解决方案在使用前验证浮点输入。对该值进行测试，以确保它既不是无穷大、负无穷大，也不是 NaN。

```java
double currentBalance; // User's cash balance

void doDeposit(String s){
    double val;
    try {
        val = Double.valueOf(userInput);
    } catch (NumberFormatException e) {
        // Handle number format error
    }
    if (Double.isInfinite(val)){
        // Handle infinity error
    }
    if (Double.isNaN(val)) {
        // Handle NaN error
    }
    if (val >= Double.MAX_VALUE - currentBalance) {
        // Handle range error
    }
    currentBalance += val;
}
```

### Exceptions

NUM08-EX0：偶尔，NaN、无穷大或负无穷大可能作为程序的预期输入是可接受的。在这种情况下，可能不需要显式检查。但是，此类程序必须准备好优雅地处理这些异常值，并应防止将异常值传播到未能处理异常值的其他代码。在正常操作期间允许输入异常值的选择应明确记录。

### Risk Assessment

对浮点输入进行不正确或缺失的验证可能导致计算错误和意外结果，可能导致程序行为不一致和拒绝服务。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM08-J | 低 | 可能 | 中等 | P4 | L3 |

### Automated Detection

在一般情况下，自动化检测是不可行的。有可能开发一种类似污点的分析来检测许多有趣的案例。

### Related Guidelines

- CERT C 安全编码标准 FLP04-C。检查浮点输入中的异常值
- CERT C++ 安全编码标准 FLP04-CPP。检查浮点输入中的异常值

### Bibliography

- [IEEE 754]
- [IEEE 1003.1, 2004]

## NUM09-J. 不要将浮点变量用作循环计数器

不得将浮点变量用作循环计数器。有限精度的 IEEE 754 浮点类型无法表示

- 所有简单分数的精确值。
- 所有小数的精确值，即使这些小数可以用少量数字表示。
- 大值的所有数字，这意味着递增大浮点值可能在可用精度内不会改变该值。

### Noncompliant Code Example

这个非合规代码示例将浮点变量用作循环计数器。小数 0.1 无法精确表示为 `float`，甚至无法精确表示为 `double`。

```java
for (float x = 0.1f; x <= 1.0f; x += 0.1f) {
    System.out.println(x);
}
```

因为 0.1f 被舍入到 `float` 类型值集中可表示的最近值，所以每次迭代添加到 `x` 的实际量略大于 0.1。因此，循环仅执行九次，通常无法产生预期输出。

### Compliant Solution

这个合规解决方案使用整数循环计数器，从中派生所需的浮点值。

```java
for (int count = 1; count <= 10; count += 1) {
    float x = count/10.0f;
    System.out.println(x);
}
```

### Noncompliant Code Example

这个非合规代码示例使用浮点循环计数器，其递增量通常太小，无法在给定精度下更改其值。

```java
for (float x = 10000001.0f; x <= 10000010.0f; x += 1.0f) {
    /* ... */
}
```

代码在执行时会无限循环。

### Compliant Solution

这个合规解决方案使用整数循环计数器，从中派生浮点值。此外，它使用 `double` 以确保可用精度足以表示所需值。该解决方案还在 FP-strict 模式下运行，以保证其结果的可移植性。有关更多信息，请参见 NUM06-J。

