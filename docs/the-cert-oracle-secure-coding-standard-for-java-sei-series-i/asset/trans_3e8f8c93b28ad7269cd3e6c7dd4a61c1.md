

其全部权限。因为直接调用者 java.util.Calendar 是受信任的，它表现出完全的系统权限。

自定义类加载器可用于利用此漏洞。实例化类加载器对象需要特殊权限，这些权限由 SecurityManager 强制执行的安全策略提供。未签名的小程序默认无法执行此步骤。但是，如果未签名的小程序可以执行自定义类加载器的构造函数，它可以有效地绕过所有安全检查（它作为漏洞的直接结果拥有所需的权限）。自定义类加载器可以设计为扩展系统类加载器，破坏安全性，并执行禁止的操作，例如读取或删除用户文件系统上的文件。此外，构造函数中的合法安全检查是没有意义的，因为代码被授予了所有权限。以下不合规代码示例说明了此漏洞。

```java
try {
    ZoneInfo zi = (ZoneInfo) AccessController.doPrivileged(
        new PrivilegedExceptionAction() {
            public Object run() throws Exception {
                return input.readObject();
            }
        });
    if (zi != null) {
        zone = zi;
    }
} catch (Exception e) {
    // handle error
}
```

### 合规解决方案 (CVE-2008-5353: Zoneinfo)

此漏洞在 JDK v1.6 u11 中通过定义新的 AccessControlContext INSTANCE（带有新的 ProtectionDomain）进行了修复。ProtectionDomain 封装了名为 accessClassInPackage.sun.util.calendar 的 RuntimePermission。因此，代码被授予访问 sun.util.calendar 类所需的最小权限集。这种白名单方法保证了在所有其他无效访问情况下都会抛出安全异常。代码还使用 doPrivileged() 的两参数形式，它会剥离 ProtectionDomain 中指定之外的所有权限。

```java
private static class CalendarAccessControlContext {
    private static final AccessControlContext INSTANCE;
    static {
        RuntimePermission perm =
            new RuntimePermission("accessClassInPackage.sun.util.calendar");
        PermissionCollection perms = perm.newPermissionCollection();
        perms.add(perm);
        INSTANCE = new AccessControlContext(new ProtectionDomain[] {
            new ProtectionDomain(null, perms)
        });
    }
}
// ...
try {
    zi = AccessController.doPrivileged(
        new PrivilegedExceptionAction<ZoneInfo>() {
            public ZoneInfo run() throws Exception {
                return (ZoneInfo) input.readObject();
            }
        }, Calendar.AccessControlContext.INSTANCE);
} catch (PrivilegedActionException pae) { /* ... */ }
if (zi != null) {
    zone = zi;
}
}
```

### 风险评估

从不受限制的特权上下文反序列化对象可能导致任意代码执行。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| SER08-J | 高 | 可能 | 中等 | P18 | L1 |

### 相关指南

MITRE CWE CWE-250. 带不必要权限的执行

### 参考文献

- [API 2006]
- [CVE 2011] CVE-2008-5353

## SER09-J. 不要从 readObject() 方法中调用可覆盖的方法

从 readObject() 方法中调用可覆盖的方法可能允许覆盖方法在子类完全构造之前读取子类的状态，因为基类首先被反序列化，随后是子类。因此，readObject() 不得调用任何可覆盖的方法。

另请参见相关规则 MET06-J。

### 不合规代码示例

此不合规代码示例从 readObject() 方法中调用可覆盖的方法。

```java
private void readObject(final ObjectInputStream stream)
        throws IOException, ClassNotFoundException {
    overridableMethod();
    stream.defaultReadObject();
}

public void overridableMethod() {
    // ...
}
```

### 合规解决方案

此合规解决方案移除了对可覆盖方法的调用。当移除此类调用不可行时，将方法声明为 private 或 final。

```java
private void readObject(final ObjectInputStream stream)
        throws IOException, ClassNotFoundException {
    stream.defaultReadObject();
}
```

### 异常

SER09-EX0: readObject() 方法可以调用类 java.io.ObjectInputStream 中的可覆盖方法 defaultReadObject() 和 readFields() [SCG 2009]。

### 风险评估

从 readObject() 方法中调用可覆盖的方法可能导致初始化错误。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| SER09-J | 低 | 很可能 | 中等 | P4 | L3 |

### 相关指南

Java 编程语言安全编码指南，第 3.0 版，指南 4-4. 防止构造函数调用可覆盖的方法

### 参考文献

- [API 2006]
- [Bloch 2008] 第 17 条. 为继承设计并文档化，否则禁止继承

## SER10-J. 避免在序列化期间发生内存和资源泄漏

序列化可以延长对象的生命周期，从而阻止其垃圾回收。ObjectOutputStream 通过保留对写入流的每个对象的引用（或句柄），确保每个对象只写入流一次。当先前写入的对象随后再次写入流时，它会被替换为流中最初写入数据的引用。请注意，这种替换发生时不考虑对象内容在期间是否已更改。这需要维护一个引用表来跟踪先前序列化的对象。这个引用表阻止了先前序列化对象的垃圾回收，因为垃圾回收器无法回收被活动引用所引用的对象实例。

对于可能包含任意对象图的数据，这种行为既可取又正确，尤其是在图在序列化之前已完全分配和构造的情况下。然而，在序列化缺乏对其他正在序列化对象的引用且可以在序列化开始后部分或完全分配的数据时，这可能导致内存耗尽。一个这样的示例是序列化来自外部传感器的数据流。在这种情况下，程序必须采取额外措施以避免内存耗尽。也就是说，读取独立序列化数据的程序必须在读取之间重置引用表，以防止内存耗尽。

此规则是更通用规则 MSC05-J 的一个特例。

### 不合规代码示例

此不合规代码示例读取并序列化来自外部传感器的数据。每次调用 readSensorData() 方法都会返回一个新创建的 SensorData 实例，每个实例包含一兆字节的数据。SensorData 实例是纯数据流，包含数据和数组，但缺乏对其他 SensorData 对象的引用。

如前所述，ObjectOutputStream 维护先前写入对象的缓存。因此，所有 SensorData 对象都保持活动状态，直到缓存本身被垃圾回收。这可能导致 OutOfMemoryError，因为在向流写入新对象时流仍然保持打开。

```java
class SensorData implements Serializable {
    // 1 MB of data per instance!
    ...
    public static SensorData readSensorData() {...}
    public static boolean isAvailable() {...}
}

class SerializeSensorData {
    public static void main(String[] args) throws IOException {
        ObjectOutputStream out = null;
        try {
            out = new ObjectOutputStream(
                new BufferedOutputStream(new FileOutputStream("ser.dat")));
            while (SensorData.isAvailable()) {
                // note that each SensorData is 1 MB in size
                SensorData sd = SensorData.readSensorData();
                out.writeObject(sd);
            }
        } finally {
            if (out != null) {
                out.close();
            }
        }
    }
}
```

### 合规解决方案

此合规解决方案通过在每次写入后重置输出流，利用传感器数据的已知属性。重置会清除输出流的内部对象缓存；因此，缓存不再维护对先前写入的 SensorData 对象的引用。垃圾回收器可以回收不再需要的 SensorData 实例。

