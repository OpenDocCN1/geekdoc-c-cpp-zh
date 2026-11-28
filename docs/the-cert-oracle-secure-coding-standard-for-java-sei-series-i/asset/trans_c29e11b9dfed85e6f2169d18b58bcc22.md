

## 相关指南

MITRE CWE CWE-625. 宽松正则表达式

## 参考文献

- [教程 08] 正则表达式
- [CVE 05] CVE-2005-1949

## IDS09-J. 在未指定适当区域设置的情况下，不要在区域设置相关数据上使用区域设置相关方法

当在未指定区域设置的情况下，对区域设置相关数据使用区域设置相关方法时，可能会产生意外结果。编程语言标识符、协议键和 HTML 标记通常在特定区域设置中指定，通常是 Locale.ENGLISH。甚至可能通过更改默认区域设置来绕过输入过滤器，这可能会改变区域设置相关方法的行为。例如，当字符串转换为大写时，可能会被声明为有效；然而，在后续执行期间将字符串更改回小写可能会导致黑名单字符串。

任何在不可信数据上调用区域设置相关方法的程序都必须显式指定要与这些方法一起使用的区域设置。

### 不符合规范的代码示例

此不符合规范的代码示例使用区域设置相关的 String.toUpperCase() 方法将 HTML 标记转换为大写。虽然英语区域设置会将“title”转换为“TITLE”，但土耳其语区域设置会将“title”转换为“T?TLE”，其中“?”是字符上方带点的拉丁文大写字母“I” [API 2006]。

```
"title".toUpperCase();
```

### 符合规范的解决方案（显式区域设置）

此符合规范的解决方案显式将区域设置设置为英语，以避免意外结果。

```
"title".toUpperCase(Locale.ENGLISH);
```

此规则也适用于 String.equalsIgnoreCase() 方法。

### 符合规范的解决方案（默认区域设置）

此符合规范的解决方案在进行字符串操作之前将默认区域设置设置为英语。

```
Locale.setDefault(Locale.ENGLISH);
"title".toUpperCase();
```

### 风险评估

在使用区域设置相关方法处理区域设置相关数据时未能指定适当的区域设置，可能会导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS09-J | 中 | 可能 | 中 | P8 | L2 |

### 参考文献

[API 2006] 类 String

## IDS10-J. 不要在两个数据结构之间拆分字符

旧软件经常假设字符串中的每个字符占用 8 位（一个 Java 字节）。Java 语言假设字符串中的每个字符占用 16 位（一个 Java char）。不幸的是，Java byte 和 Java char 数据类型都无法表示所有可能的 Unicode 字符。许多字符串使用支持可变大小字符的编码（例如 UTF-8）进行存储或通信。

虽然 Java 字符串存储为字符数组，并可以表示为字节数组，但字符串中的单个字符可能由两个或多个连续的 byte 或 char 类型元素表示。拆分 char 或 byte 数组有拆分多字节字符的风险。

忽略补充字符、多字节字符或组合字符（修改其他字符的字符）的可能性，可能会允许攻击者绕过输入验证检查。因此，字符不得在两个数据结构之间拆分。

### 多字节字符

多字节编码用于需要多于一个字节来唯一标识每个组成字符的字符集。例如，日语编码 Shift-JIS（如下所示）支持多字节编码，其中最大字符长度为两个字节（一个前导字节和一个尾随字节）。

| 字节类型 | 范围 |
| :--- | :--- |
| 单字节 | 0x00 到 0x7F 和 0xA0 到 0xDF |
| 前导字节 | 0x81 到 0x9F 和 0xE0 到 0xFC |
| 尾随字节 | 0x40–0x7E 和 0x80–0xFC |

尾随字节范围与单字节和前导字节字符的范围重叠。当多字节字符跨越缓冲区边界分离时，其解释可能与未跨越缓冲区边界时不同；这种差异源于其组成字节的歧义性 [Phillips 2005]。

### 补充字符

