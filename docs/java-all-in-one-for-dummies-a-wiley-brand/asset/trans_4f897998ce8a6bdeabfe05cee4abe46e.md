
T 减 10
T 减 9
T 减 8
T 减 7
T 减 6
T 减 5
T 减 4
T 减 3
T 减 2
T 减 1
T 减 0

两个线程同时执行它们的循环，因此在一个线程显示其 T 减 20 之后，另一个线程显示其自身的 T 减 20。T 减 19、T 减 18 等等也是如此。

然后清单 1-9 生成两个线程，每个线程运行 CountDownClock 实例代码的副本。

## 清单 1-9：创建两个额外的 CountDownClock 线程

```
import java.util.concurrent.ScheduledThreadPoolExecutor;

public class DoTwoThingsSync
{
    ScheduledThreadPoolExecutor pool =
        new ScheduledThreadPoolExecutor(2);

    CountDownClock clock =
        new CountDownClockSync(20);

    public static void main(String[] args)
    {
        new DoTwoThingsSync();
    }

    DoTwoThingsSync()
    {
        pool.execute(clock);
        pool.execute(clock);
        pool.shutdown();
    }
}
```

在清单 1-10 中，Java 的 synchronized 关键字确保同一时间只有一个线程调用 run 方法。生成的输出显示 run 方法的一次完整执行，随后是另一次。

## 清单 1-10：使用 synchronized 关键字

```
class CountDownClockSync extends Thread
{
   private int start;
   public CountDownClockSync(int start)
   {
      this.start = start;
   }
   synchronized public void run()
   {
      for (int t = start; t >= 0; t--)
      {
         System.out.println("T minus " + t);
         try
         {
            Thread.sleep(1000);
         }
         catch (InterruptedException e)
         {}
      }
   }
}
```

两个线程对 run 方法的调用没有交错，因此输出从 20 倒计时到 0，然后再次从 20 倒计时到 0：

T 减 20
T 减 19
T 减 18

等等，直到

T 减 2
T 减 1
T 减 0
T 减 20
T 减 19
T 减 18

等等，直到

T 减 2
T 减 1
T 减 0

等等，直到

T 减 2
T 减 1
T 减 0

![](img/a7a3ea72276c112c1453bb006c12f3e8_488_0.png)

难点在于知道应该同步哪些方法。当我说任何更新数据的方法都可以同步时，我并不是指任何更新数据库的方法。任何更新实例变量的方法都有风险——并且需要同步。这是因为当两个或多个线程同时运行一个方法时，这些线程共享该方法的实例变量副本。

即使只包含一行代码的方法也有风险。考虑这个方法：

```
int sequenceNumber = 0;
public int getNextSequenceNumber() {
    return sequenceNumber++;
}
```

你可能会认为，由于这个方法只有一条语句，其他线程无法在其中途打断它。可惜，事实并非如此。这个方法必须获取 sequenceNumber 字段的值，给它加 1，将更新后的值保存回 sequenceNumber 字段，然后返回该值。事实上，这条单一的 Java 语句会编译成 11 条字节码指令。如果在任何这些字节码之间，线程被另一个调用同一方法的线程抢占，序列号就会被搞乱。

出于安全考虑，为什么不直接将所有方法都设为同步呢？你有两个理由不这么做：

- 同步方法需要时间。Java 必须在被同步的对象上获取锁（参见下一节），运行方法，然后释放锁。但在这样做之前，它必须检查以确保没有其他线程已经持有该对象的锁。所有这些工作都需要时间。

- 更重要的是，将所有方法都同步会违背多线程的初衷，因此你应该只同步那些需要同步的方法。

synchronized 关键字不会阻止对对象的所有访问。在对象被锁定时，其他线程仍然可以运行该对象的非同步方法。

Object 类提供了三个方法，可让同步对象协调它们的活动。wait 方法将线程置于等待状态，直到另一个线程调用该对象的 notify 或（更常见的是）notifyAll 方法。当一个线程必须等待另一个线程做某事后才能继续时，这些方法很有用。经典示例是银行系统，其中一个线程进行取款，另一个线程进行存款。如果客户的账户余额降至零，取款线程可以调用 wait；然后存款线程可以调用 notifyAll。这样，每次存款时，取款线程都可以重新检查客户的账户余额，看是否现在有足够的钱让客户取款。

## 创建锁

几年前，Java 1.5 版引入了许多新的线程功能。其中一项功能是引入锁。锁可以取代 Java 的 synchronized 关键字，但锁功能更加多样。清单 1-11 和 1-12 说明了锁的使用。

