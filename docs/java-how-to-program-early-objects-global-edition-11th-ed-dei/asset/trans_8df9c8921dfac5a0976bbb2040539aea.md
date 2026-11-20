

```
14
15 // wait until buffer has space available, then write value;
16 // while no empty locations, place thread in blocked state
17 while (occupiedCells == buffer.length) {
18 System.out.print("Buffer is full. Producer waits.%n");
19 wait(); // wait until a buffer cell is free
20 }
21
22 buffer[writeIndex] = value; // set new buffer value
23
24 // update circular write index
25 writeIndex = (writeIndex + 1) % buffer.length;
26
27 ++occupiedCells; // one more buffer cell is full
28 displayState("Producer writes " + value);
29 notifyAll(); // notify threads waiting to read from buffer
30 }
31
32 // return value from buffer
33 @Override
34 public synchronized int get() throws InterruptedException {
35 // wait until buffer has data, then read value;
36 // while no data to read, place thread in waiting state
37 while (occupiedCells == 0) {
38 System.out.print("Buffer is empty. Consumer waits.%n");
39 wait(); // wait until a buffer cell is filled
40 }
41
42 int readValue = buffer[readIndex]; // read value from buffer
43
44 // update circular read index
45 readIndex = (readIndex + 1) % buffer.length;
46
47 --occupiedCells; // one fewer buffer cells are occupied
48 displayState("Consumer reads " + readValue);
49 notifyAll(); // notify threads waiting to write to buffer
50
51 return readValue;
52 }
53
54 // display current operation and buffer state
55 public synchronized void displayState(String operation) {
56 // output operation and number of occupied buffer cells
57 System.out.printf("%-40s%d%s", operation,
58 " (buffer cells occupied: ", occupiedCells, "buffer cells: ");
59
60 for (int value : buffer) {
61 System.out.printf(" %2d", value); // output values in buffer
62 }
63
64 System.out.printf("%n %n");
65 }
```

图 23.18 | 同步对共享三元素有界缓冲区的访问。（第 2 部分，共 3 部分）

```
66   for (int i = 0; i < buffer.length; i++) {
67      System.out.print("--- ");
68   }
69
70   System.out.printf("%n   ");
71
72   for (int i = 0; i < buffer.length; i++) {
73      if (i == writeIndex && i == readIndex) {
74         System.out.print(" WR"); // both write and read index
75      }
76      else if (i == writeIndex) {
77         System.out.print(" W "); // just write index
78      }
79      else if (i == readIndex) {
80         System.out.print(" R "); // just read index
81      }
82      else {
83         System.out.print("    "); // neither index
84      }
85   }
86
87   System.out.printf("%n%n");
88
89   }
```

图 23.18 | 同步对共享三元素有界缓冲区的访问。（第 3 部分，共 3 部分。）

第 4 行将数组 buffer 初始化为一个表示循环缓冲区的三元素 int 数组。变量 occupiedCells（第 6 行）统计缓冲区中包含待读取数据的元素数量。当 occupiedCells 为 0 时，循环缓冲区为空，消费者必须等待——当 occupiedCells 为 3（即循环缓冲区的大小）时，循环缓冲区已满，生产者必须等待。变量 writeIndex（第 7 行）指示生产者可以放置值的下一个位置。变量 readIndex（第 8 行）指示消费者可以读取下一个值的位置。CircularBuffer 的实例变量均属于类的共享可变数据，因此必须对所有这些变量的访问进行同步，以确保 CircularBuffer 是线程安全的。

## CircularBuffer 方法 blockingPut

CircularBuffer 方法 blockingPut（第 11–30 行）执行与图 23.16 中相同的任务，但有一些修改。图 23.18 中第 17–20 行的循环用于确定生产者是否必须等待（即，所有缓冲区单元均已满）。如果是，第 18 行指示生产者正在等待执行其任务。然后，第 19 行调用方法 wait，导致生产者线程释放 CircularBuffer 的锁，并等待直到缓冲区中有空间可写入新值。当 while 循环后执行继续到第 22 行时，生产者写入的值会被放置在循环缓冲区的 writeIndex 位置。然后，第 25 行为下一次调用 CircularBuffer 方法 blockingPut 更新 writeIndex。这一行是缓冲区循环性的关键。当 writeIndex 递增超过缓冲区末尾时，该行将其设置为 0。第 27 行递增 occupiedCells，因为缓冲区中现在多了一个消费者可以读取的值。接下来，第 28 行调用方法 displayState（第 55–88 行）以使用生成的值、已占用缓冲区单元的数量、缓冲区单元的内容以及当前的 writeIndex 和 readIndex 来更新输出。第 29 行调用方法 notifyAll，将等待线程转换为可运行状态，以便等待的消费者线程（如果有的话）现在可以再次尝试从缓冲区读取值。

