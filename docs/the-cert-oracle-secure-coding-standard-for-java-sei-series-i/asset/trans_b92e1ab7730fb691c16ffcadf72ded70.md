

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET11-J | 低 | 可能 | 高 | P2 | L3 |

### 自动化检测

可用的某些静态分析工具可以检测 compareTo() 方法从非常量字段读取的情况。如果非常量字段被修改，compareTo() 的值可能会发生变化，这可能会破坏程序不变式。

## 参考文献

- [API 2006] java.util.Interface Set<E> 和 java.util.Interface Map<K,V>

## MET12-J. 不要使用 finalizers

垃圾回收器在确定对象不可达但回收对象存储之前，会调用对象的终结器方法。执行终结器提供了一个机会，用于释放诸如打开的流、文件和网络连接等资源，这些资源可能无法通过垃圾回收器的正常操作自动释放。

与终结器相关的问题足够多，足以将其使用限制在特殊条件下：

- 终结器必须执行的时间没有固定时间，因为这取决于 JVM。唯一的保证是，任何执行的终结器方法都会在相关对象变得不可达之后（在垃圾回收的第一个周期中检测到）的某个时间点执行，并在垃圾回收器回收相关对象的存储之前（在垃圾回收器的第二个周期中）的某个时间点执行。对象的终结器执行可能在对象变得不可达之后被任意长时间延迟。因此，在对象的 finalize() 方法中调用关键时间功能（例如关闭文件句柄）是有问题的。

- JVM 可能在未对某些或所有不可达对象调用终结器的情况下终止。因此，从终结器方法更新关键持久状态的尝试可能会在没有警告的情况下失败。同样，Java 没有任何保证终结器会在进程终止时执行。System.gc()、System.runFinalization()、System.runFinalizersOnExit() 和 Runtime.runFinalizersOnExit() 等方法要么缺乏此类保证，要么因为缺乏安全性和潜在死锁风险而已被弃用。

- 根据 Java 语言规范，§12.6.2，“终结器调用无序” [JLS 2005]：

Java 编程语言对 finalize() 方法调用不施加任何顺序。终结器 [不同对象的] 可以以任何顺序调用，甚至可以并发调用。

一个后果是，运行缓慢的终结器可能会延迟队列中其他终结器的执行。此外，缺乏保证的顺序会导致维护所需程序不变式时出现重大困难。

- 终结化期间抛出的未捕获异常会被忽略。当在终结器中抛出的异常传播超出 finalize() 方法时，进程本身会立即停止，因此无法实现其唯一目的。这种终结化过程的终止可能会也可能不会阻止所有后续终结化的执行。Java 语言规范未定义此行为，将其留给各个实现。

- 导致内存泄漏的编码错误可能导致对象错误地保持可达状态；因此，它们的终结器永远不会被调用。

- 程序员可能会在 finalize() 方法中无意中复活对象的引用。当这种情况发生时，垃圾回收器必须再次确定对象是否可以释放。此外，因为 finalize() 方法已经执行过一次，垃圾回收器无法再次调用它。

- 垃圾回收通常取决于内存的可用性和使用情况，而不是取决于其他特定资源的稀缺性。因此，当内存充足时，即使存在一个可以在执行时释放稀缺资源的终结器，稀缺资源仍可能被耗尽。有关正确处理稀缺资源的更多详细信息，请参见规则 FIO04-J 和 TPS00-J。

- 终结器有助于垃圾回收是一个常见的误解。相反，它们会增加垃圾回收时间并引入空间开销。终结器通过延长许多对象的生存期，干扰现代分代垃圾回收器的操作。编程不当的终结器还可能尝试终结可达对象，这总是适得其反，并可能违反程序不变式。

- 即使程序的其余部分是单线程的，使用终结器也可能引入同步问题。finalize() 方法由垃圾回收器从其选择的一个或多个线程中调用；这些线程通常与 main() 线程不同，尽管不保证此属性。当需要终结器时，任何所需的清理数据结构都必须受到并发访问的保护。有关更多信息，请参见 Hans J. Boehm 的 JavaOne 演示文稿 [Boehm 2005]。

- 在终结器中使用锁或其他基于同步的机制可能会导致死锁或饥饿。这种可能性之所以存在，是因为无法保证或控制终结器的调用顺序或特定执行线程。

由于这些问题，新类中不得使用终结器。

### 不符合规范的代码示例（超类 finalizer()）

使用终结器的超类会对其扩展类施加额外约束。考虑 JDK 1.5 及更早版本中的一个示例。以下不符合规范的代码示例分配了一个 16MB 缓冲区，用于支持 Swing `JFrame` 对象。虽然 `JFrame` API 缺少 `finalize()` 方法，但 `JFrame` 扩展了 `AWT.Frame`，后者确实有一个 `finalize()` 方法。当 `MyFrame` 对象变得不可达时，垃圾回收器无法回收字节缓冲区的存储，因为继承的 `finalize()` 方法中的代码可能引用它。因此，字节缓冲区必须持续 *至少* 直到类 `MyFrame` 的继承 `finalize()` 方法完成执行，并且在下一个垃圾回收周期之前无法回收。

```
class MyFrame extends JFrame {
 private byte[] buffer = new byte[16 * 1024 * 1024];
 // persists for at least two GC cycles
 }
```

### 符合规范的解决方案（超类 finalizer()）

当超类定义 `finalize()` 方法时，请确保将可以立即垃圾回收的对象与必须依赖终结器的对象解耦。此符合规范的解决方案确保，一旦对象变得不可达，缓冲区即可被回收。

```
class MyFrame {
 private JFrame frame;
 private byte[] buffer = new byte[16 * 1024 * 1024]; // now decoupled
 }
```

### 不符合规范的代码示例（System.runFinalizersOnExit()）

此不符合规范的代码示例使用 System.runFinalizersOnExit() 方法来模拟垃圾回收运行。请注意，由于线程安全问题，此方法已被弃用；请参见规则 MET02-J。

根据 Java API [API 2006] 类 System 的 runFinalizersOnExit() 方法文档：

启用或禁用退出时的终结化；这样做指定，所有具有尚未自动调用的终结器的对象的终结器都将在 Java 运行时退出之前运行。默认情况下，退出时的终结化处于禁用状态。

类 SubClass 重写了受保护的 finalize() 方法并执行清理活动。可疑的是，它调用 super.finalize() 以确保其超类也被终结。毫无戒心的 BaseClass 调用 doLogic() 方法，该方法恰好在 SubClass 中被重写。这会复活对 SubClass 的引用，这不仅阻止其被垃圾回收，还阻止其调用终结器以关闭由所调用方法可能分配的新资源。如规则 MET05-J 中详细所述，如果子类的终结器已终止关键资源，则从超类调用其方法可能会导致观察到关键对象处于不一致状态。在某些情况下，这可能导致 NullPointerException。

```
class BaseClass {
    protected void finalize() throws Throwable {
        System.out.println("Superclass finalize!");
        doLogic();
    }
}

public void doLogic() throws Throwable {
    System.out.println("This is super-class!");
}

class SubClass extends BaseClass {
    private Date d; // mutable instance field

    protected SubClass() {
        d = new Date();
    }

    protected void finalize() throws Throwable {
        System.out.println("Subclass finalize!");
        try {
```

