

```java
public class PasswordManager {
    public static void changePassword() throws FileNotFoundException {
        // ...
    }

    private static FileInputStream openPasswordFile()
        throws FileNotFoundException {
        // ...
    }
}
```

### 合规解决方案（隐藏异常）

之前的不合规代码示例和之前的合规解决方案在密码文件缺失时都会抛出 FileNotFoundException。如果密码文件的存在本身被视为敏感信息，则也不允许该异常泄露到受信任代码之外。

此合规解决方案会抑制该异常，使数组包含单个 null 值以指示文件不存在。它使用较简单的 PrivilegedAction 类，而不是 PrivilegedExceptionAction，以防止异常从 doPrivileged() 块中传播出来。对于不返回任何值的特权操作，建议使用 Void 返回类型。

```java
class PasswordManager {
    public static void changePassword() {
        FileInputStream fin = openPasswordFile();
        if (fin == null) {
            // no password file; handle error
        }

        // test old password with password in file contents; change password
    }

    private static FileInputStream openPasswordFile() {
        final String passwordFile = "password";
        final FileInputStream fin[] = { null };
        AccessController.doPrivileged(new PrivilegedAction<Void>() {
            public Void run() {
                try {
                    // Sensitive action; can't be done outside
                    // doPrivileged() block
                    fin[0] = new FileInputStream(passwordFile);
                } catch (FileNotFoundException x) {
                    // report to handler
                }
                return null;
            }
        });
        return fin[0];
    }
}
```

### 风险评估

从 doPrivileged() 块内部返回对敏感资源的引用可能会破坏封装和隔离，并泄露功能。任何可以直接调用特权代码并获取对敏感资源或字段引用的调用者都可能恶意修改其元素。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| SEC00-J | 中等 | 可能 | 高 | P6 | L2 |

### 自动化检测

识别敏感信息需要程序员的协助；完全自动化地识别敏感信息已超出当前技术水平。

假设用户对敏感信息进行了标记，可以对 doPrivileged() 块进行逃逸分析，以证明其中没有任何敏感信息泄露。可使用类似于线程角色分析中采用的方法，来识别必须或不得从 doPrivileged() 块中调用的方法。

### 相关指南

| MITRE CWE | CWE-266. 权限分配不当 |
| | CWE-272. 最小权限原则违反 |
| Java 编程语言安全编码指南，第 3.0 版 | 指南 6-2. 安全调用 java.security.AccessController.doPrivileged() |

### 参考文献

- [API 2006] 方法 doPrivileged()
- [Gong 2003] 第 6.4 节，AccessController，和第 9.5 节，特权代码

## SEC01-J. 不允许在特权块中使用受污染的变量

不要在特权块中对未经验证或不可信的数据（也称为*受污染*数据）进行操作。攻击者可以提供恶意输入，导致权限提升攻击。适当的缓解措施包括（在适当时）硬编码值而非接受参数，以及在执行特权操作之前验证或清理数据（参见规则 IDS00-J。）

### 不合规代码示例

此不合规代码示例将受污染的路径或文件名作为参数接受。攻击者可以通过将受保护文件的路径名作为参数提供给此方法来访问该文件。

```java
private void privilegedMethod(final String filename)
    throws FileNotFoundException {
  try {
    FileInputStream fis =
        (FileInputStream) AccessController.doPrivileged(
            new PrivilegedExceptionAction() {
              public FileInputStream run() throws FileNotFoundException {
                return new FileInputStream(filename);
              }
            });
    // do something with the file and then close it
  } catch (PrivilegedActionException e) {
    // forward to handler
  }
}
```

### 合规解决方案（输入验证）

此合规解决方案调用 cleanAFilenameAndPath() 方法来清理恶意输入。清理方法成功完成表示输入是可接受的，可以执行 doPrivileged() 块。

```java
private void privilegedMethod(final String filename)
    throws FileNotFoundException {
  final String cleanFilename;
  try {
    cleanFilename = cleanAFilenameAndPath(filename);
  } catch (/* exception as per spec of cleanFileNameAndPath */) {
    // log or forward to handler as appropriate based on specification
    // of cleanFileNameAndPath
  }
  try {
    FileInputStream fis =
        (FileInputStream) AccessController.doPrivileged(
            new PrivilegedExceptionAction() {
                public FileInputStream run() throws FileNotFoundException {
                    return new FileInputStream(cleanFilename);
                }
            });
    // do something with the file and then close it
  } catch (PrivilegedActionException e) {
    // forward to handler
  }
}
```

此方法的一个潜在缺点是，编写有效的清理方法可能比较困难。此方法的一个好处是，它与*污点分析*配合使用效果良好（有关本规则的自动化检测部分）。有关如何执行安全文件操作的更多信息，请参见规则 FIO00-J。

### 合规解决方案（内置文件名和路径）

对受污染输入进行清理始终存在数据未被完全清理的风险。文件和路径名等效以及目录遍历都是源于对路径和文件名输入清理不当的常见漏洞示例（参见规则 IDS02-J）。要求非特权用户访问任意受保护文件（或其他资源）的设计始终值得怀疑。请考虑替代方案，例如使用硬编码的资源名称，或仅允许用户从间接映射到资源名称的选项列表中进行选择。

此合规解决方案既显式硬编码了文件名，又将特权块中使用的变量限制在同一方法中。这确保了无法通过利用特权方法加载任何恶意文件。

```java
static final String FILEPATH = "/path/to/protected/file.fn.ext";

private void privilegedMethod() throws FileNotFoundException {
    try {
        FileInputStream fis =
            (FileInputStream) AccessController.doPrivileged(
                new PrivilegedExceptionAction() {
                    public FileInputStream run() throws FileNotFoundException {
                        return new FileInputStream(FILEPATH);
                    }
                });
        // do something with the file and then close it
    } catch (PrivilegedActionException e) {
        // forward to handler and log
    }
}
```

### 风险评估

在特权操作中允许受污染的输入可能导致权限提升攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | --- | --- | --- | :--- |
| SEC01-J | 高 | 可能 | 低 | P27 | L1 |

**自动化检测** 支持*污点分析*的工具可确保代码用法与第一个合规解决方案基本相似。典型的污点分析假设存在一个或多个方法，可对潜在受污染的输入进行*清理*，提供未受污染的输出（或适当的错误）。污点分析随后确保仅在 `doPrivileged()` 块中使用未受污染的数据。请注意，静态分析必然假设清理方法始终成功，而实际上情况可能并非如此。

### 相关指南

- **MITRE CWE**
  - CWE-266. 权限分配不当
  - CWE-272. 最小权限原则违反
  - CWE-732. 关键资源权限分配不当
- **Java 编程语言安全编码指南，第 3.0 版**
  - 指南 6-2. 安全调用 java.security.AccessController.doPrivileged

### 参考文献

- [API 2006] 方法 doPrivileged()
- [Gong 2003] 第 6.4 节，AccessController，和第 9.5 节，特权代码
- [Jovanovic 2006] Pixy：用于检测 Web 应用程序漏洞的静态分析工具

