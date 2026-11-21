# 多线程和并发：面试问题与答案，助力你的Java职业生涯





![](img/d1246458559a6a04be99a67bb619c297_0_0.png)





## 前言

并发对开发者来说始终是一个挑战，编写并发程序可能极其困难。

引入并发时，系统复杂度会显著增加，且存在许多潜在的问题。

然而，编写健壮并发程序的能力是开发者工具箱中的一大利器，有助于构建复杂的企业级应用程序。

在本指南中，我们将讨论可用于编程面试的不同类型问题，以评估候选人对并发和多线程的理解。

这些问题不仅限于Java，还围绕通用编程原则展开。

## 关于作者

Martin是一名拥有10多年软件开发经验的软件工程师。他参与过各种软件项目中的应用开发不同职位，项目范围从可重用软件组件、移动应用，一直到厚客户端GUI项目，乃至具有实时要求的大规模集群企业级应用程序。

Martin获得计算机科学文凭毕业后，曾为跨国保险公司担任Java开发人员和顾问。后来，他为能源市场公司设计并实现了Web应用程序和厚客户端应用程序。目前，Martin在Java EE领域为一家跨国公司工作，日常工作涉及大规模大数据系统。

他目前的兴趣包括Java EE、侧重于HTML5和性能优化的Web应用程序。有空时，他参与开源项目，其中一些可以在这个GitHub账户中找到。Martin在Martin's Developer World上写博客。

## 第1章

### 多线程问题

### 1.1 我们如何理解并发一词？

并发是指程序同时执行多个计算的能力。这可以通过将计算分布在机器的可用CPU核心上，甚至同一网络内的不同机器上来实现。

### 1.2 进程和线程有什么区别？

进程是操作系统提供的执行环境，拥有自己的一组私有资源（例如内存、打开的文件等）。与进程不同，线程存在于进程内，并与进程的其他线程共享其资源（内存、打开的文件等）。不同线程之间共享资源的能力使得线程更适合对性能有显著要求的任务。

### 1.3 在Java中，什么是进程和线程？

在Java中，进程对应于正在运行的Java虚拟机（JVM），而线程存在于JVM内，并可由Java应用程序在运行时动态创建和停止。

### 1.4 什么是调度器？

调度器是调度算法的实现，用于管理进程和线程对处理器或某些I/O通道等有限资源的访问。大多数调度算法的目标是为可用进程/线程提供某种负载均衡，以保证每个进程/线程都能获得适当的时间段来独占访问请求的资源。

### 1.5 一个Java程序至少有多少个线程？

每个Java程序都在主线程中执行；因此每个Java应用程序至少有一个线程。

### 1.6 Java应用程序如何访问当前线程？

可通过调用JDK类`java.lang.Thread`的静态方法`currentThread()`来访问当前线程：

```
public class MainThread {
    public static void main(String[] args) {
        long id = Thread.currentThread().getId();
        String name = Thread.currentThread().getName();
        ...
    }
}
```

### 1.7 每个Java线程有哪些属性？

每个Java线程都有以下属性：

- 一个在JVM内唯一的long类型标识符
- 一个String类型的名称
- 一个int类型的优先级
- 一个`java.lang.Thread.State`类型的状态
- 线程所属的线程组

### 1.8 线程组的用途是什么？

每个线程都属于一个线程组。JDK类`java.lang.ThreadGroup`提供了一些方法来处理整个线程组。使用这些方法，我们可以例如中断组中的所有线程或设置它们的最大优先级。

### 1.9 线程可以有哪些状态，每个状态的含义是什么？

- **NEW**: 尚未启动的线程处于此状态。
- **RUNNABLE**: 在Java虚拟机中执行的线程处于此状态。
- **BLOCKED**: 正在阻塞等待监视器锁的线程处于此状态。
- **WAITING**: 无限期等待另一个线程执行特定操作的线程处于此状态。
- **TIMED_WAITING**: 等待另一个线程在指定等待时间内执行操作的线程处于此状态。
- **TERMINATED**: 已退出的线程处于此状态。

### 1.10 如何设置线程的优先级？

线程的优先级通过使用方法`setPriority(int)`来设置。要将优先级设置为最大值，我们使用常量`Thread.MAX_PRIORITY`；要将其设置为最小值，我们使用常量`Thread.MIN_PRIORITY`，因为这些值在不同JVM实现之间可能不同。

### 1.11 在Java中如何创建线程？

在Java中，基本上有两种创建线程的方法。

