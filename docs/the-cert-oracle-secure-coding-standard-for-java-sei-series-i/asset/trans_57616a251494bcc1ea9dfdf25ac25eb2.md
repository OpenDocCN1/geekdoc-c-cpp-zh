

### 非合规代码示例

此非合规代码示例 [Hornig 2007] 尝试以指定编码将字符串追加到文本文件中。这是错误的，因为 String 可能包含无法表示的字符。

```java
// Corrupts data on errors
public static void toFile_bad(String charset, String filename,
String string) throws IOException {
FileOutputStream stream = new FileOutputStream(filename, true);
OutputStreamWriter writer = new OutputStreamWriter(stream, charset);
writer.write(string, 0, string.length());
writer.close();
}
```

### 合规解决方案

此合规解决方案 [Hornig 2007] 使用 CharsetEncoder 类来执行所需功能。

```java
public static void toFile_good(String filename, String string,
String charset) throws IOException {
Charset cs = Charset.forName(charset);
CharsetEncoder coder = cs.newEncoder();
FileOutputStream stream = new FileOutputStream(filename, true);
OutputStreamWriter writer = new OutputStreamWriter(stream, coder);
writer.write(string, 0, string.length());
writer.close();
}
```

使用 FileInputStream 和 InputStreamReader 对象从文件中读回数据。InputStreamReader 接受一个可选的 CharsetDecoder 参数，该参数必须与之前用于写入文件的参数相同。

### 风险评估

使用非标准方法执行字符集相关转换可能导致数据丢失。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS12-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-838. 输出上下文的编码不当 CWE-116. 输出的编码或转义不当

### 参考文献

[API 2006] 类 String [Hornig 2007] 全球问题领域：字符编码

## IDS13-J. 文件或网络 I/O 两端使用兼容编码

每个 Java 平台都有一个默认字符编码。可用编码列在 Supported Encodings 文档 [Encodings 2006] 中。字符与字节序列之间的转换需要字符编码来指定转换的详细信息。如果没有显式指定编码，此类转换将使用系统默认编码。当字符转换为要作为输出发送的字节数组、跨某个通信通道传输、输入并转换回字符时，对话双方必须使用兼容编码。字符编码不一致可能导致数据损坏。

根据 Java API [API 2006] 中的 String 类：

> > 新 String 的长度是字符集的函数，因此可能不等于字节数组的长度。当给定字节在给定字符集中无效时，此构造函数的行为未指定。

预期为有效字符串的二进制数据可通过异常 FIO11-EX0 读取并转换为字符串。

### 非合规代码示例

此非合规代码示例读取字节数组，并使用平台的默认字符编码将其转换为 String。当默认编码与用于生成字节数组的编码不同时，生成的 String 很可能不正确。当部分输入在默认编码中没有有效的字符表示时，可能会发生未定义行为。

```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("SomeFile");
    DataInputStream dis = new DataInputStream(fis);
    byte[] data = new byte[1024];
    dis.readFully(data);
    String result = new String(data);
} catch (IOException x) {
    // handle error
} finally {
    if (fis != null) {
        try {
            fis.close();
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

### 合规解决方案

此合规解决方案在 String 构造函数的第二个参数中显式指定了预期的字符编码。

```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("SomeFile");
    DataInputStream dis = new DataInputStream(fis);
    byte[] data = new byte[1024];
    dis.readFully(data);
    String result = new String(data, encoding); // for example, "UTF-16LE"
} catch (IOException x) {
    // handle error
} finally {
    if (fis != null) {
        try {
            fis.close();
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

### 异常

IDS13-EX0: 当数据由使用相同平台和默认字符编码的 Java 应用程序生成，并通过安全通信通道传输时，接收端可以省略显式字符编码（有关详细信息，请参见 MSC00-J）。

### 风险评估

在执行文件或网络 I/O 时未指定字符编码可能导致数据损坏。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS13-J | 低 | 不太可能 | 中等 | P2 | L3 |

自动检测 对此漏洞进行可靠的自动检测不可行。

### 参考文献

[Encodings 2006]

本页故意留空

## 声明和初始化 (DCL)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| DCL00-J. 防止类初始化循环 | 75 |
| DCL01-J. 不要重用 Java 标准库中的公共标识符 | 79 |
| DCL02-J. 将所有增强 for 语句的循环变量声明为 final | 81 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL00-J | 低 | 不太可能 | 中等 | P2 | L3 |
| DCL01-J | 低 | 不太可能 | 中等 | P2 | L3 |
| DCL02-J | 低 | 不太可能 | 低 | P3 | L3 |

### DCL00-J. 防止类初始化循环

根据 Java 语言规范 (JLS) §12.4，“类和接口的初始化” [JLS 2005]：

类的初始化包括执行其静态初始化器以及类中声明的静态字段（类变量）的初始化器。

换句话说，静态字段的存在会触发类的初始化。但是，静态字段也可能依赖于另一个类的静态初始化，从而可能创建初始化循环。JLS 还在 8.8.3.2，“类变量的初始化器” [JLS 2005] 中指出：

在运行时，首先初始化为 final 且使用编译时常量值初始化的静态变量。

此说法可能具有误导性，因为它不适用于使用在后续阶段初始化的静态 final 字段值的实例。将字段声明为 static final 不足以保证其在被读取之前已完全初始化。

一般而言，程序应该（在安全敏感的程序中必须）消除所有类初始化循环。

### 非合规代码示例（类内循环）

此非合规代码示例包含一个类内初始化循环。

```java
public class Cycle {
private final int balance;
private static final Cycle c = new Cycle();
// Random deposit
private static final int deposit = (int) (Math.random() * 100);

public Cycle() {
balance = deposit - 10; // Subtract processing fee
}

public static void main(String[] args) {
System.out.println("The account balance is: " + c.balance);
}
}
```

Cycle 类声明了一个私有静态 final 类变量，该变量初始化为 Cycle 类的新实例。静态初始化器保证在首次使用静态类成员或首次调用构造函数之前被调用一次。

程序员的意图是通过从存入的金额中减去处理费来计算账户余额。但是，c 类变量的初始化发生在 deposit 字段初始化之前，因为它在词汇上出现在 deposit 字段初始化之前。因此，构造函数看到的 deposit 值，