根据 Java API [API 2006] 类 Character 文档（Unicode 字符表示）：

char 数据类型基于原始 Unicode 规范，该规范将字符定义为固定宽度 16 位实体。Unicode 标准此后已更改，以允许表示需要多于 16 位的字符。合法代码点的范围现在为 \u0000 到 \u10FFFF，称为 Unicode 标量值。

Java 2 平台在 char 数组以及 String 和 StringBuffer 类中使用 UTF-16 表示。在此表示中，补充字符表示为一对 char 值，第一个来自高代用项范围 (\uD800–\uDBFF)，第二个来自低代用项范围 (\uDC00–\uDFFF)。

int 值表示所有 Unicode 代码点，包括补充代码点。int 的低 21 位（最低有效位）用于表示 Unicode 代码点，高 11 位（最高有效位）必须为零。除非另有说明，关于补充字符和代用项 char 值的行为如下：

- 仅接受 char 值的方法不支持补充字符。它们将代用项范围中的 char 值视为未定义字符。例如，Character.isLetter('\uD840') 返回 false，即使此特定值后跟字符串中的任何低代用项值都将表示一个字母。
- 接受 int 值的方法支持所有 Unicode 字符，包括补充字符。例如，Character.isLetter(0x2F81A) 返回 true，因为代码点值表示一个字母（一个 CJK 表意文字）。

### 不符合规范的代码示例（读取）

此不符合规范的代码示例尝试从套接字读取最多 1024 字节并从此数据构建一个 String。它通过在 while 循环中读取字节来实现此操作，如规则 FIO10-J 所建议。如果它检测到套接字中有超过 1024 字节可用，它会抛出异常。这防止不可信输入可能耗尽程序的内存：

```
public final int MAX_SIZE = 1024;

public String readBytes(Socket socket) throws IOException {
    InputStream in = socket.getInputStream();
    byte[] data = new byte[MAX_SIZE+1];
    int offset = 0;
    int bytesRead = 0;
    String str = new String();
    while ((bytesRead = in.read(data, offset, data.length - offset))
            != -1) {
        offset += bytesRead;
        str += new String(data, offset, data.length - offset, "UTF-8");
        if (offset > data.length) {
            throw new IOException("Too much input");
        }
    }
    in.close();
    return str;
}
```

此代码未考虑多字节编码表示的字符与循环迭代之间边界的交互作用。如果在一次 read() 操作中从数据流读取的最后一个字节是多字节字符的前导字节，则尾随字节要到 while 循环的下一次迭代才会遇到。但是，多字节编码在循环内构建新 String 时得到解析。因此，多字节编码可能被错误地解释。

### 符合规范的解决方案（读取）

此符合规范的解决方案将字符串的创建推迟到所有数据都可用时。

```
public final int MAX_SIZE = 1024;
public String readBytes(Socket socket) throws IOException {
InputStream in = socket.getInputStream();
byte[] data = new byte[MAX_SIZE+1];
int offset = 0;
int bytesRead = 0;
while ((bytesRead = in.read(data, offset, data.length - offset))
!= -1) {
offset += bytesRead;
if (offset > data.length) {
throw new IOException("Too much input");
}
}
String str = new String(data, "UTF-8");
in.close();
return str;
}
```

此代码通过将结果字符串的构建推迟到数据完全读取后，避免了跨缓冲区拆分多字节编码字符。

### 符合规范的解决方案（Reader）

此符合规范的解决方案使用 Reader 而不是 InputStream。Reader 类会即时将字节转换为字符，因此避免了拆分多字节字符的风险。如果套接字提供的字符数超过 1024 个（而不是 1024 个字节），此例程将中止。

```
public final int MAX_SIZE = 1024;
public String readBytes(Socket socket) throws IOException {
InputStream in = socket.getInputStream();
Reader r = new InputStreamReader(in, "UTF-8");
char[] data = new char[MAX_SIZE+1];
int offset = 0;
int charsRead = 0;
String str = new String(data);
```

