

### 风险评估

允许未经验证的用户输入被记录，可能导致日志条目被伪造、安全信息泄露，或以违反当地法律法规的方式存储敏感数据。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS03-J | 中等 | 可能 | 中等 | P8 | L2 |

### 相关准则

- ISO/IEC TR 24772:2010 注入 [RST]
- MITRE CWE CWE-144. 行分隔符中和不当
- CWE-150. 转义、元或控制序列中和不当

### 参考文献

- [API 2006]
- [OWASP 2008]
- [PCI DSS 标准]

## IDS04-J. 限制传递给 ZipInputStream 的文件大小

检查 java.util.zip.ZipInputStream 的输入，以防止导致过度消耗系统资源的情况。当资源使用量与导致资源使用的输入数据相比不成比例地大时，可能会发生拒绝服务攻击。zip 算法的特性允许存在 zip 炸弹，其中小文件（例如 ZIP、GIF 或 gzip 编码的 HTTP 内容）在解压缩时会因极端压缩而消耗过多资源。

zip 算法能够产生非常高的压缩比 [Mahmoud 2002]。图 2-1 显示了一个从 148MB 压缩到 590KB 的文件，压缩比超过 200 比 1。该文件由任意重复的数据组成：交替的 a 字符行和 b 字符行。使用针对压缩算法的输入数据，或使用更多输入数据（未针对性），或其他压缩方法，可以轻松获得更高的压缩比。

任何未压缩文件大小超过特定限制的 zip 文件条目都不得解压缩。实际限制取决于平台的功能。

此规则是更通用规则 MSC07-J 的特定实例。

![](img/b6259be037f5d5ecef45363bf3556257_78_0.png)

图 2-1. Zip 文件中具有非常大的压缩比。

### 不符合规范的代码示例

此不符合规范的代码未检查正在解压的文件的资源消耗。它允许操作运行至完成，或直到本地资源耗尽。

```
static final int BUFFER = 512;
// ...

// external data source: filename
BufferedOutputStream dest = null;
FileInputStream fis = new FileInputStream(filename);
ZipInputStream zis = new ZipInputStream(new BufferedInputStream(fis));
ZipEntry entry;
while ((entry = zis.getNextEntry()) != null) {
    System.out.println("Extracting: " + entry);
    int count;
    byte data[] = new byte[BUFFER];
    // write the files to the disk
    FileOutputStream fos = new FileOutputStream(entry.getName());
    dest = new BufferedOutputStream(fos, BUFFER);
    while ((count = zis.read(data, 0, BUFFER)) != -1) {
        dest.write(data, 0, count);
    }
    dest.flush();
    dest.close();
}
zis.close();
```

### 符合规范的解决方案

在此符合规范的解决方案中，while 循环内的代码在提取条目之前使用 ZipEntry.getSize() 方法查找 zip 存档中每个条目的未压缩文件大小。如果要提取的条目太大（在此示例中为 100MB），则抛出异常。

```
static final int TOOBIG = 0x6400000; // 100MB

// ...

// write the files to the disk, but only if file is not insanely big
if (entry.getSize() > TOOBIG) {
    throw new IllegalStateException("File to be unzipped is huge.");
}

if (entry.getSize() == -1) {
    throw new IllegalStateException(
        "File to be unzipped might be huge.");
}

FileOutputStream fos = new FileOutputStream(entry.getName());
dest = new BufferedOutputStream(fos, BUFFER);
while ((count = zis.read(data, 0, BUFFER)) != -1) {
    dest.write(data, 0, count);
}
```

### 风险评估

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS04-J | 低 | 可能 | 高 | P2 | L3 |

### 相关准则

MITRE CWE
CWE-409. 高度压缩数据（数据放大）处理不当

Java 编程语言安全编码指南，第 3.0 版
指南 2-5. 检查输入是否会导致过度资源消耗

### 参考文献

[Mahmoud 2002] 使用 Java API 压缩和解压缩数据

## IDS05-J. 对文件和路径名称使用 ASCII 子集

包含特定字符的文件和路径名称可能会带来麻烦，并可能导致意外行为，从而产生漏洞。在构建文件或路径名称时，以下字符和模式可能会有问题：