## CircularBuffer 方法 blockingGet

CircularBuffer 方法 blockingGet（第 33–52 行）也执行与图 23.16 中相同的任务，但有一些小修改。图 23.18 中第 37–40 行的循环用于确定消费者是否必须等待（即，所有缓冲区单元均为空）。如果消费者必须等待，第 38 行会更新输出，以指示消费者正在等待执行其任务。然后，第 39 行调用方法 wait，导致当前线程释放 CircularBuffer 上的锁，并等待直到有数据可供读取。当生产者的 notifyAll 调用后执行最终继续到第 42 行时，readValue 被赋予循环缓冲区中 readIndex 位置的值。然后，第 45 行为下一次调用 CircularBuffer 方法 blockingGet 更新 readIndex。这一行和第 25 行共同实现了缓冲区的循环性。第 47 行递减 occupiedCells，因为缓冲区中现在多了一个生产者线程可以放置值的位置。第 48 行调用方法 displayState，以使用消费的值、已占用缓冲区单元的数量、缓冲区单元的内容以及当前的 writeIndex 和 readIndex 来更新输出。第 49 行调用方法 notifyAll，以允许任何等待向 CircularBuffer 对象写入的生产者线程再次尝试写入。然后，第 51 行将消费的值返回给调用者。

## CircularBuffer 方法 displayState

方法 displayState（第 55–88 行）输出应用程序的状态。第 60–62 行输出缓冲区单元的值，使用“%2d”格式说明符打印每个缓冲区的内容，如果是单个数字则前面加一个空格。第 72–85 行分别使用字母 W 和 R 输出当前的 writeIndex 和 readIndex。再次说明，displayState 是一个同步方法，因为它访问了类 CircularBuffer 的共享可变数据。

## 测试类 CircularBuffer

类 CircularBufferTest（图 23.19）包含启动应用程序的 main 方法。第 10 行创建 ExecutorService，第 13 行创建一个 CircularBuffer 对象并将其引用赋给 CircularBuffer 变量 sharedLocation。第 16 行调用 CircularBuffer 的 displayState 方法以显示缓冲区的初始状态。第 19–20 行执行生产者和消费者任务。第 22 行调用方法 shutdown，在线程完成生产者和消费者任务时结束应用程序，第 23 行等待任务完成。

```
// Fig. 23.19: CircularBufferTest.java
// Producer and Consumer threads correctly manipulating a circular buffer.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class CircularBufferTest {
   public static void main(String[] args) throws InterruptedException {
      // create new thread pool
      ExecutorService executorService = Executors.newCachedThreadPool();

      // create CircularBuffer to store ints
      CircularBuffer sharedLocation = new CircularBuffer();

      // display the initial state of the CircularBuffer
      sharedLocation.displayState("Initial State");

      // execute the Producer and Consumer tasks
      executorService.execute(new Producer(sharedLocation));
      executorService.execute(new Consumer(sharedLocation));

      executorService.shutdown();
      executorService.awaitTermination(1, TimeUnit.MINUTES);
   }
}
```

初始状态 (缓冲区已占用单元数: 0)
缓冲区单元:  -1  -1  -1
   -----------------
   WR

生产者写入 1 (缓冲区已占用单元数: 1)
缓冲区单元:   1  -1  -1
   -----------------
   R  W

消费者读取 1 (缓冲区已占用单元数: 0)
缓冲区单元:   1  -1  -1
   -----------------
   WR

缓冲区为空。消费者等待。
生产者写入 2 (缓冲区已占用单元数: 1)
缓冲区单元:   1   2  -1
   -----------------
   R     W

消费者读取 2 (缓冲区已占用单元数: 0)
缓冲区单元:   1   2  -1
   -----------------
   WR

生产者写入 3 (缓冲区已占用单元数: 1)
缓冲区单元:   1   2   3
   -----------------
   W     R

消费者读取 3 (缓冲区已占用单元数: 0)
缓冲区单元:   1   2   3
   -----------------
   WR

图 23.19 | 生产者和消费者线程正确操作循环缓冲区。（第 2 部分，共 4 部分。）

