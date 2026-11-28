

### 不符合规范的代码示例

此不符合规范的代码示例使用断言来验证公共方法的参数。

```
public static int getAbsAdd(int x, int y) {
    assert x != Integer.MIN_VALUE;
    assert y != Integer.MIN_VALUE;
    int absX = Math.abs(x);
    int absY = Math.abs(y);
    assert (absX <= Integer.MAX_VALUE - absY);
    return absX + absY;
}
```

断言检查的条件是合理的。但是，当断言被禁用时，验证代码不会执行。

### 符合规范的解决方案

此符合规范的解决方案通过确保传递给 Math.abs() 的值排除 Integer.MIN_VALUE 并检查整数溢出来验证方法参数。

```
public static int getAbsAdd(int x, int y) {
    if (x == Integer.MIN_VALUE || y == Integer.MIN_VALUE) {
        throw new IllegalArgumentException();
    }
    int absX = Math.abs(x);
    int absY = Math.abs(y);
    if (absX > Integer.MAX_VALUE - absY) {
        throw new IllegalArgumentException();
    }
    return absX + absY;
}
```

或者，加法可以使用 long 类型执行，并将加法结果存储在 long 类型的局部变量中。这种替代实现需要检查以确保生成的 long 可以表示在 int 类型的范围内。后者检查失败将表明 int 版本的加法会发生溢出。

### 风险评估

未能验证方法参数可能导致计算不一致、运行时异常和控制流漏洞。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET01-J | 中等 | 可能的 | 中等 | P8 | L2 |

### 相关指南

MITRE CWE CWE-617. 可达断言

### 参考文献

[Daconta 2003] 第 7 项。我的断言并非多余
[ESA 2005] 规则 68。显式检查方法参数的有效性，如果无效则抛出适当的异常。不要为此目的使用 assert 语句
[JLS 2005] §14.10，assert 语句

## MET02-J. 不要使用已弃用或过时的类或方法

新代码中永远不要使用已弃用的字段、方法或类。Java SE 6 文档提供了已弃用 API 的完整列表 [API 2006]。Java 还提供 @deprecated 注释来指示特定字段、方法和类的弃用。例如，java.util.Date 的许多方法（如 Date.getYear()）已被明确弃用。规则 THI05-J 描述了使用已弃用的 Thread.stop() 方法可能导致的问题。

不应使用过时的字段、方法和类。Java 没有任何指示过时的注释；尽管如此，几个类和方法被文档化为过时。例如，java.util.Dictionary 类被标记为过时；新代码应改用 java.util.Map<K, V> [API 2006]。

最后，几个类和方法对其使用施加了特定限制。例如，抽象类 java.text.Format 的所有子类都是非线程安全的。这些类在多线程代码中必须避免。

### 过时的方法和类

以下方法和类不得使用：

| 类或方法 | 替换 | 规则 |
|---|---|---|
| java.lang.Character.isJavaLetter() | java.lang.Character.isJavaIdentifierStart() | |
| java.lang.Character.isJavaLetterOrDigit() | java.lang.Character.isJavaIdentifierPart() | |
| java.lang.Character.isSpace() | java.lang.Character.isWhitespace() | |
| java.lang.Class.newInstance() | java.lang.reflect.Constructor.newInstance() | ERR06-J |
| java.util.Date (many methods) | java.util.Calendar | |
| java.util.Dictionary | java.util.Map<K, V> | |
| java.util.Properties.save() | java.util.Properties.store() | |
| java.lang.Thread.run() | java.lang.Thread.start() | THI00-J |
| java.lang.Thread.stop() | java.lang.Thread.interrupt() | THI05-J |
| java.lang.ThreadGroup (many methods) | java.util.concurrent.Executor | THI01-J |

Java 虚拟机 (JVM) 分析器接口 (JVMPI) 和 JVM 调试接口 (JVMDI) 也已弃用，并已被 JVM 工具接口 (JVMTI) 取代。有关更多信息，请参见规则 ENV05-J。

### 风险评估

在程序代码中使用已弃用或过时的类或方法可能导致错误行为。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET02-J | 高 | 很可能的 | 中等 | P18 | L1 |

### 自动检测

检测已弃用方法的使用很简单。过时方法和非线程安全方法没有自动检测手段。

### 相关指南

- ISO/IEC TR 24772:2010 已弃用的语言特性 [MEM]
- MITRE CWE CWE-589. 调用非通用的 API

### 参考文献

- [API 2006] 已弃用的 API, Dictionary
- [SDN 2008] 错误数据库，错误 ID 4264153

## MET03-J. 执行安全检查的方法必须声明为 private 或 final

非 final 类中执行安全检查的成员方法可能会被恶意子类重写并省略检查而受到破坏。因此，此类方法必须声明为 private 或 final 以防止重写。

### 不符合规范的代码示例

此不符合规范的代码示例允许子类重写 readSensitiveFile() 方法并省略所需的安全检查。

```
public void readSensitiveFile() {
    try {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) { // Check for permission to read file
            sm.checkRead("/temp/tempFile");
        }
        // Access the file
    } catch (SecurityException se) {
        // Log exception
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案通过将 readSensitiveFile() 方法声明为 final 来防止其被重写。

```
public final void readSensitiveFile() {
    try {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) { // Check for permission to read file
            sm.checkRead("/temp/tempFile");
        }
        // Access the file
    } catch (SecurityException se) {
        // Log exception
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案通过将 readSensitiveFile() 方法声明为 private 来防止其被重写。

```
private void readSensitiveFile() {
    try {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) { // Check for permission to read file
            sm.checkRead("/temp/tempFile");
        }
        // Access the file
    } catch (SecurityException se) {
        // Log exception
    }
}
```

### 例外

MET03-EX0：声明为 final 的类免于此规则，因为它们的成员方法不能被重写。

### 风险评估

未能将类的方法声明为 private 或 final 为恶意子类提供了绕过方法中执行的安全检查的机会。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET03-J | 中等 | 可能的 | 中等 | P8 | L2 |

### 参考文献

[Ware 2008]

## MET04-J. 不要增加重写或隐藏方法的可访问性

增加重写或隐藏方法的可访问性允许恶意子类对受限方法提供比原本意图更广泛的访问。因此，程序只有在必要时才重写方法，并且应尽可能将方法声明为 final 以防止恶意子类化。当方法无法声明为 final 时，程序必须避免增加重写方法的可访问性。

重写或隐藏方法的访问修饰符必须提供至少与被重写或隐藏方法相同的访问权限（Java 语言规范，§8.4.8.3，“重写和隐藏的要求” [JLS 2005]）。允许的访问权限如下：

| 被重写/隐藏的方法修饰符 | 重写/隐藏的方法修饰符 |
| --- | --- |
| public | public |
| protected | protected 或 public |
| default | default 或 protected 或 public |
| private | 不可重写 |

### 不符合规范的代码示例

此不符合规范的代码示例演示了恶意子类 Sub 如何既重写其超类的 doLogic() 方法，又增加重写方法的可访问性。任何对 Sub 的使用都可以调用 doLogic() 方法，因为基类 Super 将其定义为 protected，从而允许类 Sub 通过将其自身版本的方法声明为 public 来增加 doLogic() 的可访问性。

```
class Super {
    protected void doLogic() {
        System.out.println("Super invoked");
    }
}

public class Sub extends Super {
    public void doLogic() {
        System.out.println("Sub invoked");
        // Do sensitive operations
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案将 doLogic() 方法声明为 final 以防止恶意重写。

```
class Super {
    protected final void doLogic() { // declare as final
        System.out.println("Super invoked");
        // Do sensitive operations
    }
}
```

