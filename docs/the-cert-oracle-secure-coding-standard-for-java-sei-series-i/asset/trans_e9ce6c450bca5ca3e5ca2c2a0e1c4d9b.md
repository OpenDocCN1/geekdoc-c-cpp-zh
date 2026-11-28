
java.lang.Object 包的 notify() 和 notifyAll() 方法分别用于唤醒一个等待线程或多个等待线程。这些方法必须由持有与等待线程相同对象锁的线程调用；如果从任何其他线程调用，这些方法会抛出 IllegalMonitorStateException。notifyAll() 方法会唤醒在对象锁上等待的所有线程，并允许条件谓词为 true 的线程恢复执行。此外，如果所有条件谓词计算结果为 true 的线程在进入等待状态之前持有特定锁，那么在被通知后，只有其中一个线程会重新获取锁。推测，其他线程将恢复等待。notify() 方法只唤醒一个线程，不保证通知哪个特定线程。所选线程如果其条件谓词不满足，则被允许恢复等待；这往往违背了通知的目的。

因此，仅在满足以下所有条件时，才允许调用 notify() 方法：

- 所有等待线程具有相同的条件谓词。
- 所有线程在唤醒后执行相同的操作集。也就是说，对于 notify() 的单次调用，可以选择任意一个线程唤醒并恢复。
- 通知时只需要唤醒一个线程。

这些条件由提供无状态服务或实用程序的相同线程满足。

java.util.concurrent.locks 实用程序提供 Condition.signal() 和 Condition.signalAll() 方法，以唤醒在 Condition.await() 调用上阻塞的线程。使用 java.util.concurrent.locks Lock 对象时，需要 Condition 对象。虽然 Lock 对象允许使用 Object.wait()、Object.notify() 和 Object.notifyAll() 方法，但规则 LCK03-J 禁止此类用法。使用 Lock 对象进行同步的代码使用与 Lock 对象关联的一个或多个 Condition 对象，而不是使用其自身的内置锁。这些对象直接与 Lock 对象强制执行的锁定策略交互。因此，await()、signal() 和 signalAll() 方法用于替代 wait()、notify() 和 notifyAll() 方法。

除非满足以下所有条件，否则不得使用 signal() 方法：

- 每个等待线程的 Condition 对象相同。
- 所有线程在唤醒后必须执行相同的操作集。这意味着，对于 signal() 的单次调用，可以选择任意一个线程唤醒并恢复。
- 接收到信号时只需要唤醒一个线程。

或满足以下所有条件：

- 每个线程使用唯一的 Condition 对象。
- 每个 Condition 对象都与同一个 Lock 对象关联。

安全使用时，signal() 方法的性能优于 signalAll()。

## 不合规代码示例 (notify())

此不合规代码示例展示了多个线程正在执行一个复杂的多步骤过程。每个线程执行由 time 字段标识的步骤。每个线程等待 time 字段指示该执行相应线程步骤的时间。执行步骤后，每个线程先递增 time，然后通知负责下一步骤的线程。

```java
public final class ProcessStep implements Runnable {
    private static final Object lock = new Object();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        try {
            synchronized (lock) {
                while (time != step) {
                    lock.wait();
                }
            }

            // Perform operations
            time++;
            lock.notify();
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
    }

    public static void main(String[] args) {
        for (int i = 4; i >= 0; --i) {
            new Thread(new ProcessStep(i)).start();
        }
    }
}
```

此不合规代码示例违反了活性属性。每个线程都有不同的条件谓词，因为每个线程在继续之前都要求 step 具有不同的值。Object.notify() 方法一次只唤醒一个线程。除非它碰巧唤醒了需要执行下一步骤的线程，否则程序将发生死锁。

## 合规解决方案 (notifyAll())

在此合规解决方案中，每个线程完成其步骤，然后调用 notifyAll() 来通知等待线程。准备就绪的线程可以执行其任务，而所有条件谓词为 false（循环条件表达式为 true）的线程会立即恢复等待。

仅修改了不合规代码示例中的 run() 方法，如下所示：

```java
public final class ProcessStep implements Runnable {
    private static final Object lock = new Object();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        try {
            synchronized (lock) {
                while (time != step) {
                    lock.wait();
                }
            }

            // Perform operations
            time++;
            lock.notifyAll(); // Use notifyAll() instead of notify()
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
    }
}
```

## 不合规代码示例 (Condition 接口)

此不合规代码示例与 notify() 的不合规代码示例类似，但使用 Condition 接口进行等待和通知。

```java
public class ProcessStep implements Runnable {
    private static final Lock lock = new ReentrantLock();
    private static final Condition condition = lock.newCondition();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        lock.lock();
        try {
            while (time != step) {
                condition.await();
            }

            // Perform operations

            time++;
            condition.signal();
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) {
        for (int i = 4; i > 0; i--) {
            new Thread(new ProcessStep(i)).start();
        }
    }
}
```

与 Object.notify() 类似，signal() 方法可能会唤醒任意线程。

## 合规解决方案 (signalAll())

此合规解决方案使用 signalAll() 方法来通知所有等待线程。在 await() 返回之前，当前线程会重新获取与此条件关联的锁。当线程返回时，保证它持有此锁 [API 2006]。准备就绪的线程可以执行其任务，而所有条件谓词为 false 的线程恢复等待。

仅修改了不合规代码示例中的 run() 方法，如下所示：

```java
public class ProcessStep implements Runnable {
    private static final Lock lock = new ReentrantLock();
    private static final Condition condition = lock.newCondition();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        lock.lock();
        try {
            while (time != step) {
                condition.await();
            }

            // Perform operations
            time++;
            condition.signalAll();
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        } finally {
            lock.unlock();
        }
    }
}
```

## 合规解决方案 (每个线程唯一 Condition)

此合规解决方案为每个线程分配其自己的条件。所有 Condition 对象都对所有线程可访问。

```java
// Declare class as final because its constructor throws an exception
public final class ProcessStep implements Runnable {
    private static final Lock lock = new ReentrantLock();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    private static final int MAX_STEPS = 5;
    private static final Condition[] conditions = new Condition[MAX_STEPS];
}
```
