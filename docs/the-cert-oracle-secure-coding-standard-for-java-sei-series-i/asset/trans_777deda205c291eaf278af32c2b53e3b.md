

## 非合规代码示例（通用异常）

带有参数化异常声明的泛型类型的未检查强制转换也可能导致意外的受检异常。除非警告被抑制，否则编译器会诊断所有此类强制转换。

```java
interface Thr<EXC extends Exception> {
    void fn() throws EXC;
}

public class UndeclaredGen {
    static void undeclaredThrow() throws RuntimeException {
        @SuppressWarnings("unchecked") // Suppresses warnings
        Thr<RuntimeException> thr = (Thr<RuntimeException>)(Thr)
            new Thr<IOException>() {
                public void fn() throws IOException {
                    throw new IOException();
                }
            };
        thr.fn();
    }

    public static void main(String[] args) {
        undeclaredThrow();
    }
}
```

## 非合规代码示例（Thread.stop(Throwable)）

根据 Java API [API 2006]，类 Thread：

[Thread.stop()] 可用于生成其目标线程无法处理的异常（包括线程在没有此方法的情况下不可能抛出的受检异常）。例如，以下方法在行为上与 Java 的 throw 操作相同，但绕过了编译器试图保证调用方法已声明其可能抛出的所有受检异常的尝试：

```java
static void sneakyThrow(Throwable t) {
    Thread.currentThread().stop(t);
}
```

请注意，Thread.stop() 的两个版本都已弃用，因此此代码也违反了规则 MET02-J。

## 非合规代码示例（字节码操纵）

还可以反汇编一个类，删除任何声明的受检异常，然后重新组装该类，以便在使用该类时在运行时抛出受检异常 [Roubtsov 2003a]。针对声明受检异常的类进行编译并在运行时提供缺少该声明的类，也可能导致未声明的受检异常。通过精心构造的 sun.corba.Bridge 类使用也可能产生未声明的受检异常。所有这些做法都违反了此规则。

## 风险评估

未能记录未声明的受检异常可能导致调用者无法处理的受检异常，从而违反安全属性。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR06-J | 低 | 不太可能 | 高 | P1 | L3 |

## 相关指南

- MITRE CWE CWE-703. 对异常条件的不当检查或处理 CWE-248. 未捕获的异常

## 参考文献

- [Bloch 2008] 项目 2. 面对许多构造函数参数时考虑使用构建器
- [Goetz 2004b]
- [JLS 2005] 第 11 章，异常
- [Roubtsov 2003a]
- [Schwarz 2004]
- [Venners 2003] 受检异常的可扩展性

## ERR07-J. 不要抛出 RuntimeException、Exception 或 Throwable

方法不得抛出 RuntimeException、Exception 或 Throwable。处理这些异常需要捕获 RuntimeException，而规则 ERR08-J 禁止这样做。此外，抛出 RuntimeException 可能导致微妙的错误；例如，调用者无法检查异常以确定抛出原因，因此无法尝试恢复。

方法可以抛出从 Exception 或 RuntimeException 派生的特定异常。请注意，为单个 throw 语句专门构建异常类是允许的。

## 非合规代码示例

此非合规代码示例中的 isCapitalized() 方法接受一个字符串，当字符串由大写字母后跟小写字母组成时返回 true。当传入 null 字符串参数时，该方法还会抛出 RuntimeException。

```java
boolean isCapitalized(String s) {
if (s == null) {
throw new RuntimeException("Null String");
}
if (s.equals("")) {
return true;
}
String first = s.substring(0, 1);
String rest = s.substring(1);
return (first.equals(first.toUpperCase()) &&
rest.equals(rest.toLowerCase()));
}
```

调用方法也必须违反规则 ERR08-J 才能确定是否抛出了 RuntimeException。

## 合规解决方案

此合规解决方案抛出 NullPointerException 以表示特定的异常条件。

```java
boolean isCapitalized(String s) {
if (s == null) {
throw new NullPointerException();
}
if (s.equals("")) {
return true;
}
String first = s.substring(0, 1);
String rest = s.substring(1);
return (first.equals(first.toUpperCase()) &&
rest.equals(rest.toLowerCase()));
}
```

请注意，null 检查是多余的；如果将其删除，随后对 s.equals("") 的调用在 s 为 null 时会抛出 NullPointerException。但是，null 检查明确指示了程序员的意图。更复杂的代码可能需要显式测试不变量和适当的 throw 语句。

## 非合规代码示例

此非合规代码示例在 doSomething() 方法声明的 throws 子句中指定了 Exception 类。

```java
private void doSomething() throws Exception {
//...
}
```

## 合规解决方案

此合规解决方案在 doSomething() 方法声明的 throws 子句中声明了一个更具体的异常类。

```java
private void doSomething() throws IOException {
//...
}
```

## 例外

ERR07-J-EX0：为符合安全策略而清理异常的类被允许将特定异常转换为更通用的异常。这种转换在某些情况下可能导致抛出 RuntimeException、Exception 或 Throwable，具体取决于安全策略的要求。

## 风险评估

抛出 RuntimeException、Exception 或 Throwable 阻止类捕获预期异常而不同时捕获其他非预期异常。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR07-J | 低 | 可能 | 中等 | P6 | L2 |

## 相关指南

- MITRE CWE CWE-397. 通用异常的 throws 声明

## 参考文献

- [Goetz 2004b]
- [Tutorials 2008] 未检查异常——争议

## ERR08-J. 不要捕获 NullPointerException 或其任何祖先

程序不得捕获 java.lang.NullPointerException。运行时抛出的 NullPointerException 异常表明存在必须在应用程序代码中修复的底层空指针解引用（有关更多信息，请参见规则 EXP01-J）。通过捕获 NullPointerException 而不是修复底层问题来处理底层空指针解引用，出于多种原因是不合适的。首先，捕获 NullPointerException 相比仅添加必要的 null 检查会增加显著更多的性能开销 [Bloch 2008]。其次，当 try 块中的多个表达式都可能抛出 NullPointerException 时，很难或不可能确定哪个表达式对异常负责，因为 NullPointerException 块会处理 try 块中任何位置抛出的任何 NullPointerException。第三，抛出 NullPointerException 后，程序很少仍处于预期且可用的状态。在先捕获并记录（或更糟的是，抑制）异常后尝试继续执行很少成功。

同样，程序不得捕获 RuntimeException、Exception 或 Throwable。几乎没有任何方法能够处理所有可能的运行时异常。当方法捕获 RuntimeException 时，它可能会收到设计者未预料的异常，包括 NullPointerException 和 ArrayIndexOutOfBoundsException。许多 catch 子句只是记录或忽略封装的异常条件并尝试恢复正常执行；这种做法通常违反规则 ERR00-J。运行时异常通常表明程序中应由开发者修复的错误，并且经常导致控制流漏洞。

## 非合规代码示例（NullPointerException）

此非合规代码示例定义了一个 isName() 方法，该方法接受一个 String 参数，如果给定字符串是有效名称则返回 true。有效名称定义为由一个或多个空格分隔的两个大写单词。该方法不检查给定字符串是否为 null，而是捕获 NullPointerException 并返回 false。

