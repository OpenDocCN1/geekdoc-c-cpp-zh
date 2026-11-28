

- CWE-319. 敏感信息明文传输
- CWE-494. 未经完整性检查的代码下载
- CWE-347. 加密签名验证不当

## 参考文献

- [API 2006]
- [Bea 2008]
- [Eclipse 2008] JAR签名与签名捆绑包及防范恶意代码
- [Fairbanks 2007]
- [Flanagan 2005] 第24章，java.util.jar包
- [Gong 2003] 12.8.3，jarsigner
- [Halloway 2001]
- [JarSpec 2008] 签名验证
- [Oaks 2001] 第12章，数字签名，已签名类
- [Muchow 2001]
- [Tutorials 2008] JarRunner类，课程：用于安全代码和文件交换的API和工具使用以及验证已签名JAR文件

## SEC07-J. 编写自定义类加载器时调用超类的getPermissions()方法

当自定义类加载器必须重写getPermissions()方法时，实现必须在向代码源分配任意权限之前，通过显式调用超类的getPermissions()方法来咨询默认系统策略。忽略超类getPermissions()的自定义类加载器可能会以提升的特权加载不受信任的类。

### 不合规代码示例

此不合规代码示例展示了扩展URLClassLoader类的自定义类加载器片段。它重写了getPermissions()方法，但不调用其超类更严格的getPermissions()方法。因此，使用此自定义类加载器定义的类的权限与系统策略文件中指定的权限完全独立。实际上，该类的权限会覆盖它们。

```
protected PermissionCollection getPermissions(CodeSource cs) {
    PermissionCollection pc = new Permissions();
    // allow exit from the VM anytime
    pc.add(new RuntimePermission("exitVM"));
    return pc;
}
```

### 合规解决方案

在此合规解决方案中，getPermissions()方法调用super.getPermissions()。因此，默认系统安全策略被应用，此外还应用自定义策略。

```
protected PermissionCollection getPermissions(CodeSource cs) {
    PermissionCollection pc = super.getPermissions(cs);
    // allow exit from the VM anytime
    pc.add(new RuntimePermission("exitVM"));
    return pc;
}
```

### 风险评估

在定义自定义类加载器时未能咨询默认系统策略违反了防御性编程的原则，并可能导致定义具有非预期权限的类。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
|---|---|---|---|---|---|
| SEC07-J | 高 | 可能 | 低 | P18 | L1 |

### 自动化检测

可以使用FindBugs风格的启发式检查器发现对此规则的违规。与所有启发式检查一样，实现低误报率至关重要。

### 参考文献

- [API 2006] 类ClassLoader
- [Oaks 2001]
- [Security 2006]

## SEC08-J. 在原生方法周围定义包装器

原生方法在Java中定义，并使用C和C++等语言编写[JNI 2006]。增加的可扩展性以牺牲灵活性和可移植性为代价，因为代码不再符合Java强制执行的策略。原生方法已被用于执行平台特定操作、与旧版库代码交互以及提高程序性能[Bloch 2008]。

定义包装器方法有助于安装适当的安全管理器检查、验证传递给原生代码的参数、验证返回值、防御性复制可变输入以及清理不受信任的数据。因此，每个原生方法必须是私有的，并且只能由包装器方法调用。

### 不合规代码示例

在此不合规代码示例中，nativeOperation()方法既是原生的又是公共的；因此，不受信任的调用者可以调用它。原生方法调用会绕过安全管理器检查。

此示例包括doOperation()包装器方法，它调用nativeOperation()原生方法但未提供输入验证或安全检查。

```
public final class NativeMethod {

// public native method
public native void nativeOperation(byte[] data, int offset, int len);

// Wrapper method that lacks security checks and input validation
public void doOperation(byte[] data, int offset, int len) {
nativeOperation(data, offset, len);
}

static {
// load native library in static initializer of class
System.loadLibrary("NativeMethodLib");
}
}
```

### 合规解决方案

此合规解决方案将原生方法声明为私有。doOperation()包装器方法检查权限，对可变输入数组data创建防御性副本，并检查参数的范围。因此，nativeOperation()方法随后

使用安全输入进行调用。请注意，验证检查必须生成符合原生方法输入要求的输出。

