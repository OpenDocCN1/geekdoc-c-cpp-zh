

如果 readSomething() 方法抛出异常，则永远不会执行 removeActionListener() 语句。

## 合规解决方案（Finally 块）

此合规解决方案使用 finally 块来确保移除 reader 对象的引用。

```java
Reader reader = new Reader();
button.addActionListener(reader);
try {
    reader.readSomething();
} catch (IOException e) {
    // Handle exception
}
finally {
    button.removeActionListener(reader); // Always executed
}
```

## 不合规代码示例（成员对象泄漏）

此不合规代码示例实现了一个栈数据结构 [Bloch 2008]，在元素被弹出栈后仍继续持有对元素的引用。

```java
public class Stack {
    private Object[] elements;
    private int size = 0;
    public Stack(int initialCapacity) {
        this.elements = new Object[initialCapacity];
    }

    public void push(Object e) {
        ensureCapacity();
        elements[size++] = e;
    }

    public Object pop() { // This method causes memory leaks
        if (size == 0) {
            throw new EmptyStackException();
        }
        return elements[--size];
    }

    /* Ensure space for at least one more element, roughly
     * doubling the capacity each time the array needs to grow.
     */
    private void ensureCapacity() {
        if (elements.length == size) {
            Object[] oldElements = elements;
            elements = new Object[2 * elements.length + 1];
            System.arraycopy(oldElements, 0, elements, 0, size);
        }
    }
}
```

即使元素被弹出，对象引用仍保留在栈中。此类过时的引用会导致对象保持存活；因此，这些对象无法被垃圾回收。

## 合规解决方案（null）

此合规解决方案将 null 赋值给所有过时的引用。

```java
public Object pop() {
    if (size == 0) {
        throw new EmptyStackException(); // Ensures object consistency
    }
    Object result = elements[--size];
    elements[size] = null; // Eliminate obsolete reference
    return result;
}
```

然后，垃圾回收器可以将先前从栈中引用的单个对象纳入待释放对象列表。

虽然这些示例看起来微不足道，且在生产代码中可能不代表重大问题，但处理包含许多大型记录的哈希表等数据结构时，过时的引用仍然是一个问题。为类数组的自定义数据结构赋予 null 是明智的；对单个对象引用或局部变量这样做是不必要的，因为垃圾回收器会自动处理这些情况 [Comnes 2007]。

## 不合规代码示例（强引用）

过时对象谬误的一种常见变体是意外地在映射等集合中保留对象。在此不合规代码示例中，服务器维护所有已提交安全连接的临时元数据。

```java
class HashMetaData {
    private Map<SSLSocket, InetAddress> m = Collections.synchronizedMap(
        new HashMap<SSLSocket, InetAddress>());

    public void storeTempConnection(SSLSocket sock, InetAddress ip) {
        m.put(sock, ip);
    }

    public void removeTempConnection(SSLSocket sock) {
        m.remove(sock);
    }
}
```

有可能在不从该映射中移除的情况下关闭套接字。因此，在对这些套接字调用 removeTempConnection() 之前，此映射可能包含失效的套接字。在没有通知逻辑的情况下，无法确定何时调用 removeTempConnection()。此外，将原始对象或引用对象（套接字连接）设为 null 十分麻烦。

## 合规解决方案（弱引用）

此合规解决方案使用弱引用以允许及时的垃圾回收。

```java
// ...
private Map<SSLSocket, InetAddress> m = Collections.synchronizedMap(
    new WeakHashMap<SSLSocket, InetAddress>()
);
```

强引用阻止垃圾回收器回收存储在容器对象（例如 Map）中的对象。根据 Java API [API 2006]，弱引用对象"不会阻止其引用对象"被设为可终结、终结，然后被回收。

WeakHashMap 对象中保存的键通过弱引用来引用。当对象缺乏强引用时，它们就有资格进行垃圾回收。因此，使用弱引用允许代码引用引用对象而不延迟引用对象的垃圾回收。此方法仅适用于对象的生命周期要求与键的生命周期相同的情况。

仅仅通过使用弱引用来促进不再需要的对象的垃圾回收是不够的。程序还必须修剪数据结构，以便能够容纳更多存活的条目。一种修剪技术是调用 WeakHashMap 的 get() 方法并移除任何对应于 null 返回值的条目（轮询）。使用引用队列是一种更高效的方法 [Goetz 2005b]。

## 合规解决方案（引用队列）

当引用对象被垃圾回收时，引用队列会提供通知。当引用对象被垃圾回收时，HashMap 会继续强引用 WeakReference 对象和相应的映射值（HashMap 中的每个条目）。

当垃圾回收器清除对对象的引用时，它会将相应的 WeakReference 对象添加到引用队列中。WeakReference 对象会保留在引用队列中，直到对队列执行某些操作（例如 poll() 或 remove()）。执行此类操作后，WeakReference 对象（在哈希映射中）也会被垃圾回收。或者，可以使用以下代码手动执行此两步过程：

```java
class HashMetaData {
    private Map<WeakReference<SSLSocket>, InetAddress> m =
        Collections.synchronizedMap(
            new HashMap<WeakReference<SSLSocket>, InetAddress>());
    ReferenceQueue queue = new ReferenceQueue();

    public void storeTempConnection(SSLSocket sock, InetAddress ip) {
        WeakReference<SSLSocket> wr =
            new WeakReference<SSLSocket>(sock, queue);

        // poll for dead entries before adding more
        while ((wr = (WeakReference) queue.poll()) != null) {
            // Removes the WeakReference object and the value (not the referent)
            m.remove(wr);
        }
        m.put(wr, ip);
    }

    public void removeTempConnection(SSLSocket sock) {
        m.remove(sock);
    }
}
```

请注意，WeakReference 的两参数构造函数接受一个 Queue 参数，并且必须用于执行直接队列处理。应在插入之前修剪失效条目。

## 合规解决方案（软引用）

也允许使用软引用。软引用保证在发生 OutOfMemoryError 之前会回收引用对象，并且引用对象会保持存活直到内存开始耗尽。

```java
class HashMetaData {
    private Map<SoftReference<SSLSocket>, InetAddress> m =
        Collections.synchronizedMap(
            new HashMap<SoftReference<SSLSocket>, InetAddress>());
    ReferenceQueue queue = new ReferenceQueue();

    public void storeTempConnection(SSLSocket sock, InetAddress ip) {
        SoftReference<SSLSocket> sr =
            new SoftReference<SSLSocket>(sock, queue);
        while ((sr = (SoftReference) queue.poll()) != null) {
            // Removes the WeakReference object and the value (not the referent)
            m.remove(sr);
        }
        m.put(sr, ip);
    }

    public void removeTempConnection(SSLSocket socket) {
        m.remove(sock);
    }
}
```

弱引用的垃圾回收比软引用更积极。因此，在内存使用效率至关重要的应用中应优先使用弱引用，而在严重依赖缓存的应用中应优先使用软引用。

## 风险评估

Java 应用程序中的内存泄漏可能被用于 DoS 攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC04-J | 低 | 不太可能 | 高 | P1 | L3 |

## 相关指南

- ISO/IEC TR 24772:2010 内存泄漏 [XYL]
- MITRE CWE CWE-401. 在移除最后一个引用之前不当释放内存（“内存泄漏”）

## 参考文献

- [API 2006] 类 Vector，类 WeakReference
- [Bloch 2008] 第 6 条。消除过时的对象引用
- [Comnes 2007] 内存泄漏避免