- 前导短划线：当程序以文件名作为参数调用时，前导短划线可能会导致问题，因为文件名的第一个字符或前几个字符可能被解释为选项开关。

- 控制字符，例如换行符、回车符和转义：文件名中的控制字符可能导致 shell 脚本和日志记录中出现意外结果。

- 空格：空格可能导致脚本出现问题，并且在未使用双引号将文件名括起来时也会出现问题。

- 无效的字符编码：字符编码可能使对文件和路径名称进行适当验证变得困难。（参见规则 IDS11-J。）

- 命名空间分隔字符：在文件或路径名称中包含命名空间分隔字符可能会导致意外且潜在不安全的行为。

- 命令解释器、脚本和解析器：某些字符在由命令解释器、shell 或解析器处理时具有特殊含义，因此应予以避免。

受 MS-DOS 影响，形式为 xxxxxxxx.xxx 的文件名（其中 x 表示字母数字字符）通常受到现代系统的支持。在某些平台上，文件名区分大小写；而在其他平台上，则不区分大小写。VU#439395 是 C 语言中因未妥善处理大小写敏感性问题而导致的漏洞示例 [VU#439395]。此规则是规则 IDS00-J 的特定实例。

### 不符合规范的代码示例

在以下不符合规范的代码示例中，不安全字符被用作文件名的一部分。

```
File f = new File("A\u0D8AB");
OutputStream out = new FileOutputStream(f);
```

平台可以自由定义不安全字符的自身映射。例如，在 Ubuntu Linux 发行版上测试时，此不符合规范的代码示例生成了以下文件名：

A?

### 符合规范的解决方案

使用仅包含先前描述的 ASCII 子集的描述性文件名。

```
File f = new File("name.ext");
OutputStream out = new FileOutputStream(F);
```

### 不符合规范的代码示例

此不符合规范的代码示例使用用户输入创建文件，而未对输入进行清理。

```
public static void main(String[] args) throws Exception {
    if (args.length < 1) {
        // handle error
    }
    File f = new File(args[0]);
    OutputStream out = new FileOutputStream(F);
    // ...
}
```

未对文件名进行检查以防止有问题的字符。如果攻击者知道此代码存在于用于创建或重命名文件（这些文件稍后将在脚本或某种自动化进程中使用）的程序中，则攻击者可以在输出文件名中选择特定字符，以便为恶意目的混淆后续进程。

### 符合规范的解决方案

在此符合规范的解决方案中，程序使用白名单拒绝不安全的文件名。

```
public static void main(String[] args) throws Exception {
    if (args.length < 1) {
        // handle error
    }
    String filename = args[0];
    Pattern pattern = Pattern.compile("[A-Za-z0-9%&+.,:=_-]");
    Matcher matcher = pattern.matcher(filename);
    if (matcher.find()) {
        // filename contains bad chars, handle error
    }
}
```

```
File f = new File(filename);
OutputStream out = new FileOutputStream(F);
}
```

所有来自不可信来源的文件名都必须进行清理，以确保它们仅包含安全字符。

### 风险评估

未仅使用安全的 ASCII 子集可能导致数据被误解。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS05-J | 中等 | 不太可能 | 中等 | P4 | L3 |

### 相关准则

- CERT C 安全编码标准 MSC09-C. 字符编码—为安全使用 ASCII 子集
- CERT C++ 安全编码标准 MSC09-CPP. 字符编码—为安全使用 ASCII 子集
- ISO/IEC TR 24772:2010 文件名和其他外部标识符的选择 [AJN]
- MITRE CWE CWE-116. 输出编码或转义不当

### 参考文献

- ISO/IEC 646:1991 信息交换用 ISO 7 位编码字符集
- [Kuhn 2006] UNIX/Linux 的 UTF-8 和 Unicode 常见问题解答
- [Wheeler 2003] 5.4，文件名
- [VU#439395]

## IDS06-J. 将用户输入排除在格式字符串之外

Java 格式字符串的解释比 C 等语言更严格 [Seacord 2005]。当任何转换参数未能匹配相应的格式说明符时，标准库实现会抛出适当的异常。这种方法减少了恶意利用的机会。尽管如此，恶意用户输入仍可利用格式字符串，并可能导致信息泄露或拒绝服务。因此，不应将来自不可信来源的字符串纳入格式字符串。

