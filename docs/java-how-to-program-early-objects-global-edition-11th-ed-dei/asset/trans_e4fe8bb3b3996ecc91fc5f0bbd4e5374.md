

```
// Fig. 23.9: Buffer.java
// Buffer interface specifies methods called by Producer and Consumer.
public interface Buffer {
   // place int value into Buffer
   public void blockingPut(int value) throws InterruptedException;
   // return int value from Buffer
   public int blockingGet() throws InterruptedException;
}
```

**图 23.9 | 缓冲区接口指定由生产者和消费者调用的方法。（注意：图 23.9–23.13 的示例不是线程安全的。）**

## 生产者类

生产者类（图 23.10）实现 Runnable 接口，使其能够作为任务在单独的线程中执行。构造函数（第 10–12 行）使用在 main 中创建（图 23.13 第 13 行）并传递给构造函数的对象初始化 Buffer 引用 sharedLocation。正如我们将看到的，这是一个 UnsynchronizedBuffer 对象，它实现了 Buffer 接口，**但不同步对共享对象的访问**。

```
// Fig. 23.10: Producer.java
// Producer with a run method that inserts the values 1 to 10 in buffer.
import java.security.SecureRandom;

public class Producer implements Runnable {
   private static final SecureRandom generator = new SecureRandom();
   private final Buffer sharedLocation; // reference to shared object

   // constructor
   public Producer(Buffer sharedLocation) {
      this.sharedLocation = sharedLocation;
   }

   // store values from 1 to 10 in sharedLocation
   @Override
   public void run() {
      int sum = 0;

      for (int count = 1; count <= 10; count++) {
         try { // sleep 0 to 3 seconds, then place value in Buffer
            Thread.sleep(generator.nextInt(3000)); // random sleep
            sharedLocation.blockingPut(count); // set value in buffer
            sum += count; // increment sum of values
            System.out.printf("\t%2d\n", sum);
         } // end try
         catch (InterruptedException exception) {
            Thread.currentThread().interrupt();
         } // end catch
      } // end for

      System.out.printf(
         "Producer done producing.%nTerminating Producer%n");
   } // end method run
} // end class Producer
```

**图 23.10 | 带有向缓冲区插入 1 到 10 值的 run 方法的生产者。（注意：图 23.9–23.13 的示例不是线程安全的。）**

本程序中的生产者线程执行 run 方法（图 23.10，第 15–33 行）中指定的任务。其循环的每次迭代都会调用 Thread 方法 sleep（第 21 行），将生产者线程置于 0 到 3 秒之间的随机时间间隔的定时等待状态。当线程唤醒时，第 22 行将控制变量 count 的值传递给缓冲区对象的 blockingPut 方法，以设置共享缓冲区的值。第 23–24 行记录迄今生成的所有值的总和并输出该值。当循环完成时，第 31–32 行显示一条消息，指示生产者已完成数据生成并正在终止。接下来，run 方法终止，这表明生产者已完成其任务。从 Runnable 的 run 方法调用的任何方法（例如，缓冲区方法 blockingPut）都作为该任务执行线程的一部分执行。当我们在 23.6–23.8 节中为生产者/消费者关系添加同步时，这一事实变得重要。

## 消费者类

消费者类（图 23.11）也实现 Runnable 接口，使消费者能够与生产者并发执行。第 10–12 行使用实现 Buffer 接口的对象（在 main 中创建，图 23.13）初始化 Buffer 引用 sharedLocation，并将其作为参数 sharedLocation 传递给构造函数。正如我们将看到的，这是用于初始化生产者对象的同一个 UnsynchronizedBuffer 对象——因此，两个线程共享同一个对象。本程序中的消费者线程执行 run 方法中指定的任务。图 23.11 中的第 19–29 行迭代 10 次。每次迭代都会调用 Thread 方法 sleep（第 22 行），将消费者线程置于最多 3 秒的定时等待状态。接下来，第 23 行使用缓冲区的 blockingGet 方法检索共享缓冲区中的值，然后将该值添加到变量 sum。第 24 行显示迄今消耗的所有值的总和。当循环完成时，第 31–32 行显示消耗值的总和。然后 run 方法终止，这表明消费者已完成其任务。一旦两个线程都进入终止状态，程序结束。