第一种是编写一个扩展JDK类java.lang.Thread的类并调用其start()方法：

```
public class MyThread extends Thread {
    public MyThread(String name) {
        super(name);
    }

    @Override
    public void run() {
        System.out.println("Executing thread "+Thread.currentThread().getName());
    }

    public static void main(String[] args) throws InterruptedException {
        MyThread myThread = new MyThread("myThread");
        myThread.start();
    }
}
```

第二种是实现接口java.lang.Runnable，并将此实现作为参数传递给java.lang.Thread的构造函数：

```
public class MyRunnable implements Runnable {
    public void run() {
        System.out.println("Executing thread "+Thread.currentThread().getName());
    }

    public static void main(String[] args) throws InterruptedException {
        Thread myThread = new Thread(new MyRunnable(), "myRunnable");
        myThread.start();
    }
}
```

### 1.12 在Java中如何停止线程？

要停止一个线程，可以使用一个volatile引用指向当前线程，其他线程可以将其设置为null，以指示当前线程应停止执行：

```
private static class MyStopThread extends Thread {
    private volatile Thread stopIndicator;

    public void start() {
        stopIndicator = new Thread(this);
        stopIndicator.start();
    }

    public void stopThread() {
        stopIndicator = null;
    }

    @Override
    public void run() {
        Thread thisThread = Thread.currentThread();
        while(thisThread == stopIndicator) {
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
            }
        }
    }
}
```

### 1.13 为什么不应该通过调用其stop()方法来停止线程？

不应使用java.lang.Thread已弃用的stop()方法来停止线程，因为调用此方法会导致线程解锁其已获取的所有监视器。如果由某个释放的锁保护的对象处于不一致状态，该状态将对所有其他线程可见。当其他线程操作这个不一致对象时，这可能导致任意行为。

### 1.14 是否可以启动线程两次？

不可以，在通过调用start()方法启动线程后，再次调用start()会抛出IllegalThreadStateException。

### 1.15 以下代码的输出是什么？

```
public class MultiThreading {
    private static class MyThread extends Thread {
        public MyThread(String name) {
            super(name);
        }

        @Override
        public void run() {
            System.out.println(Thread.currentThread().getName());
        }
    }

    public static void main(String[] args) {
        MyThread myThread = new MyThread("myThread");
        myThread.run();
    }
}
```

上述代码输出"main"而不是"myThread"。如main()方法第二行所示，我们错误地调用了run()方法而不是start()。因此，没有启动新线程，而是run()方法在主线程中执行。

### 1.16 什么是守护线程？

守护线程是指JVM在决定是否停止时不评估其执行状态的线程。当所有用户线程（与守护线程相对）终止时，JVM停止。因此，守护线程可用于实现例如监控功能，因为一旦所有用户线程停止，JVM就会停止该线程：


```java
public class Example {
    private static class MyDaemonThread extends Thread {
        public MyDaemonThread() {
            setDaemon(true);
        }

        @Override
        public void run() {
            while (true) {
                try {
                    Thread.sleep(1);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread thread = new MyDaemonThread();
        thread.start();
    }
}
```

上述示例应用程序会终止，即使守护线程仍在其无限 while 循环中运行。

### 1.17 启动后能否将普通用户线程转换为守护线程？

用户线程一旦启动，就无法转换为守护线程。在已运行的线程实例上调用方法 `thread.setDaemon( true)` 会导致 `IllegalThreadStateException`。

### 1.18 什么是忙等待？

忙等待是指通过执行一些主动计算来等待事件的实现，这些计算会让线程/进程占用处理器，尽管调度器本可以将其移除。忙等待的一个示例是在循环中反复确定当前时间，直到达到某个时间点为止，从而消耗等待时间：

```java
Thread thread = new Thread(new Runnable() {
    @Override
    public void run() {
        long millisToStop = System.currentTimeMillis() + 5000;
        long currentTimeMillis = System.currentTimeMillis();
        while (millisToStop > currentTimeMillis) {
            currentTimeMillis = System.currentTimeMillis();
        }
    }
});
```

### 1.19 如何防止忙等待？

防止忙等待的一种方法是让当前线程休眠指定的时间。可以通过调用方法 `java.lang.Thread.sleep(long)` 并将要休眠的毫秒数作为参数来实现。

### 1.20 可以使用 Thread.sleep() 进行实时处理吗？

传递给 Thread.sleep(long) 调用的毫秒数仅是对调度器的一个指示，表明当前线程在多长时间内不需要执行。调度器可能会根据实际实现，在早几毫秒或晚几毫秒后再次让线程执行。因此，不应将 Thread.sleep() 的调用用于实时处理。

