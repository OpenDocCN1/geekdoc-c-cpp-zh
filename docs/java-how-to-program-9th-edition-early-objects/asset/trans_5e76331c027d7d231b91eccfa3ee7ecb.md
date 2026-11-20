

## 26.6 生产者/消费者关系：ArrayBlockingQueue

同步生产者和消费者线程的一种方法是使用Java并发包中的类，这些类为你封装了同步机制。Java包含类ArrayBlockingQueue（来自包java.util.concurrent）——一个完全实现的、线程安全的缓冲区类，实现了接口BlockingQueue。该接口扩展了第20章讨论的Queue接口，并声明了方法put和take，它们分别是Queue方法offer和poll的阻塞等价物。方法put在BlockingQueue的末尾放置一个元素，如果队列已满则等待。方法take从BlockingQueue的头部移除一个元素，如果队列为空则等待。这些方法使得类ArrayBlockingQueue成为实现共享缓冲区的良好选择。因为方法put会阻塞直到缓冲区有空间写入数据，而方法take会阻塞直到有新数据可读，所以生产者必须先生成一个值，消费者只有在生产者写入值之后才能正确消费，而生产者只有在消费者读取了前一个（或第一个）值之后才能正确生成下一个值（第一个之后的）。ArrayBlockingQueue在数组中存储共享数据。数组的大小作为参数传递给ArrayBlockingQueue构造函数。一旦创建，ArrayBlockingQueue的大小固定，不会扩展以容纳额外元素。

图26.14–26.15演示了一个Producer和一个Consumer访问ArrayBlockingQueue。类BlockingBuffer（图26.14）使用一个存储Integer的ArrayBlockingQueue对象（第7行）。第11行创建ArrayBlockingQueue并向构造函数传递1，使得对象保存单个值，就像我们对图26.12中的UnsynchronizedBuffer所做的那样。第7行和第11行使用泛型，我们在第20–21章讨论过。我们在第26.8节讨论多元素缓冲区。因为我们的BlockingBuffer类使用线程安全的ArrayBlockingQueue类来管理对共享缓冲区的访问，所以BlockingBuffer本身也是线程安全的，尽管我们自己没有实现同步。

```
// Fig. 26.14: BlockingBuffer.java
// Creating a synchronized buffer using an ArrayBlockingQueue.
import java.util.concurrent.ArrayBlockingQueue;

public class BlockingBuffer implements Buffer
{
   private final ArrayBlockingQueue<Integer> buffer; // shared buffer

   public BlockingBuffer()
   {
      buffer = new ArrayBlockingQueue<Integer>( 1 );
   } // end BlockingBuffer constructor

   // place value into buffer
   public void set( int value ) throws InterruptedException
   {
      buffer.put( value ); // place value in buffer
      System.out.printf( "%s%2d%s%d%n", "Producer writes ", value,
      "Buffer cells occupied: ", buffer.size() );
   } // end method set

   // return value from buffer
   public int get() throws InterruptedException
   {
      int readValue = buffer.take(); // remove value from buffer
      System.out.printf( "%s %2d%s%d%n", "Consumer reads ",
      readValue, "Buffer cells occupied: ", buffer.size() );
      return readValue;
   } // end method get
} // end class BlockingBuffer
```

### 图 26.14 | 使用ArrayBlockingQueue创建同步缓冲区。（第2部分，共2部分）

BlockingBuffer实现接口Buffer（图26.9）并使用第26.5节示例中的类Producer（图26.10，已移除第28行）和Consumer（图26.11，已移除第28行）。这种方法演示了访问共享对象的线程不知道它们的缓冲区访问现在已经同步。同步完全由BlockingBuffer的set和get方法通过分别调用同步的ArrayBlockingQueue方法put和take来处理。因此，Producer和Consumer Runnables仅通过调用共享对象的set和get方法就能正确同步。

方法set（图26.14，第15–20行）中的第17行调用ArrayBlockingQueue对象的put方法。如果有必要，此方法调用会阻塞直到缓冲区有空间放置值。方法get（第23–30行）调用ArrayBlockingQueue对象的take方法（第25行）。如果有必要，此方法调用会阻塞直到缓冲区有可移除的元素。第18–19行和第26–27行使用ArrayBlockingQueue对象的size方法来显示当前ArrayBlockingQueue中元素的总数。

类BlockingBufferTest（图26.15）包含启动应用程序的main方法。第12行创建一个ExecutorService，第15行创建一个BlockingBuffer对象并将其引用分配给Buffer变量sharedLocation。第17–18行执行Producer和Consumer Runnables。第19行调用方法shutdown，当线程完成执行Producer和Consumer任务时结束应用程序。

