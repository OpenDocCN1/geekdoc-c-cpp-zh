

```java
// Use
try (InputStream in = Files.newInputStream(path)) {
  // Check
  BasicFileAttributes attr2 = Files.readAttributes(
      path, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS
  );
  Object fileKey2 = attr2.fileKey();
  if (fileKey1 == fileKey2) {
    System.out.println("File has been tampered with");
  }
  // read file
}
catch (IOException x) {
  // handle error
}
```

尽管这段代码竭尽全力防止攻击者成功诱骗它打开错误的文件，但它仍然存在几个漏洞：

- 第一次检查与打开操作之间仍然存在 TOCTOU 竞态条件。在此期间，攻击者可以将普通文件替换为符号链接或其他非普通文件。第二次检查可以检测到此竞态条件，但无法消除它。
- 攻击者可以通过让检查针对普通文件进行，将非普通文件替换用于打开操作，然后再将普通文件替换回来以绕过第二次检查，从而破坏此代码。此漏洞存在的原因是 Java 缺乏除文件名以外的任何机制来获取文件属性，并且文件名与文件对象的绑定在每次用于操作时都会重新确立。因此，攻击者仍然可以将良性文件替换为恶意文件，例如符号链接。
- 具有硬链接的系统允许攻击者构建一个指向受保护文件的硬链接的恶意文件。程序无法可靠地检测硬链接，并且硬链接可以挫败任何规范化尝试，而规范化尝试由规则 IDS02-J 规定。

### 合规方案 (POSIX, Java SE 7: 安全目录)

由于存在竞态条件的可能性，并且共享目录本身具有可访问性，因此文件只能在安全目录中进行操作。由于程序可能以较低权限运行且缺乏构建安全目录的设施，如果程序确定给定路径名不在安全目录中，则可能需要抛出异常。

以下是 isInSecureDir() 方法的 POSIX 特定实现。此方法确保提供的文件及其上方的所有目录均由用户或系统管理员所有，每个目录都不允许任何其他用户写入，并且给定文件上方的目录不能被任何其他用户（系统管理员除外）删除或重命名。

```java
public static boolean isInSecureDir(Path file) {
    return isInSecureDir(file, null);
}
public static boolean isInSecureDir(Path file, UserPrincipal user) {
    return isInSecureDir(file, null, 5);
}

/**
 * Indicates whether file lives in a secure directory relative
 * to the program's user
 * @param file Path to test
 * @param user Owner to test. If null, defaults to current user
 * @param symlinkDepth Number of symbolic links allowed
 * @return true if file's directory is secure
 */
public static boolean isInSecureDir(Path file, UserPrincipal user,
        int symlinkDepth) {
    if (!file.isAbsolute()) {
        file = file.toAbsolutePath();
    }
    if (symlinkDepth < 0) {
        // Too many levels of symbolic links
        return false;
    }
// Get UserPrincipal for specified user and superuser
FileSystem fileSystem =
    Paths.get(file.getRoot().toString()).getFileSystem();
UserPrincipalLookupService ups =
    fileSystem.getUserPrincipalLookupService();
UserPrincipal root = null;
try {
    root = ups.lookupPrincipalByName("root");
    if (user == null) {
        user = ups.lookupPrincipalByName(System.getProperty("user.name"));
    }
    if (root == null || user == null) {
        return false;
    }
} catch (IOException x) {
    return false;
}

// If any parent dirs (from root on down) are not secure,
// dir is not secure
for (int i = 1; i <= file.getNameCount(); i++) {
    Path partialPath = Paths.get(file.getRoot().toString(),
            file.subpath(0, i).toString());
}

try {
    if (Files.isSymbolicLink(partialPath)) {
        if (!isInSecureDir(Files.readSymbolicLink(
                partialPath),
                user, symlinkDepth - 1)) {
            // Symbolic link, linked-to dir not secure
            return false;
        }
    } else {
        UserPrincipal owner = Files.getOwner(partialPath);
        if (!user.equals(owner) && !root.equals(owner)) {
            // dir owned by someone, not secure
            return false;
        }
    }

    PosixFileAttributes attr =
            Files.readAttributes(partialPath, PosixFileAttributes.class);
    Set<PosixFilePermission> perms = attr.permissions();
    if (perms.contains(PosixFilePermission.GROUP_WRITE) ||
            perms.contains(PosixFilePermission.OTHERS_WRITE)) {
        // someone else can write files, not secure
        return false;
    }
} catch (IOException x) {
    return false;
}

return true;
}
```