### 1.21 如何唤醒使用 Thread.sleep() 休眠过的线程？

java.lang.Thread 的 interrupt() 方法会中断休眠中的线程。通过调用 Thread.sleep() 休眠的被中断线程会因 InterruptedException 被唤醒：

```java
public class InterruptExample implements Runnable {

    public void run() {
        try {
            Thread.sleep(Long.MAX_VALUE);
        } catch (InterruptedException e) {
            System.out.println("" + Thread.currentThread().getName() + ""
                    + "Interrupted by exception!");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread myThread = new Thread(new InterruptExample(), "myThread");
        myThread.start();

        System.out.println("" + Thread.currentThread().getName() + " Sleeping in main "
                + "for 5s...");
        Thread.sleep(5000);

        System.out.println("" + Thread.currentThread().getName() + " Interrupting "
                + "myThread");
        myThread.interrupt();
    }
}
```

### 1.22 线程如何查询自己是否已被中断？

如果线程不在会抛出 InterruptedException 的方法（如 Thread.sleep()）中，线程可以通过调用静态方法 Thread.interrupted() 或其从 java.lang.Thread 继承的 isInterrupted() 方法来查询自己是否已被中断。

### 1.23 应如何处理 InterruptedException？

sleep() 和 join() 等方法会抛出 InterruptedException，以告知调用者另一个线程已中断当前线程。在大多数情况下，这是为了告诉当前线程停止其当前计算并意外结束。因此，通过捕获异常并仅将其记录到控制台或某个日志文件来忽略异常，通常不是处理此类异常的适当方式。此异常的问题在于，Runnable 接口的 run() 方法不允许 run() 抛出任何异常。因此，仅重新抛出它并无帮助。这意味着 run() 的实现必须自行处理此受检异常，这通常会导致它被捕获并忽略。

### 1.24 启动子线程后，如何在父线程中等待子线程终止？

等待线程终止是通过在线程的实例变量上调用 join() 方法来完成的：

```java
Thread thread = new Thread(new Runnable() {
    @Override
    public void run() {

    }
});
thread.start();
thread.join();
```

### 1.25 以下程序的输出是什么？

```java
public class MyThreads {

    private static class MyDaemonThread extends Thread {

        public MyDaemonThread() {
            setDaemon(true);
        }

        @Override
        public void run() {
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread thread = new MyDaemonThread();
        thread.start();
        thread.join();
        System.out.println(thread.isAlive());
    }
}
```

上述代码的输出是 "false"。尽管 MyDaemonThread 的实例是守护线程，但调用 join() 会导致主线程等待，直到守护线程执行完毕。因此，在线程实例上调用 isAlive() 会显示守护线程不再运行。

### 1.26 当未捕获异常离开 run() 方法时会发生什么？

可能会发生未检查异常从 run() 方法逃逸的情况。在这种情况下，线程会被 Java 虚拟机停止。可以通过注册实现 UncaughtExceptionHandler 接口的实例作为异常处理器来捕获此异常。

这可以通过调用静态方法 Thread.setDefaultUncaughtExceptionHandler(Thread.UncaughtExceptionHandler) 来完成，它告诉 JVM 在线程本身未注册特定处理器时使用提供的处理器；或者通过在线程实例本身上调用 setUncaughtExceptionHandler(Thread.UncaughtExceptionHandler) 来完成。

### 1.27 什么是关闭钩子？

关闭钩子是 JVM 关闭时执行的线程。可以通过在 Runtime 实例上调用 addShutdownHook(Runnable) 来注册它：

```java
Runtime.getRuntime().addShutdownHook(new Thread() {
 @Override
 public void run() {
 }
});
```

### 1.28 关键字 synchronized 用于什么目的？

当需要实现对资源（如某个静态值或文件引用）的独占访问时，操作该独占资源的代码可以用 synchronized 块包裹：

```java
synchronized (SynchronizedCounter.class) {
 counter++;
}
```

### 1.29 synchronized 方法获取哪种内置锁？

synchronized 方法会获取该方法所属对象的内置锁，并在方法返回时释放它。即使方法抛出异常，内置锁也会被释放。因此，synchronized 方法等同于以下代码：

```java
public void method() {
 synchronized(this) {
 ...
 }
}
```

### 1.30 构造函数可以同步吗？

