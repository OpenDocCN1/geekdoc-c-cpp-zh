

String absPath = f.getAbsolutePath();
if (!isInSecureDir(Paths.get(absPath))) {
    throw new IllegalArgumentException();
}
if (!validate(absPath)) { // Validation
    throw new IllegalArgumentException();
}
}

该应用程序旨在限制用户操作其主目录之外的文件。`validate()` 方法试图确保路径名位于此目录内，但可以轻易被绕过。例如，用户可以在其主目录中创建一个指向主目录之外的目录或文件的链接。该链接的路径名可能看起来对 `validate()` 方法位于其主目录内并因而通过验证，但实际操作将在链接的最终目标上执行，该目标位于预期目录之外。

请注意，`File.getAbsolutePath()` 不会在 Windows 和 Macintosh 平台上解析符号链接、别名和快捷方式。尽管如此，Java 语言规范（JLS）并不保证此行为在 *所有* 平台上都存在，或将在未来实现中继续存在。

## 合规解决方案（getCanonicalPath()）

此合规解决方案使用在 Java 2 中引入的 `getCanonicalPath()` 方法，因为它能够跨所有平台一致地解析所有别名、快捷方式和符号链接。特殊文件名（如点点（..））也会被移除，以便在执行验证之前将输入减少为规范形式。当存在 `validate()` 方法时，攻击者无法使用 `../` 序列跳出指定目录。

```
public static void main(String[] args) throws IOException {
    File f = new File(System.getProperty("user.home") +
            System.getProperty("file.separator") + args[0]);
    String canonicalPath = f.getCanonicalPath();
    if (!isInSecureDir(Paths.get(canonicalPath))) {
        throw new IllegalArgumentException();
    }
    if (!validate(canonicalPath)) { // Validation
        throw new IllegalArgumentException();
    }
}
```

getCanonicalPath() 方法在用于小应用程序时会抛出安全异常，因为它会泄露关于主机机器的过多信息。getCanonicalFile() 方法的行为类似于 getCanonicalPath()，但返回一个新的 File 对象而不是 String。

## 合规解决方案（安全管理器）

