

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

## 1.17 启动后能否将普通用户线程转换为守护线程？

用户线程一旦启动，就无法转换为守护线程。在已运行的线程实例上调用方法 `thread.setDaemon( true)` 会导致 `IllegalThreadStateException`。

## 1.18 什么是忙等待？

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

## 1.19 如何防止忙等待？

防止忙等待的一种方法是让当前线程休眠指定的时间。可以通过调用方法 `java.lang.Thread.sleep(long)` 并将要休眠的毫秒数作为参数来实现。

## 1.20 可以使用 Thread.sleep() 进行实时处理吗？

传递给 Thread.sleep(long) 调用的毫秒数仅是对调度器的一个指示，表明当前线程在多长时间内不需要执行。调度器可能会根据实际实现，在早几毫秒或晚几毫秒后再次让线程执行。因此，不应将 Thread.sleep() 的调用用于实时处理。

## 1.21 如何唤醒使用 Thread.sleep() 休眠过的线程？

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

## 1.22 线程如何查询自己是否已被中断？

如果线程不在会抛出 InterruptedException 的方法（如 Thread.sleep()）中，线程可以通过调用静态方法 Thread.interrupted() 或其从 java.lang.Thread 继承的 isInterrupted() 方法来查询自己是否已被中断。

## 1.23 应如何处理 InterruptedException？

sleep() 和 join() 等方法会抛出 InterruptedException，以告知调用者另一个线程已中断当前线程。在大多数情况下，这是为了告诉当前线程停止其当前计算并意外结束。因此，通过捕获异常并仅将其记录到控制台或某个日志文件来忽略异常，通常不是处理此类异常的适当方式。此异常的问题在于，Runnable 接口的 run() 方法不允许 run() 抛出任何异常。因此，仅重新抛出它并无帮助。这意味着 run() 的实现必须自行处理此受检异常，这通常会导致它被捕获并忽略。

## 1.24 启动子线程后，如何在父线程中等待子线程终止？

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

## 1.25 以下程序的输出是什么？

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

## 1.26 当未捕获异常离开 run() 方法时会发生什么？

可能会发生未检查异常从 run() 方法逃逸的情况。在这种情况下，线程会被 Java 虚拟机停止。可以通过注册实现 UncaughtExceptionHandler 接口的实例作为异常处理器来捕获此异常。

这可以通过调用静态方法 Thread.setDefaultUncaughtExceptionHandler(Thread.UncaughtExceptionHandler) 来完成，它告诉 JVM 在线程本身未注册特定处理器时使用提供的处理器；或者通过在线程实例本身上调用 setUncaughtExceptionHandler(Thread.UncaughtExceptionHandler) 来完成。

## 1.27 什么是关闭钩子？

关闭钩子是 JVM 关闭时执行的线程。可以通过在 Runtime 实例上调用 addShutdownHook(Runnable) 来注册它：

```java
Runtime.getRuntime().addShutdownHook(new Thread() {
 @Override
 public void run() {
 }
});
```

## 1.28 关键字 synchronized 用于什么目的？

当需要实现对资源（如某个静态值或文件引用）的独占访问时，操作该独占资源的代码可以用 synchronized 块包裹：

```java
synchronized (SynchronizedCounter.class) {
 counter++;
}
```

## 1.29 synchronized 方法获取哪种内置锁？

synchronized 方法会获取该方法所属对象的内置锁，并在方法返回时释放它。即使方法抛出异常，内置锁也会被释放。因此，synchronized 方法等同于以下代码：

```java
public void method() {
 synchronized(this) {
 ...
 }
}
```

## 1.30 构造函数可以同步吗？

不可以，构造函数不能同步。这会导致语法错误的原因是，只有构造线程才应该有权访问正在构造的对象。

## 1.31 原始值可以用作内置锁吗？

不可以，原始值不能用作内置锁。

## 1.32 内置锁是可重入的吗？

是的，内置锁可以被同一线程反复访问。否则，获取锁的代码就必须注意不要意外尝试获取它已经获取的锁。