不可以，构造函数不能同步。这会导致语法错误的原因是，只有构造线程才应该有权访问正在构造的对象。

### 1.31 原始值可以用作内置锁吗？

不可以，原始值不能用作内置锁。

### 1.32 内置锁是可重入的吗？

是的，内置锁可以被同一线程反复访问。否则，获取锁的代码就必须注意不要意外尝试获取它已经获取的锁。





### 1.33 我们如何理解原子操作？

原子操作是指要么完全执行，要么根本不执行的操作。

### 1.34 语句 c++ 是原子的吗？

不是，整数变量的递增包含多个操作。首先我们需要加载 c 的当前值，对其递增，然后最终将新值存回。执行此递增操作的当前线程可能在这三个步骤中的任何一个之间被中断，因此此操作不是原子的。

### 1.35 Java 中哪些操作是原子的？

Java 语言提供了一些基本的原子操作，因此可以用来确保并发线程始终看到相同的值：

- 对引用变量和基本类型变量（long 和 double 除外）的读写操作
- 对所有声明为 volatile 的变量的读写操作

### 1.36 以下实现是线程安全的吗？

```
public class DoubleCheckedSingleton {
    private DoubleCheckedSingleton instance = null;

    public DoubleCheckedSingleton getInstance() {
        if(instance == null) {
            synchronized (DoubleCheckedSingleton.class) {
                if(instance == null) {
                    instance = new DoubleCheckedSingleton();
                }
            }
        }
        return instance;
    }
}
```

上面的代码不是线程安全的。虽然它在同步块中再次检查 instance 的值（出于性能考虑），但 JIT 编译器可以重排字节码，使得对 instance 的引用在构造函数执行完毕之前就被设置。这意味着 getInstance() 方法返回的对象可能尚未完全初始化。要使代码线程安全，自 Java 5 起可以对 instance 变量使用关键字 volatile。标记为 volatile 的变量只有在对象的构造函数完全执行完毕后才会对其他线程可见。

### 1.37 我们如何理解死锁？

死锁是指两个（或多个）线程互相等待对方释放已锁定的资源，而自身又持有对方正在等待的资源的情况：线程 1：锁定资源 A，等待资源 B 线程 2：锁定资源 B，等待资源 A

### 1.38 死锁情况的要求是什么？

一般来说，可以识别出死锁的以下要求：

- 互斥：在任意时刻，某资源只能由一个线程访问。
- 资源持有：线程在持有一个资源的同时，试图获取另一个独占资源的锁。
- 不可抢占：没有机制可以在某个线程持有锁一段时间后释放该资源。
- 循环等待：运行时会出现一种情况，即两个（或多个）线程互相等待对方释放已锁定的资源。

### 1.39 有可能完全防止死锁吗？

为了防止死锁，必须消除死锁的一个（或多个）要求：

- 互斥：在某些情况下，可以通过使用乐观锁来防止互斥。
- 资源持有：当线程无法获取所有独占锁时，可以释放其所有独占锁。
- 不可抢占：为独占锁使用超时机制，在给定时间后释放锁。
- 循环等待：当所有线程以相同的顺序获取所有独占锁时，不会发生循环等待。

### 1.40 有可能实现死锁检测吗？

当所有独占锁被监控并建模为有向图时，死锁检测系统可以搜索两个互相等待对方释放已锁定资源的线程。然后可以通过某种异常强制等待线程释放另一个线程正在等待的锁。

### 1.41 什么是活锁？

活锁是指两个或多个线程通过响应由另一个线程引起的动作而相互阻塞的情况。与死锁不同，死锁中两个或多个线程处于某一特定状态等待，而参与活锁的线程会改变其状态，以阻止其常规工作的进展。例如，两个线程试图获取两个锁，但当无法获取第二个锁时，会释放已获取的锁。此时可能发生两个线程并发地尝试获取第一个锁的情况。由于只有一个线程成功，第二个线程可能成功获取第二个锁。现在两个线程各持有两个不同的锁，但由于两者都想要两个锁，它们会释放自己的锁并从头重试。这种情况可能一再发生。

### 1.42 我们如何理解线程饥饿？

低优先级线程获得的执行时间少于高优先级线程。当低优先级线程执行长时间计算时，可能发生这些线程无法获得足够时间按时完成计算的情况。它们似乎会“饿死”，因为高优先级线程抢走了它们的计算时间。

### 1.43 同步块会导致线程饥饿吗？

线程进入同步块的顺序未定义。因此，理论上可能发生当许多线程等待进入同步块时，某些线程需要比其他线程等待更长时间。因此，它们无法获得足够的计算时间来按时完成工作。

