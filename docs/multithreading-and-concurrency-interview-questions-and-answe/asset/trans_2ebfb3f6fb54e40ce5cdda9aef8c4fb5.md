
版权所有 (c) Exelixis Media P.C., 2014

保留所有权利。未经版权所有者事先书面许可，不得以任何形式或任何方式（电子、机械、复印、录制或其他）复制、存储或引入检索系统，或传播本出版物的任何部分，上述版权保留的权利不受限制。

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