```
public final class NativeMethodWrapper {

    // private native method
    private native void nativeOperation(byte[] data, int offset, int len);

    // wrapper method performs SecurityManager and input validation checks
    public void doOperation(byte[] data, int offset, int len) {
    // permission needed to invoke native method
    securityManagerCheck();

    if (data == null) {
    throw new NullPointerException();
    }

    // copy mutable input
    data = data.clone();

    // validate input
    if ((offset < 0) || (len < 0) || (offset > (data.length - len))) {
    throw new IllegalArgumentException();
    }

    nativeOperation(data, offset, len);
    }

    static {
    // load native library in static initializer of class
    System.loadLibrary("NativeMethodLib");
    }
}
```

### 异常

SEC08-EX0: 不需要安全管理器检查、参数或返回值验证，或可变输入防御性复制的原生方法（例如，标准C函数int rand(void））无需包装。

### 风险评估

未能在原生方法周围定义包装器可能会允许非特权调用者调用它们并利用原生库中固有的漏洞，例如缓冲区溢出。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
|---|---|---|---|---|---|
| SEC08-J | 中等 | 可能 | 高 | P4 | L3 |

### 自动化检测

在完全通用的情况下，自动检测不可行。然而，类似于设计片段[Fairbanks 07]的方法可以帮助程序员和静态分析工具。

### 相关指南

- MITRE CWE
- Java编程语言安全编码指南，第3.0版
- CWE-111. 直接使用不安全的JNI
- 指南3-3. 在原生方法周围定义包装器

### 参考文献

- [Fairbanks 2007]
- [JNI 2006]
- [Liang 1997]
- [Macgregor 1998] 第2.2.3节，接口和架构

本页故意留空

## 运行时环境（ENV）

### 规则

| 规则 | 页码 |
| :--- | :--- |
| ENV00-J. 不要对仅执行非特权操作的代码进行签名 | 604 |
| ENV01-J. 将所有安全敏感代码放在单个JAR中并对其签名和密封 | 606 |
| ENV02-J. 不要信任环境变量的值 | 610 |
| ENV03-J. 不要授予危险的权限组合 | 613 |
| ENV04-J. 不要禁用字节码验证 | 617 |
| ENV05-J. 不要部署可被远程监控的应用程序 | 618 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ENV00-J | 高 | 可能 | 中等 | P12 | L1 |
| ENV01-J | 高 | 可能 | 中等 | P12 | L1 |
| ENV02-J | 低 | 很可能 | 低 | P9 | L2 |
| ENV03-J | 高 | 很可能 | 低 | P27 | L1 |
| ENV04-J | 高 | 很可能 | 低 | P27 | L1 |
| ENV05-J | 高 | 可能 | 低 | P18 | L1 |

## ENV00-J. 不要对仅执行非特权操作的代码进行签名

Java使用代码签名作为向代码授予提升特权的要求。许多安全策略允许已签名代码以提升特权运行。例如，已签名的Java小程序可以逃离默认沙箱限制。因此，用户可以向特定代码库或由特定签名者签名的所有代码授予显式权限。这种方法将安全控制权交到用户手中，用户可以选择以完全或受限权限运行应用程序。

然而，代码签名也有其自身的问题。根据Schneier [Schneier 2000]：

> 首先，用户不知道如何决定某个特定签名者是否可信。其次，仅仅因为一个组件已签名并不意味着它是安全的。第三，仅仅因为两个组件分别已签名并不意味着将它们一起使用是安全的；许多意外的有害交互可以被利用。第四，“安全”并非非黑即白的事情；存在不同程度的安全。第五，攻击证据（代码上的签名）存储在受攻击的计算机上这一事实大多无用。攻击者可以在攻击期间删除或修改签名，或者简单地重新格式化存储签名的驱动器。

代码签名被用来验证代码的来源以及验证代码的完整性。它依赖于认证机构（CA）来确认主体签名者的身份。不应期望天真的用户理解证书和公钥基础设施（PKI）的工作原理。

用户通常将数字签名与代码执行的安全性联系起来，信任代码不会对他们造成伤害。问题在于当已签名代码中发现漏洞时。由于许多系统被配置为永久信任某些签名组织，因此当下载由受信任组织签名的内容时，这些系统无法通知其用户，即使该内容包含漏洞。攻击者可以向用户提供合法签名的易受攻击内容，意图利用该内容。

例如，考虑已签名的Java小程序。当证书被验证时，在广泛使用的平台上，用户会看到一个安全对话框，其中选项“始终信任来自发布者的内容”默认被选中。该对话框主要询问