### 1.44 我们如何理解竞态条件这一术语？

竞态条件描述的是多线程实现的结果取决于参与线程的确切时序行为的情况。在大多数情况下，这种行为是不可取的，因此竞态条件一词也意味着由于缺少线程同步而导致的 bug 会引起不同的操作。竞态条件的一个简单示例是两个并发线程对整数变量进行递增。由于该操作包含多个非单一原子操作，可能发生两个线程读取并递增相同值的情况。在此并发递增后，整数变量的值不仅没有增加 2，而仅增加了 1。

### 1.45 我们如何理解公平锁？

公平锁在选择下一个通过屏障访问某些独占资源的线程时，会考虑线程的等待时间。Java SDK 提供了一个公平锁的示例实现：java.util.concurrent.locks.ReentrantLock。如果使用将布尔标志设置为 true 的构造函数，ReentrantLock 将访问权授予等待时间最长的线程。

### 1.46 每个对象从 java.lang.Object 继承的哪两个方法可用于实现简单的生产者/消费者场景？

当工作线程完成当前任务且新任务队列为空时，它可以通过获取队列对象的内置锁并调用 wait() 方法来释放处理器。该线程将由某个生产者线程唤醒，该生产者线程已向队列中放入新任务，并再次获取队列对象的相同内置锁，并在其上调用 notify()。

### 1.47 notify() 和 notifyAll() 有什么区别？

这两个方法都用于唤醒一个或多个通过调用 wait() 使自己进入睡眠的线程。notify() 仅唤醒一个等待线程，而 notifyAll() 唤醒所有等待线程。

### 1.48 如何确定通过调用 notify() 唤醒哪个线程？

如果多个线程在等待，则未指定调用 notify() 会唤醒哪些线程。因此，代码不应依赖于任何具体的 JVM 实现。

### 1.49 从某个队列实现中获取整数值的以下代码是否正确？

```
public Integer getNextInt() {
    Integer retVal = null;
    synchronized (queue) {
        try {
            while (queue.isEmpty()) {
                queue.wait();
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```





```
synchronized (queue) {
    retVal = queue.poll();
    if (retVal == null) {
        System.err.println("retVal is null");
        throw new IllegalStateException();
    }
    return retVal;
}
```

虽然上述代码使用队列作为对象监视器，但在多线程环境下它的行为不正确。原因在于它有两个独立的同步块。当两个线程在第6行被另一个调用notifyAll()的线程唤醒时，两个线程会一个接一个地进入第二个同步块。在这个第二个块中，队列现在只有一个新值，因此第二个线程将从空队列中poll并得到null作为返回值。

### 1.50 是否可以检查线程是否持有某个给定对象的监视器锁？

类java.lang.Thread提供了静态方法Thread.holdsLock(Object)，当且仅当当前线程持有方法调用中作为参数传入的对象的锁时，该方法返回true。

### 1.51 方法Thread.yield()有什么作用？

调用静态方法Thread.yield()会向调度器发出一个提示，表明当前线程愿意释放处理器。调度器可以自由地忽略这个提示。由于在调用Thread.yield()之后哪个线程将获得处理器尚未定义，甚至可能发生当前线程成为“下一个”要执行的线程的情况。

### 1.52 将对象实例从一个线程传递到另一个线程时需要考虑什么？

在线程之间传递对象时，需要注意这些对象不会同时被两个线程操作。一个示例是Map实现，其键/值对由两个并发线程修改。为了避免并发修改问题，可以将对象设计为不可变的。

### 1.53 实现不可变类需要遵循哪些规则？

- 所有字段都应为final和private。
- 不应有setter方法。
- 类本身应声明为final，以防止子类违反不可变性原则。
- 如果字段不是原始类型而是对另一个对象的引用：
  - 不应有直接将引用暴露给调用者的getter方法。
  - 不要更改被引用的对象（或者至少更改这些引用对对象的客户端不可见）。

### 1.54 类 java.lang.ThreadLocal的用途是什么？

由于内存在不同线程之间共享，ThreadLocal提供了一种为每个线程分别存储和检索值的方式。ThreadLocal的实现为每个线程独立地存储和检索值，这样当线程A在同一个ThreadLocal实例中存储值A1，线程B存储值B1时，线程A稍后从该ThreadLocal实例中检索值A1，线程B检索值B1。

### 1.55 java.lang.ThreadLocal的可能用例有哪些？

