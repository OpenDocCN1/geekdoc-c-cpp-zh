

### 风险评估

启动线程不正确可能导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| THI00-J | 低 | 可能 | 中等 | P4 | L3 |

### 自动化检测

对 Thread.run() 方法直接调用的自动化检测很简单。对允许的特定调用进行可靠的自动化判定可能不可行。启发式方法可能有用。

### 相关指南

- MITRE CWE CWE-572. 调用 Thread.run() 而不是 start()

### 参考文献

- [API 2006] 接口 Runnable 和类 Thread

## THI01-J. 不要调用 ThreadGroup 方法

Java 中的每个线程在创建时都会被分配到一个线程组。这些组由 java.lang.ThreadGroup 类实现。当未显式指定线程组名称时，Java 虚拟机 (JVM) 会分配主默认组 [Tutorials 2008]。ThreadGroup 类的便捷方法可用于一次性操作属于某个线程组的所有线程。例如，ThreadGroup.interrupt() 方法会中断线程组中的所有线程。线程组还通过将线程限制在组内，使其避免与其他组中的线程干扰，从而帮助加强分层安全性 [JavaThreads 2004]。

尽管线程组有助于保持线程有序，但程序员很少从中受益，因为 ThreadGroup 类的许多方法已被弃用（例如，allowThreadSuspend()、resume()、stop() 和 suspend()）。此外，许多未弃用的方法已过时，因为它们提供的理想功能很少。具有讽刺意味的是，少数 ThreadGroup 方法甚至不是线程安全的 [Bloch 2001]。

不安全但未弃用的方法包括

- ThreadGroup.activeCount()

根据 Java API，activeCount() 方法 [API 2006]：

返回该线程组中活动线程数量的估计值。

此方法常用作线程枚举的前置步骤。从未启动的线程仍然驻留在线程组中，并被视为活动线程。活动计数也受某些系统线程存在与否的影响 [API 2006]。因此，activeCount() 方法可能无法反映线程组中实际运行的任务数量。

- ThreadGroup.enumerate()

根据 Java API，ThreadGroup 类文档 [API 2006]：

> [enumerate() 方法] 将该线程组及其子组中的每个活动线程复制到指定数组中。应用程序应使用 activeCount 方法来估计数组应有多大。如果数组太短无法容纳所有线程，则多余的线程将被静默忽略。

使用 ThreadGroup API 关闭线程也存在陷阱。因为 stop() 方法已被弃用，程序需要替代方法来停止线程。根据《Java 编程语言》[JPL 2006]：

> 一种方法是，启动终止的线程加入其他线程，从而知道这些线程何时终止。但是，应用程序可能需要维护其创建的线程列表，因为仅仅检查 ThreadGroup 可能会返回不会终止且 join 不会返回的库线程。

Executor 框架为管理线程的逻辑分组提供了更好的 API，并为处理关闭和线程异常提供了安全设施 [Bloch 2008]。因此，程序不得调用 ThreadGroup 方法。

### 不符合规范的代码示例

此不符合规范的代码示例包含一个 NetworkHandler 类，该类维护一个控制器线程。控制器线程将每个新请求委派给工作线程。为了演示本示例中的竞态条件，控制器线程通过从其 run() 方法依次启动三个线程来处理三个请求。所有线程都定义为属于 Chief 线程组。

```
final class HandleRequest implements Runnable {
public void run() {
// Do something
}
}
```