```
// Fig. 26.15: BlockingBufferTest.java
// Two threads manipulating a blocking buffer that properly
// implements the producer/consumer relationship.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class BlockingBufferTest
{
   public static void main( String[] args )
   {
      // create new thread pool with two threads
      ExecutorService application = Executors.newCachedThreadPool();

      // create BlockingBuffer to store ints
      Buffer sharedLocation = new BlockingBuffer();

      application.execute( new Producer( sharedLocation ) );
      application.execute( new Consumer( sharedLocation ) );

      application.shutdown();
   } // end main
} // end class BlockingBufferTest
```

### 图 26.15 | 两个线程操作正确实现生产者/消费者关系的阻塞缓冲区。（第1部分，共2部分）

```
Producer writes 1     Buffer cells occupied: 1
Consumer reads 1      Buffer cells occupied: 0
Producer writes 2     Buffer cells occupied: 1
Consumer reads 2      Buffer cells occupied: 0
Producer writes 3     Buffer cells occupied: 1
Consumer reads 3      Buffer cells occupied: 0
Producer writes 4     Buffer cells occupied: 1
Consumer reads 4      Buffer cells occupied: 0
Producer writes 5     Buffer cells occupied: 1
Consumer reads 5      Buffer cells occupied: 0
Producer writes 6     Buffer cells occupied: 1
Consumer reads 6      Buffer cells occupied: 0
Producer writes 7     Buffer cells occupied: 1
Consumer reads 7      Buffer cells occupied: 0
Producer writes 8     Buffer cells occupied: 1
Consumer reads 8      Buffer cells occupied: 0
Producer writes 9     Buffer cells occupied: 1
Consumer reads 9      Buffer cells occupied: 0
Producer writes 10    Buffer cells occupied: 1

Producer done producing
Terminating Producer
Consumer reads 10     Buffer cells occupied: 0

Consumer read values totaling 55
Terminating Consumer
```

### 图 26.15 两个线程操作正确实现生产者/消费者关系的阻塞缓冲区。（第2部分，共2部分。）

虽然ArrayBlockingQueue的方法put和take已正确同步，但BlockingBuffer的方法set和get（图26.14）未声明为同步。因此，方法set中执行的语句——put操作（第17行）和输出（第18–19行）不是原子的；方法get中的语句——take操作（第25行）和输出（第26–27行）也不是原子的。因此，不能保证每个输出都会在相应的put或take操作后立即发生，输出可能会乱序。即使它们按顺序发生，ArrayBlockingQueue对象也正在正确同步对数据的访问，这一点从消费者读取的值的总和始终正确可以得到证明。

## 26.7 带同步的生产者/消费者关系

前一个示例展示了多个线程如何通过使用封装了保护共享数据所需同步的ArrayBlockingQueue类，以线程安全的方式共享单元素缓冲区。出于教育目的，我们现在解释如何使用synchronized关键字和Object类的方法自己实现共享缓冲区。使用ArrayBlockingQueue会产生更易维护、性能更好的代码。

同步对缓冲区访问的第一步是将方法get和set实现为同步方法。这要求线程在尝试访问缓冲区数据之前获得Buffer对象的监视器锁，但它不会自动确保线程仅在缓冲区处于适当状态时才继续执行操作。我们需要一种方法，允许我们的线程根据某些条件是否为真而等待。在向缓冲区放置新项的情况下，允许操作继续的条件是缓冲区未满。在从缓冲区获取项的情况下，允许操作继续的条件是缓冲区非空。如果相关条件为真，操作可以继续；如果为假，线程必须等待直到条件变为真。当线程在等待某个条件时，它会被从处理器竞争中移除并置于等待状态，并且它持有的锁会被释放。

### 方法wait、notify和notifyAll

Object方法wait、notify和notifyAll（被所有其他类继承）可以与条件一起使用，以便在线程无法执行其任务时使线程等待。如果线程获得对象的监视器锁，然后确定在某个条件满足之前无法继续在该对象上执行其任务，则线程可以在同步对象上调用Object方法wait；这会释放对象上的监视器锁，线程处于等待状态，而其他线程尝试进入对象的同步语句或方法。当执行同步语句（或方法）的线程完成或满足另一个线程可能正在等待的条件时，它可以在同步对象上调用Object方法notify，以允许等待线程再次转换到可运行状态。此时，从等待状态转换到可运行状态的线程可以尝试重新获取对象上的监视器锁。即使线程能够重新获取监视器锁，它此时仍可能无法执行其任务——在这种情况下，线程将重新进入等待状态并隐式释放监视器锁。如果线程在同步对象上调用notifyAll，那么所有等待监视器锁的线程都有资格重新获取锁（即，它们都转换到可运行状态）。

请记住，同一时间只有一个线程可以获得对象的监视器锁——尝试获取同一监视器锁的其他线程将被阻塞，直到监视器锁再次可用（即，直到没有其他线程在该对象上执行同步语句）。

常见编程错误26.1 如果线程在未为对象获取锁的情况下对其发出wait、notify或notifyAll，则是错误的。这会导致IllegalMonitorStateException。