ThreadLocal的实例可用于在整个应用程序中传输信息，而无需在方法之间传递此信息。示例是在ThreadLocal实例中传输安全/登录信息，以便每个方法都可以访问。另一个用例是传输事务信息或一般来说，所有方法都应可访问而无需在方法之间传递的对象。

### 1.56 通过使用多线程是否可以提高应用程序的性能？请举一些例子。

如果有多个CPU核心可用，并且可以在可用的CPU核心上并行化计算，那么通过多线程可以提高应用程序的性能。一个示例是需要缩放本地目录结构中存储的所有图像的应用程序。与其一个接一个地遍历所有图像，不如生产者/消费者实现可以使用单个线程扫描目录结构，并使用一组工作线程执行实际的缩放操作。另一个示例是镜像某个网页的应用程序。与其一个接一个地加载HTML页面，不如生产者线程可以解析第一个HTML页面并将找到的链接发布到队列中。工作线程监视队列并加载解析器找到的网页。在工作线程等待页面完全加载期间，其他线程可以使用CPU来解析已加载的页面并发出新请求。

### 1.57 我们对可扩展性一词的理解是什么？

可扩展性是指程序通过添加更多资源来提高性能的能力。

### 1.58 是否可以通过使用多个处理器来计算应用程序的理论最大加速比？

Amdahl定律提供了一个公式，用于通过向应用程序提供多个处理器来计算理论最大加速比。理论加速比按S(n) = 1 / (B + (1-B) / n)计算，其中n表示处理器数量，B表示程序中无法并行执行的部分所占的比例。当n趋向于无穷大时，项(1-B) / n趋向于零。因此，在这种情况下公式可以简化为1 / B。正如我们所看到的，理论最大加速比与必须串行执行的部分所占比例成反比。这意味着这个比例越低，可以实现的理论加速比就越多。

### 1.59 我们对锁竞争的理解是什么？

当两个或多个线程竞争获取锁时，就会发生锁竞争。调度器必须决定是让等待的线程休眠并执行上下文切换以让另一个线程占用CPU，还是让等待线程忙等更高效。这两种方式都会给处于劣势的线程引入空闲时间。

### 1.60 哪些技术有助于减少锁竞争？

在某些情况下，可以通过应用以下一种技术来减少锁竞争：

- 减小锁的作用域。
- 减少某个锁被获取的次数（锁分割）。
- 使用硬件支持的乐观锁操作代替同步。
- 尽可能避免同步。
- 避免对象池。

### 1.61 可以将以下代码应用哪种减少锁竞争的技术？

```
synchronized (map) {
    UUID randomUUID = UUID.randomUUID();
    Integer value = Integer.valueOf(42);
    String key = randomUUID.toString();
    map.put(key, value);
}
```

上述代码在同步块中执行随机UUID的计算和将字面量42转换为Integer对象的操作，尽管这两行代码对当前线程是局部的且不影响其他线程。因此可以将它们移出同步块：

```
UUID randomUUID = UUID.randomUUID();
Integer value = Integer.valueOf(42);
String key = randomUUID.toString();
synchronized (map) {
    map.put(key, value);
}
```

### 1.62 通过示例解释锁分割技术。

当一个锁用于同步对同一应用程序不同方面的访问时，锁分割可能是减少锁竞争的一种方法。假设我们有一个类，用于计算应用程序的一些统计数据。这个类的第一个版本在每个方法签名中使用synchronized关键字，以防止多个并发线程损坏内部状态。这也意味着每个方法调用都可能导致锁竞争，因为其他线程可能同时尝试获取同一个锁。但是，有可能将对象实例上的锁拆分为每个方法中每种统计数据类型的几个较小的锁。因此，尝试递增统计数据D1的线程T1不必等待锁，而线程T2同时更新数据D2。

### 1.63 JDK 类 ReadWriteLock使用哪种减少锁竞争的技术？

SDK类ReadWriteLock利用这样一个事实：当没有其他线程尝试更新值时，并发线程在读取值时不需要获取锁。这是通过一对锁实现的，一个用于只读操作，一个用于写操作。虽然只读锁可以由多个线程获取，但实现保证在释放写锁后，所有读取操作都能看到更新后的值。





### 1.64 我们如何理解锁分段（lock striping）？

