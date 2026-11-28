

合规解决方案必须确保诸如 `java.security.AccessControlException` 和 `java.lang.SecurityException` 之类的安全异常继续被适当地记录和清理。有关更多信息，请参见规则 ERR02-J。规则 ERR00-J 中的 MyExceptionReporter 类演示了这种记录和清理的可接受方法。

为了可扩展性，应将 switch 语句替换为从整数到有效文件名的某种映射，或者至少是表示有效文件的枚举类型。

### 风险评估

除非小心限制信息披露，否则异常可能会无意中泄露敏感信息。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR01-J | 中等 | 可能 | 高 | P4 | L3 |

### 相关漏洞

CVE-2009-2897 描述了 SpringSource Hyperic HQ 几个版本中的多个跨站点脚本（XSS）漏洞。这些漏洞允许远程攻击者通过数值参数的无效值注入任意 Web 脚本或 HTML。它们通过输入几个无效数值参数到 Web 界面而导致的未捕获 `java.lang.NumberFormatException` 异常来演示。

### 相关准则

- C++ 安全编码标准：ERR12-CPP。不允许异常传输敏感信息
- MITRE CWE：CWE-209。通过错误消息泄露信息
- MITRE CWE：CWE-600。Servlet 中的未捕获异常
- MITRE CWE：CWE-497。将系统数据暴露给未授权的控制域

### 参考文献

- [Gong 2003] 9.1，安全异常

## ERR02-J. 防止记录数据时发生异常

在记录进行过程中抛出的异常可能会阻止成功记录，除非采取特别注意。未能考虑记录过程中的异常可能会导致安全漏洞，例如允许攻击者通过阻止关键安全异常被记录来隐藏它们。因此，程序必须确保即使在记录过程中抛出异常，数据记录也能继续正确运行。

### 不合规代码示例

此不合规代码示例将关键安全异常写入标准错误流。

```
try {
    // ...
} catch (SecurityException se) {
    System.err.println(se);
    // Recover from exception
}
```

将此类异常写入标准错误流对于记录目的来说是不够的。首先，标准错误流可能已耗尽或关闭，从而阻止记录后续异常。其次，标准错误流的信任级别可能不足以记录某些安全关键异常或错误，而不会泄露敏感信息。如果在写入安全异常时发生 I/O 错误，catch 块将抛出 IOException，关键安全异常将丢失。最后，攻击者可能伪装异常，使其与其他几个无害的异常一起发生。

同样，使用 Console.printf()、System.out.print*() 或 Throwable.printStackTrace() 输出安全异常也构成对本规则的违反。

### 合规解决方案

此合规解决方案使用 java.util.logging.Logger，即 JDK 1.4 及更高版本提供的默认日志记录 API。使用其他合规日志记录机制（例如 log4j）也是允许的。

```
try {
    // ...
} catch (SecurityException se) {
    logger.log(Level.SEVERE, se);
    // Recover from exception
}
```

通常，整个程序只需要一个记录器。

### 风险评估

数据记录期间抛出的异常可能导致数据丢失并可能隐藏安全问题。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR02-J | 中等 | 很可能 | 高 | P6 | L2 |

### 相关漏洞

HARMONY-5981 描述了 Java HARMONY 实现中的一个漏洞。在此实现中，FileHandler 类可以接收日志消息，但如果一个线程关闭关联文件，第二个线程在尝试记录消息时会抛出异常。

2. https://issues.apache.org/jira/browse/HARMONY-5981

### 参考文献

- [API 2006] 类 Logger
- [JLS 2005] 第 11 章，异常
- [Ware 2008]

## ERR03-J. 方法失败时恢复先前对象状态

一般来说，对象应该——安全关键对象必须——在出现异常情况时保持一致状态。维护对象一致性的常见技术包括

- 输入验证（例如，对方法参数）
- 重新排序逻辑，以便可能导致异常情况的代码在对象被修改之前执行
- 在发生故障时使用回滚
- 对对象的临时副本执行所需操作，并且仅在成功完成后才将更改提交到原始对象
- 完全避免修改对象的需要

### 不合规代码示例

此不合规代码示例显示了一个 Dimensions 类，该类包含三个内部属性，即矩形盒子的长度、宽度和高度。getVolumePackage() 方法旨在返回在考虑包装材料后容纳盒子所需的总体积，包装材料会在每个边的尺寸上增加 2 个单位。输入验证期间会拒绝盒子尺寸（不包括包装材料）的非正值。任何尺寸都不能大于 10。另外，对象的重量作为参数传入，且不能超过 20 个单位。

考虑重量超过 20 个单位的情况。这会导致 IllegalArgumentException，由自定义错误报告程序拦截。虽然在没有此异常的情况下逻辑会恢复对象的原始状态，但回滚代码在发生异常时无法执行。因此，后续对 getVolumePackage() 的调用会产生错误结果。

```
class Dimensions {
private int length;
private int width;
private int height;
static public final int PADDING = 2;
static public final int MAX_DIMENSION = 10;

public Dimensions(int length, int width, int height) {
this.length = length;
this.width = width;
this.height = height;
}

protected int getVolumePackage(int weight) {
length += PADDING;
width += PADDING;
height += PADDING;

try {
if (length <= PADDING || width <= PADDING || height <= PADDING || length > MAX_DIMENSION + PADDING
|| width > MAX_DIMENSION + PADDING || height > MAX_DIMENSION + PADDING || weight <= 0 ||
weight > 20) {
throw new IllegalArgumentException();
}
// 12 * 12 * 12 = 1728
int volume = length * width * height;
// Revert
length -= PADDING; width -= PADDING; height -= PADDING;
return volume;
} catch (Throwable t) {
MyExceptionReporter mer = new MyExceptionReporter();
mer.report(t); // Sanitize
return -1; // Non-positive error code
}
}
}
```

```
public static void main(String[] args) {
    Dimensions d = new Dimensions(10, 10, 10);
    // Prints -1 (error)
    System.out.println(d.getVolumePackage(21));
    // Prints 2744 instead of 1728
    System.out.println(d.getVolumePackage(19));
}
```

异常 ERR00-EX0 允许此 catch 子句，因为它充当一般过滤器，将异常传递给 MyExceptionReporter 类，该类专门用于安全地报告异常，如规则 ERR00-J 所建议。虽然此代码仅抛出 IllegalArgumentException，但 catch 子句足够通用，可以处理任何异常，以防 try 块被修改为抛出其他异常。

### 合规解决方案（回滚）

此合规解决方案用在发生异常时恢复先前对象状态的代码替换了 getVolumePackage() 方法中的 catch 块。

```
// ...
} catch (Throwable t) {
    MyExceptionReporter mer = new MyExceptionReporter();
    // Sanitize
    mer.report(t);
    // Revert
    length -= PADDING; width -= PADDING; height -= PADDING;
    return -1;
}
```

### 合规解决方案（Finally 子句）

此合规解决方案使用 finally 子句执行回滚，保证无论是否发生错误都会执行回滚。

```
protected int getVolumePackage(int weight) {
    length += PADDING;
    width += PADDING;
    height += PADDING;
    try {
        if (length <= PADDING || width <= PADDING || height <= PADDING ||
            length > MAX_DIMENSION + PADDING ||
```

