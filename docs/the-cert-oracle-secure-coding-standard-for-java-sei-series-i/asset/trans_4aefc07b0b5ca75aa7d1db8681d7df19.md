

## 参考文献

- [API 2006] 类 ObjectInputStream 和 ObjectOutputStream
- [Java 2006] Java—Java 应用程序启动器，增加堆大小的语法
- [SDN 2011] 序列化常见问题解答
- [Sun 2003] 第 5 章，调整 Java 运行时系统，调整 Java 堆
- [Sun 2006] 垃圾回收自适应调整，初始和最大堆大小的默认值

## MSC06-J. 进行迭代时不要修改底层集合

根据 Java API 文档 [API 2006] 中 `Iterator.remove()` 方法的说明：

> 如果在迭代进行过程中，以调用此方法以外的任何方式修改了底层集合，则迭代器的行为未指定。

单线程程序中的并发修改通常是迭代过程中插入或删除元素导致的。多线程程序还增加了一种可能性：一个线程在迭代集合时，另一线程可能修改该集合。两种情况都会导致未定义行为。许多实现在检测到并发修改时会抛出 ConcurrentModificationException。

根据 Java API 文档 [API 2006] 中 ConcurrentModificationException 的说明：

通常不允许一个线程在另一线程迭代 Collection 时修改它。一般而言，在这种情况下迭代结果未定义。某些 Iterator 实现（包括 JRE 提供的所有通用集合实现的迭代器）在检测到此行为时可能会抛出此异常。执行此操作的迭代器称为快速失败迭代器，因为它们会快速且干净地失败，而不是在未来不确定的时间冒任意非确定性行为的风险。

请注意，无法保证快速失败行为，因为一般来说，在存在未同步的并发修改时，不可能做出任何硬性保证。快速失败操作会尽力抛出 ConcurrentModificationException。因此，编写依赖此异常来保证正确性的程序是错误的：ConcurrentModificationException 应仅用于检测错误。

依赖 ConcurrentModificationException 不足以防止在同时迭代集合时修改底层集合所导致的未定义行为。快速失败行为可能仅在处理任意数量的元素后才发生。在《Java 并发编程实战》[Goetz 2006a] 中，Goetz 及其同事指出：

> [快速失败迭代器] 通过将修改计数与集合关联来实现：如果在迭代过程中修改计数发生变化，hasNext 或 next 会抛出 ConcurrentModificationException。然而，此检查未进行同步，因此存在看到修改计数过时值的风险，从而……迭代器未意识到已进行修改。这是一种刻意的设计权衡，旨在降低并发修改检测代码的性能影响。

请注意，增强 for 循环（for-each 惯用法）内部使用 Iterator。因此，增强 for 循环也可能参与并发修改问题，尽管它们没有明显的迭代器。

## 非合规代码示例（单线程）

此非合规代码示例（基于 Sun 开发者网络 [SDN 2011] 错误报告 6687277）在迭代 ArrayList 的同时使用 Collections.remove() 方法从 ArrayList 中删除元素。其结果行为未指定。

```
class BadIterator {
public static void main(String[] args) {
List<String> list = new ArrayList<String>();
list.add("one");
list.add("two");

Iterator iter = list.iterator();
while (iter.hasNext()) {
String s = (String)iter.next();
if (s.equals("one")) {
list.remove(s);
}
}
}
}
```

## 合规解决方案（iterator.remove()）

Iterator.remove() 方法从底层 Collection 中删除迭代器返回的最后一个元素。其行为已完全指定，因此可以在迭代集合时安全地调用它。

```
// ...
if (s.equals("one")) {
    iter.remove();
}
// ...
```

## 非合规代码示例（多线程）

虽然在单线程环境中可接受，但此非合规代码示例在多线程环境中不安全，因为另一线程可能在当前线程迭代 widgetList 时修改 widgetList。此外，doSomething() 方法可能在迭代期间修改集合。

```
List<Widget> widgetList = new ArrayList<Widget>();
public void widgetOperation() {
    // May throw ConcurrentModificationException
    for (Widget w : widgetList) {
        doSomething(w);
    }
}
```

## 合规解决方案（线程安全集合）

此合规解决方案将 ArrayList 包装在同步集合中，以便所有修改都受锁定机制约束。

```
List<Widget> widgetList =
    Collections.synchronizedList(new ArrayList<Widget>());
public void widgetOperation() {
    for (Widget w : widgetList) {
        doSomething(w);
    }
}
```

必须正确实现此方法，以避免饥饿、死锁和可扩展性问题 [Goetz 2006a]。

## 合规解决方案（深拷贝）

此合规解决方案在迭代可变 widgetList 之前创建其深拷贝。

```
List<Widget> widgetList = new ArrayList<Widget>();

public void widgetOperation() {
    List<Widget> deepCopy = new ArrayList<Widget>();
    synchronized (widgetList) { // Client-side locking
        for (Object obj : widgetList) {
            deepCopy.add(obj.clone());
        }
    }

    for (Widget w : deepCopy) {
        doSomething(w);
    }
}
```

对列表创建深拷贝可防止原始列表中的底层更改影响正在进行的迭代。“由于克隆是线程私有的，在迭代期间没有其他线程可以修改它，从而消除了 ConcurrentModificationException 的可能性（克隆操作本身期间仍必须锁定集合）” [Goetz 2006a]。然而，此方法通常比其他技术更昂贵。还存在操作过时数据的风险，这可能影响代码的正确性。

## 合规解决方案（CopyOnWriteArrayList）

CopyOnWriteArrayList 数据结构通过对底层数组制作新副本来实现所有变更操作。它是完全线程安全的，并针对遍历操作远多于变更操作的情况进行了优化。请注意，对此类列表的遍历始终会看到迭代器（或增强 for 循环）创建时列表的状态；后续对列表的修改对正在进行的遍历不可见。因此，当列表变更频繁或新值应反映在正在进行的遍历时，此解决方案不合适。

```
List<Widget> widgetList = new CopyOnWriteArrayList<Widget>();

public void widgetOperation() {
    for (Widget w : widgetList) {
        doSomething(w);
    }
}
```

## 风险评估

在迭代集合时修改它会导致未定义行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MSC06-J | 低 | 可能 | 中等 | P4 | L3 |

### 自动检测

某些静态分析工具可以检测在迭代器的源容器被修改后仍在使用迭代器的情况。

### 相关漏洞

Apache Harmony 错误 HARMONY-6236 记录了在给定并发集合作为输入时 ArrayList 出现故障的情况。

## 参考文献

- [API 2006] 类 ConcurrentModificationException
- [SDN 2011] Sun 错误数据库，错误 ID 6687277
- [Goetz 2006a] 5.1.2. 迭代器和 ConcurrentModificationException

## MSC07-J. 防止单例对象多次实例化

Gamma 等人的开创性著作 [Gamma 1995] 简洁地描述了单例设计模式的意图：

> > 确保一个类只有一个实例，并提供访问它的全局访问点。

由于只有一个 Singleton 实例，“Singleton 的任何实例字段在每个类中只出现一次，就像静态字段一样。单例通常控制对数据库连接或套接字等资源的访问” [Fox 2001]。单例的其他应用包括维护性能统计信息、系统监控和日志记录、实现打印机缓冲器，甚至确保同一时间只播放一个音频文件。仅包含静态方法的类是单例模式的良好候选者。

单例模式通常使用封装私有静态类字段的类的单个实例。可以使用延迟初始化创建该实例，这意味着实例不是在类加载时创建，而是在首次使用时创建。