与锁分割（lock splitting）不同，锁分割为应用程序的不同方面引入不同的锁，而锁分段使用多个锁来保护同一数据结构的不同部分。这种技术的一个例子是 JDK java.util.concurrent 包中的类 ConcurrentHashMap。该 Map 实现内部使用不同的桶来存储其值。桶由值的键选择。ConcurrentHashMap 现在使用不同的锁来保护不同的哈希桶。因此，一个试图访问第一个哈希桶的线程可以获取该桶的锁，而另一个线程可以同时访问第二个桶。与同步版本的 HashMap 相比，当不同线程在不同桶上工作时，这种技术可以提高性能。

### 1.65 我们如何理解 CAS 操作？

CAS 代表 compare-and-swap，意味着处理器提供一条独立指令，仅在提供的值等于当前值时才更新寄存器的值。CAS 操作可用于避免同步，因为线程可以通过向 CAS 操作提供当前值和新值来尝试更新值。如果另一个线程在此期间已更新该值，则线程的值不等于当前值，更新操作失败。然后线程读取新值并重试。这样一来，必要的同步就被乐观自旋等待所取代。

### 1.66 哪些 Java 类使用 CAS 操作？

java.util.concurrent.atomic 包中的 SDK 类（如 AtomicInteger 或 AtomicBoolean）内部使用 CAS 操作来实现并发递增。

```
public class CounterAtomic {
    private AtomicLong counter = new AtomicLong();

    public void increment() {
        counter.incrementAndGet();
    }

    public long get() {
        return counter.get();
    }
}
```

### 1.67 请举例说明为什么单线程应用程序的性能改进可能导致多线程应用程序的性能下降。

此类优化的一个突出示例是：List 实现将元素数量作为单独变量保存。这提高了单线程应用程序的性能，因为 size() 操作不需要遍历所有元素，而可以直接返回当前元素数量。在多线程应用程序中，额外的计数器必须由锁保护，因为多个并发线程可能向列表中插入元素。当列表的更新次数多于 size() 操作的调用次数时，这个额外的锁可能会带来性能开销。

### 1.68 对象池是否总能提升多线程应用程序的性能？

对象池通过池化对象来避免创建新对象，可以提高单线程应用程序的性能，因为对象创建的开销被从池中请求新对象所取代。在多线程应用程序中，此类对象池必须对池进行同步访问，锁竞争的额外成本可能会超过节省的新对象构建和垃圾回收成本。因此，对象池可能并不总能提升多线程应用程序的整体性能。

### 1.69 接口 Executor 和 ExecutorService 之间有什么关系？

接口 Executor 只定义一个方法：execute(Runnable)。该接口的实现必须在将来的某个时间执行给定的 Runnable 实例。ExecutorService 接口是 Executor 接口的扩展，提供了额外方法来关闭底层实现、等待所有提交任务的终止，并允许提交 Callable 实例。

### 1.70 当向队列已满的 ExecutorService 实例提交新任务时会发生什么？

正如 submit() 方法签名所示，ExecutorService 实现应抛出 RejectedExecutionException。

### 1.71 什么是 ScheduledExecutorService？

接口 ScheduledExecutorService 扩展了 ExecutorService 接口，并添加了方法，允许向底层实现提交应在给定时间点执行的新任务。有两种方法用于调度一次性任务，两种方法用于创建和执行周期性任务。

### 1.72 你知道一种简单的方法来构建一个包含 5 个线程的线程池，用于执行返回值的某些任务吗？

SDK 提供了工厂和实用工具类 Executors，其静态方法 newFixedThreadPool(int nThreads) 允许创建具有固定线程数的线程池（MyCallable 的实现已省略）：

```
public static void main(String[] args) throws InterruptedException, ExecutionException {
    ExecutorService executorService = Executors.newFixedThreadPool(5);
    Future<Integer>[] futures = new Future[5];
    for (int i = 0; i < futures.length; i++) {
        futures[i] = executorService.submit(new MyCallable());
    }
    for (int i = 0; i < futures.length; i++) {
        Integer retVal = futures[i].get();
        System.out.println(retVal);
    }
    executorService.shutdown();
}
```

### 1.73 接口 Runnable 和 Callable 之间有什么区别？

接口 Runnable 定义不带返回值的 run() 方法，而接口 Callable 允许 run() 方法返回值并抛出异常。

### 1.74 类 java.util.concurrent.Future 的用例有哪些？

java.util.concurrent.Future 类的实例用于表示异步计算的结果，这些结果无法立即获得。因此，该类提供方法来检查异步计算是否完成、取消任务以及获取实际结果。后者可通过提供的两个 get() 方法完成。第一个 get() 方法不带参数，并阻塞直到结果可用，而第二个 get() 方法带有超时参数，如果在给定时间内结果不可用，则方法调用返回。