```java
public final class NetworkHandler implements Runnable {
private static ThreadGroup tg = new ThreadGroup("Chief");

@Override public void run() {
new Thread(tg, new HandleRequest(), "thread1").start();
new Thread(tg, new HandleRequest(), "thread2").start();
new Thread(tg, new HandleRequest(), "thread3").start();
}

public static void printActiveCount(int point) {
System.out.println("Active Threads in Thread Group " + tg.getName() +
" at point(" + point + ")." + " " + tg.activeCount());
}

public static void printEnumeratedThreads(Thread[] ta, int len) {
System.out.println("Enumerating all threads...");
for (int i = 0; i < len; i++) {
System.out.println("Thread " + i + " = " + ta[i].getName());
}
}

public static void main(String[] args) throws InterruptedException {
// Start thread controller
Thread thread = new Thread(tg, new NetworkHandler(), "controller");
thread.start();

// Gets the active count (insecure)
Thread[] ta = new Thread[tg.activeCount()];

printActiveCount(1); // P1
// Delay to demonstrate TOCTOU condition (race window)
Thread.sleep(1000);
// P2: the thread count changes as new threads are initiated
printActiveCount(2);
// Incorrectly uses the (now stale) thread count obtained at P1
int n = tg.enumerate(ta);
// Silently ignores newly initiated threads
printEnumeratedThreads(ta, n); // (between P1 and P2)

// This code destroys the thread group if it does
// not have any live threads
for (Thread thr : ta) {
thr.interrupt();
while(thr.isAlive());
}
tg.destroy();
}
}
```

此实现包含时间检查-时间使用（TOCTOU）漏洞，因为它在不确保原子性的情况下获取计数并枚举列表。如果在 main() 方法中调用 activeCount() 之后、调用 enumerate() 之前发生一个或多个新请求，则组中的线程总数会增加，但枚举列表 ta 只会包含初始数量，即两个线程引用：main 和 controller。因此，程序将无法计入 Chief 线程组中新启动的线程。

对 ta 数组的任何后续使用都不安全。例如，调用 destroy() 方法销毁线程组及其子组将无法按预期工作。调用 destroy() 的前提条件是线程组必须为空且没有正在执行的线程。代码试图通过中断线程组中的每个线程来符合前提条件。但是，在调用 destroy() 方法时，线程组不会为空，从而抛出 java.lang.IllegalThreadStateException。

### 符合规范的解决方案

此符合规范的解决方案使用固定线程池而不是 ThreadGroup 来分组其三个任务。java.util.concurrent.ExecutorService 接口提供用于管理线程池的方法。尽管该接口缺少查找活跃执行线程数量或枚举线程的方法，但逻辑分组有助于控制整个组的行为。例如，调用 shutdownPool() 方法会终止特定线程池所属的所有线程。

```java
public final class NetworkHandler {
    private final ExecutorService executor;
    NetworkHandler(int poolSize) {
        this.executor = Executors.newFixedThreadPool(poolSize);
    }
    public void startThreads() {
        for (int i = 0; i < 3; i++) {
            executor.execute(new HandleRequest());
        }
    }
    public void shutdownPool() {
        executor.shutdown();
    }
    public static void main(String[] args) {
        NetworkHandler nh = new NetworkHandler(3);
        nh.startThreads();
        nh.shutdownPool();
    }
}
```

在 Java SE 5.0 之前，需要在单独线程中捕获未捕获异常的应用程序必须扩展 ThreadGroup 类，因为这是提供所需功能的唯一直接方法。具体来说，应用程序的 UncaughtExceptionHandler 只能通过子类化 ThreadGroup 来控制。在较新版本的 Java 中，UncaughtExceptionHandler 使用由 Thread 类封装的接口按线程基础进行维护。因此，ThreadGroup 类提供的独特功能很少 [Goetz 2006a]，[Bloch 2008]。有关在线程池中使用未捕获异常处理程序的更多信息，请参阅 TPS03-J。

### 风险评估

使用 ThreadGroup API 可能导致竞态条件、内存泄漏和对象状态不一致。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| THI01-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [API 2006] 方法 activeCount 和 enumerate；类 ThreadGroup 和 Thread
- [Bloch 2001] 第 53 条。避免使用线程组
- [Bloch 2008] 第 73 条。避免使用线程组
- [Goetz 2006a] 第 7.3.1 节，未捕获异常处理程序
- [JavaThreads 2004] 第 13.1 节，ThreadGroups
- [JPL 2006] 第 23.3.3 节，关闭策略
- [SDN 2006] Bug ID 4089701 和 4229558
- [Tutorials 2008]

## THI02-J. 通知所有等待线程而非单个线程

调用 Object.wait() 的线程期望在其条件谓词变为真时醒来并恢复执行。为了符合 THI03-J，等待线程在接收到通知时必须测试其条件谓词，如果谓词为假，则必须恢复等待。