处理此问题的一种全面方法是授予应用程序仅在预期目录中存在的文件上的操作权限——本示例中为用户的主目录。此合规解决方案在其安全策略文件中指定程序的绝对路径，并授予目标为 ${user.home}/* 且操作为 read 和 write 的 java.io.FilePermission。

```
grant codeBase "file:/home/programpath/" {
    permission java.io.FilePermission "${user.home}/*", "read, write";
};
```

此解决方案要求用户的主目录是规则 FIO00-J 中描述的安全目录。

## 不合规代码示例

此不合规代码示例允许用户指定要操作的文件名的绝对路径。用户可以通过输入包含 ../ 序列的参数来指定预期目录（本示例中为 /img）之外的文件，从而违反程序的预期安全策略。

```
FileOutputStream fis =
    new FileOutputStream(new File("/img/" + args[0]));
// ...
```

## 不合规代码示例

此不合规代码示例试图通过使用 File.getCanonicalPath() 方法来缓解该问题，该方法会完全解析参数并构建规范化路径。例如，路径 /img/../etc/passwd 会解析为 /etc/passwd。仅进行规范化而不进行验证是不够的，因为攻击者可以指定预期目录之外的文件。

```
File f = new File("/img/" + args[0]);
String canonicalPath = f.getCanonicalPath();
FileOutputStream fis = new FileOutputStream(f);
// ...
```

## 合规解决方案

此合规解决方案从不可信的用户输入中获取文件名，对其进行规范化，然后针对一系列良性路径名进行验证。它仅在验证成功时才对指定文件进行操作；也就是说，仅当文件是 /img/java 中的两个有效文件 file1.txt 或 file2.txt 之一时才操作。

```java
File f = new File("/img/" + args[0]);
String canonicalPath = f.getCanonicalPath();
if (!canonicalPath.equals("/img/java/file1.txt") &&
    !canonicalPath.equals("/img/java/file2.txt")) {
  // Invalid file; handle error
}
FileInputStream fis = new FileInputStream(f);
```

/img/java 目录必须是安全的，以消除任何竞争条件。

## 合规解决方案（安全管理器）

此合规解决方案授予应用程序仅读取预期文件或目录的权限。例如，通过在安全策略文件中指定程序的绝对路径，并将文件或目录的规范化绝对路径作为目标名称、操作设置为 read 来授予 java.io.FilePermission 的读取权限。

```
// All files in /img/java can be read
grant codeBase "file:/home/programpath/" {
  permission java.io.FilePermission "/img/java", "read";
};
```

## 风险评估

在未先对来自不可信来源的路径名进行规范化并随后验证的情况下使用它们，可能导致目录遍历和路径等效漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS02-J | 中等 | 不太可能 | 中等 | P4 | L3 |

## 相关漏洞

CVE-2005-0789 描述了 LimeWire 3.9.6 至 4.6.0 中的一个目录遍历漏洞，允许远程攻击者通过磁链请求中的 ..（点点）读取任意文件。

CVE-2008-5518 描述了 Apache Geronimo 应用服务器 2.1 至 2.1.3 版本在 Windows 上的 Web 管理控制台中存在多个目录遍历漏洞，允许远程攻击者将文件上传到任意目录。

## 相关指南

| 标准 | 描述 |
|---|---|
| CERT C 安全编码标准 | FIO02-C. 对源自不可信来源的路径名进行规范化 |
| CERT C++ 安全编码标准 | FIO02-CPP. 对源自不可信来源的路径名进行规范化 |
| ISO/IEC TR 24772:2010 | 路径遍历 [EWR] |
| MITRE CWE | CWE-171. 清洗、规范化和比较错误 CWE-647. 对授权决策使用非规范 URL 路径 |

## 参考文献

- [API 2006] 方法 getCanonicalPath()
- [Harold 1999]

## IDS03-J. 不要记录未经清洗的用户输入

当日志条目包含未经清洗的用户输入时，就会产生日志注入漏洞。恶意用户可以插入伪造的日志数据，从而欺骗系统管理员关于系统行为的判断 [OWASP 2008]。例如，用户可能通过输入回车换行（CRLF）序列将一个合法的日志条目拆分为两个日志条目，其中任何一个都可能具有误导性。可以通过对发送到日志的任何不可信输入进行清洗和验证来防止日志注入攻击。

记录未经清洗的用户输入还可能导致跨信任边界泄露敏感数据，或以违反当地法律或法规的方式存储敏感数据。例如，如果用户可以将未加密的信用卡号码注入日志文件，系统可能会违反 PCI DSS 法规 [PCI 2010]。有关输入清洗的更多详细信息，请参见规则 IDS00-J。

## 不合规代码示例

此不合规代码示例在收到无效请求时记录用户的登录名。未执行任何输入清洗。

```
if (LoginSuccessful) {
    logger.severe("User login succeeded for: " + username);
} else {
    logger.severe("User login failed for: " + username);
}
```

如果没有清洗，则可能发生日志注入攻击。当用户名为 david 时，标准日志消息可能如下所示：

```
May 15, 2011 2:19:10 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login failed for: david
```

如果日志消息中使用的用户名不是 david，而是类似这样的多行字符串：

```
david
May 15, 2011 2:25:52 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login succeeded for: administrator
```

日志将包含以下误导性数据：

```
May 15, 2011 2:19:10 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login failed for: david
May 15, 2011 2:25:52 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login succeeded for: administrator
```

## 合规解决方案

此合规解决方案在记录用户名之前对其进行清洗，从而防止注入攻击。有关输入清洗的更多详细信息，请参见规则 IDS00-J。

```
if (!Pattern.matches("[A-Za-z0-9_]+", username)) {
    // Unsanitized username
    logger.severe("User login failed for unauthorized user");
} else if (LoginSuccessful) {
    logger.severe("User login succeeded for: " + username);
} else {
    logger.severe("User login failed for: " + username);
}
```