### 1.75 HashMap 和 Hashtable 有什么区别，尤其是关于线程安全性？

Hashtable 的所有方法都是同步的。HashMap 实现则不是这种情况。因此，Hashtable 是线程安全的，而 HashMap 不是线程安全的。对于单线程应用程序，使用“较新”的 HashMap 实现因此更高效。

### 1.76 有没有一种简单的方法来创建 Collection、List 或 Map 的任意实现的同步实例？

实用工具类 Collections 提供了 synchronizedCollection(Collection)、synchronizedList(List) 和 synchronizedMap(Map) 方法，它们返回由给定实例支持的线程安全集合/列表/映射。

### 1.77 什么是信号量？

信号量是一种数据结构，用于维护一组必须由竞争线程获取的许可。因此，信号量可用于控制有多少线程同时访问临界区或资源。因此，java.util.concurrent.Semaphore 的构造函数将线程竞争的许可数作为第一个参数。对其 acquire() 方法的每次调用都尝试获取一个可用许可。不带任何参数的 acquire() 方法会阻塞，直到下一个许可可用。之后，当线程完成对关键资源的工作时，可以通过在 Semaphore 实例上调用 release() 方法来释放许可。

### 1.78 什么是 CountDownLatch？

SDK 类 CountDownLatch 提供了一种同步辅助工具，可用于实现此类场景：线程必须等待其他线程达到相同状态，以便所有线程都能启动。这是通过提供一个同步计数器来实现的，该计数器递减直到达到零值。一旦达到零值，CountDownLatch 实例就会让所有线程继续。这既可用于通过为计数器使用值 1 来让所有线程在给定时间点启动，也可用于等待若干线程完成。在后一种情况下，计数器初始化为线程数，每个完成工作的线程都将计数器减一。

### 1.79 CountDownLatch 和 CyclicBarrier 有什么区别？

两个 SDK 类在内部都维护一个由不同线程递减的计数器。线程等待直到内部计数器达到零值，然后继续。但与 CountDownLatch 不同，CyclicBarrier 类在值达到零值后会将内部值重置回初始值。正如名称所示，CyclicBarrier 实例因此可用于实现线程需要反复相互等待的用例。





### 1.80 使用 Fork/Join 框架可以解决什么类型的任务？

Fork/Join 框架的基类 java.util.concurrent.ForkJoinPool 基本上是一个线程池，用于执行 java.util.concurrent.ForkJoinTask 的实例。类 ForkJoinTask 提供了两个方法 fork() 和 join()。而 fork() 用于启动任务的异步执行，方法 join() 用于等待计算结果。因此，Fork/Join 框架可用于实现分治算法，其中更复杂的问题被分解为若干个更小、更容易解决的问题。

### 1.81 是否可以使用 Fork/Join 框架在数字数组中查找最小值？

在数字数组中查找最小值的问题可以通过使用分治算法来解决。可以非常轻松解决的最小问题是包含两个数字的数组，因为我们可以通过一次比较直接确定两个数字中较小的那个。采用分治方法，初始数组被分成两个长度相等的部分，并将两部分分别提供给两个扩展 ForkJoinTask 类的 RecursiveTask 实例。通过 fork 这两个任务，它们将被执行，并要么直接解决问题（如果其数组切片长度为两），要么再次递归地将数组分成两部分并 fork 两个新的 RecursiveTasks。最后，每个任务实例返回其结果（要么直接计算得出，要么等待两个子任务）。根任务随后返回数组中的最小值。

### 1.82 RecursiveTask 和 RecursiveAction 两个类有什么区别？

与 RecursiveTask 相反，RecursiveAction 的 compute() 方法不需要返回值。因此，当操作直接在某些数据结构上工作而无需返回计算值时，可以使用 RecursiveAction。

### 1.83 是否可以在 Java 8 中使用线程池执行流操作？

Collections 提供 parallelStream() 方法来创建由线程池处理的流。或者，您可以在给定流上调用中间方法 parallel() 将顺序流转换为并行流。

### 1.84 如何访问并行流操作所使用的线程池？

用于并行流操作的线程池可以通过 ForkJoinPool.commonPool() 访问。这样，我们可以使用 commonPool.getParallelism() 查询其并行级别。该级别在运行时无法更改，但可以通过提供以下 JVM 参数进行配置：-Djava.util.concurrent.ForkJoinPool.common.parallelism=5。