```
// Fig. 23.11: Consumer.java
// Consumer with a run method that loops, reading 10 values from buffer.

import java.security.SecureRandom;

public class Consumer implements Runnable {
   private static final SecureRandom generator = new SecureRandom();
   private final Buffer sharedLocation; // reference to shared object

   // constructor
   public Consumer(Buffer sharedLocation) {
      this.sharedLocation = sharedLocation;
   }

   // read sharedLocation's value 10 times and sum the values
   @Override
   public void run() {
      int sum = 0;

      for (int count = 1; count <= 10; count++) {
         // sleep 0 to 3 seconds, read value from buffer and add to sum
         try {
            Thread.sleep((int) (Math.random() * 3000));
            sum += sharedLocation.blockingGet();
            System.out.printf("%s\t%2d\n", "Consumer reads ", sum);
         } catch (InterruptedException exception) {
            Thread.currentThread().interrupt();
         }
      }
      System.out.printf("%s%s%n%s%n",
         "Consumer read values totaling", sum, "Terminating Consumer");
   } // end method run
} // end class Consumer
```

**图 23.11 | 带有循环 run 方法的消费者，从缓冲区读取 10 个值。（注意：图 23.9–23.13 的示例不是线程安全的。）**

## 我们仅出于演示目的调用 Thread 方法 sleep

我们在生产者和消费者类的 run 方法中调用 sleep 方法，以强调在多线程应用程序中，每个线程何时执行其任务以及在获得处理器后将执行多长时间是不可预测的。通常，这些线程调度问题超出了 Java 开发人员的控制范围。在本程序中，我们的线程任务非常简单——生产者将值 1 到 10 写入缓冲区，消费者从缓冲区读取 10 个值并将每个值添加到变量 sum。如果没有 sleep 方法调用，并且生产者先执行，鉴于当今极其快速的处理器，生产者很可能在消费者有机会执行之前完成其任务。如果消费者先执行，它很可能会十次消费垃圾数据，然后在生产者能够生成第一个真实值之前终止。

## 未同步缓冲区类不同步对缓冲区的访问

未同步缓冲区类（图 23.12）实现 Buffer 接口（第 4 行），但不同步对缓冲区状态的访问——我们故意这样做是为了演示当多个线程在没有同步的情况下访问共享可变数据时会出现的问题。第 5 行声明实例变量 buffer 并将其初始化为 -1。此值用于演示消费者尝试在生产者向缓冲区放入任何值之前消费值的情况。同样，方法 blockingPut（第 8–12 行）和 blockingGet（第 15–19 行）不同步对缓冲区实例变量的访问。方法 blockingPut 只是将其参数赋值给 buffer（第 11 行），而方法 blockingGet 只是返回 buffer 的值（第 18 行）。如图 23.13 所示，UnsynchronizedBuffer 对象在生产者和消费者之间共享。

**图 23.12 UnsynchronizedBuffer.java**

```
// Fig. 23.12: UnsynchronizedBuffer.java
// UnsynchronizedBuffer maintains the shared integer that is accessed by
// a producer thread and a consumer thread.
public class UnsynchronizedBuffer implements Buffer {
   private int buffer = -1; // shared by producer and consumer threads

   // place value into buffer
   @Override
   public void blockingPut(int value) throws InterruptedException {
      System.out.printf("Producer writes %2d\n", value);
      buffer = value;
   }

   // return value from buffer
   @Override
   public int blockingGet() throws InterruptedException {
      System.out.printf("Consumer reads %2d\n", buffer);
      return buffer;
   }
}
```

**图 23.12 | 未同步缓冲区维护由生产者线程和消费者线程访问的共享整数。（注意：图 23.9–23.13 的示例不是线程安全的。）**

## 共享缓冲区测试类

在共享缓冲区测试类（图 23.13）中，第 10 行创建一个 ExecutorService 来执行生产者和消费者 Runnable。第 13 行创建一个 UnsynchronizedBuffer 并将其分配给 Buffer 变量 sharedLocation。此对象存储生产者和消费者线程将共享的数据。第 22–23 行创建并执行生产者和消费者。生产者和消费者构造函数各自传递相同的 Buffer 对象（sharedLocation），因此每个对象都引用相同的 Buffer。这些行还隐式启动线程并调用每个 Runnable 的 run 方法。最后，第 25 行调用 shutdown 方法，以便在执行生产者和消费者的线程完成其任务时应用程序可以终止，而第 26 行等待计划任务完成。当 main 终止时，主执行线程进入终止状态。

**图 23.13 SharedBufferTest.java**

```
// Fig. 23.13: SharedBufferTest.java
// Application with two threads manipulating an unsynchronized buffer.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
```

**图 23.13 | 使用两个线程操作未同步缓冲区的应用程序——输出中的斜体文本是我们的注释，不是程序输出的一部分。（注意：图 23.9–23.13 的示例不是线程安全的。）（第 1 部分，共 3 部分。）**