在检查目录时，从根目录遍历到叶子目录非常重要，以避免危险的竞态条件：攻击者如果对至少一个目录具有权限，可以在子目录的权限验证之后但篡改目录验证之前重命名并重新创建目录。

如果路径包含任何符号链接，此方法将递归地在链接目标目录上调用自身并确保其也是安全的。如果源目录和链接目标目录都安全，则符号链接目录可能是安全的。该方法检查路径中的每个目录，确保每个目录都由当前用户或系统管理员所有，并且路径中的所有目录都阻止其他用户创建、删除或重命名文件。

在 POSIX 系统上，禁用目录的组写入和全局写入权限可以防止除目录所有者和系统管理员以外的任何人进行修改。请注意，此方法仅对与 POSIX 文件访问权限完全兼容的文件系统有效；对于具有其他权限机制的文件系统，其行为可能不正确。以下合规方案使用 isSecureDir() 方法来确保攻击者无法篡改要打开并随后删除的文件。请注意，一旦使用 isSecureDir() 检查了目录的路径名，则对该目录的所有后续文件操作都必须使用相同的路径。此合规方案还执行与先前示例相同的检查，例如确保请求的文件是普通文件，而不是符号链接、设备或其他特殊文件。

```java
String filename = /* provided by user */;
Path path = new File(filename).toPath();
try {
  if (!isSecureDir(path)) {
    System.out.println("File not in secure directory");
    return;
  }
}
BasicFileAttributes attr = Files.readAttributes(
    path, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS);
// Check
if (!attr.isRegularFile()) {
  System.out.println("Not a regular file");
  return;
}
// other necessary checks
try (InputStream in = Files.newInputStream(path)) {
  // read file
} catch (IOException x) {
  // handle error
}
```

具有提升权限的程序可能需要将文件写入非特权用户拥有的目录。一个示例是邮件守护进程，它从一个用户读取邮件消息并将其放置在另一个用户拥有的目录中。在这种情况下，邮件守护进程在代表该用户读取或写入文件时应承担该用户的权限，在这种情况下，所有文件访问都应相对于该用户在安全目录中进行。当具有提升权限的程序必须代表自身写入文件时，这些文件应位于相对于程序权限的安全目录中（例如仅系统管理员可访问的目录）。

### 异常

FIO00-EX0：在单用户系统或没有共享目录或不存在文件系统漏洞可能性的系统上运行的程序，无需在操作文件之前确保文件保存在安全目录中。

### 风险评估

在共享目录中的文件上执行操作可能导致 DoS 攻击。如果程序具有提升权限，则可能发生权限提升漏洞利用。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO00-J | 中等 | 不太可能 | 中等 | P4 | L3 |

### 相关指南

- CERT C 安全编码标准 | FIO32-C. 不得对仅适用于文件的设备执行操作
- CERT C++ 安全编码标准 | FIO32-CPP. 不得对仅适用于文件的设备执行操作
- MITRE CWE | CWE-67. Windows 设备名称处理不当

### 参考文献

- [API 2006] 类 File，方法 createTempFile, delete, deleteOnExit
- [CVE 2011] CVE-2008-5354
- [Darwin 2004] 11.5. 创建临时文件
- [Garfinkel 1996] 第 5.6 节，设备文件
- [Howard 2002] 第 11 章，规范表示问题
- [J2SE 2011] try-with-resources 语句
- [Open Group 2004] open()
- [SDN 2008] Bug IDs 4171239, 4405521, 4635827, 4631820
- [Secunia 2008] Secunia 建议 20132

## FIO01-J. 创建具有适当访问权限的文件

多用户系统上的文件通常由特定用户所有。文件所有者可以指定系统上的哪些其他用户应被允许访问这些文件的内容。