```
Listing 1-11: Creating CountDownClock Threads (Again)
import java.util.concurrent.ScheduledThreadPoolExecutor;

public class DoTwoThingsLocked {
    ScheduledThreadPoolExecutor pool = 
        new ScheduledThreadPoolExecutor(2);
    CountDownClockLocked clock =
        new CountDownClockLocked();

    public static void main(String[] args)
    {
        new DoTwoThingsLocked();
    }

    DoTwoThingsLocked()
    {
        pool.execute(clock);
        pool.execute(clock);
        pool.shutdown();
    }
}
```

```
Listing 1-12: Using a Lock
import java.util.concurrent.locks.ReentrantLock;

public class CountDownClockLocked extends Thread
{
    ReentrantLock lock = new ReentrantLock();

    public void run()
    {
        lock.lock();
        for (int t = 20; t >= 0; t--)
        {
            System.out.println("T minus " + t);
            try
            {
                Thread.sleep(1000);
            }
        }
    }
}
```

### 清单 1-12（续）

```
catch (InterruptedException e)
{}
lock.unlock();
}
}
```

清单 1-12 与清单 1-10 非常相似。唯一显著的区别是用 ReentrantLock 方法调用替换了 synchronized 关键字。

在清单 1-12 的开头，代码声明了变量 lock —— ReentrantLock 类的一个实例。这个锁对象就像加油站的洗手间钥匙：同一时间只有一个线程可以持有锁对象。当一个线程获取锁对象时——通过在 run 方法开头调用 lock.lock()——没有其他线程可以越过 lock.lock() 调用。第二个线程必须在 lock.lock() 调用处等待，直到“洗手间钥匙”可用。在清单 1-12 中，只有当第一个线程到达 lock.unlock() 语句时，钥匙才可用。在第一个线程调用 lock.unlock() 后，第二个线程进入方法的 for 循环。

总体结果与清单 1-9 和 1-10 的输出相同。在这个示例中，使用锁并不比使用 Java 的 synchronized 关键字更好。但 Java 1.5 有几种锁，每种锁都有其自身有用的功能。

## 应对线程中断

你可以通过调用另一个线程的 interrupt 方法来中断它，前提是你持有对该线程的引用，如本示例所示：

```
t.interrupt();
```

这里，t 变量引用的线程被中断。现在，被中断的线程所要做的就是发现自己已被中断，并做出相应响应。这是以下各节的主题。

### 查明你是否已被中断

如你所见，Thread 类的多个方法（包括 sleep 和 yield）会抛出 InterruptedException。迄今为止，我一直告诉你直接忽略此异常——在许多情况下，这样做是合适的。然而，许多（如果不是大多数）线程都应该以某种方式响应 InterruptedException。在大多数情况下，线程在被中断时应终止。

不幸的是，查明线程是否已被中断并不像听起来那么容易。当线程未执行时，另一个线程在此线程上调用 interrupt 方法，就会抛出 InterruptedException。这就是为什么可能导致线程放弃控制权给另一个线程的方法会抛出此异常。这样，当线程恢复执行时，你就知道它被中断了。

然而，yield 和 sleep 方法并非剥夺线程控制权的唯一方式。有时线程调度器会插话说：“你的时间用完了；现在轮到别人玩了。”如果发生这种情况，然后另一个线程调用你线程的 interrupt 方法，则不会抛出 InterruptedException。相反，会设置一个名为“中断标志”的特殊标志，以指示线程已被中断。你可以通过调用静态 interrupted 方法来测试此标志的状态。

不幸的是，这意味着你的线程需要检查两次才能知道是否已被中断。通常的做法是遵循以下形式：

```
public void run()
{
    boolean done = false;
    boolean abort = false;
    while(!done)
    {
        // do the thread's work here
        // set done to true when finished
        try
        {
            sleep(100); // sleep a bit
        }
        catch(InterruptedException e)
        {
            abort = true;
        }
        if (Thread.interrupted())
        {
            abort = true;
        }
        if (abort)
        break;
    }
}
```

这里，如果抛出 InterruptedException 或设置了中断标志，则布尔变量 abort 会被设置为 true。然后，如果 abort 已设置为 true，将执行 break 语句以退出 while 循环。当然，此方案有百万种变体，但此方案在大多数情况下都有效。

## 中止倒计时

为了说明如何中断线程，清单 1-13 显示了倒计时应用程序的又一个版本。如果任何启动事件出错，此版本将中止倒计时。
