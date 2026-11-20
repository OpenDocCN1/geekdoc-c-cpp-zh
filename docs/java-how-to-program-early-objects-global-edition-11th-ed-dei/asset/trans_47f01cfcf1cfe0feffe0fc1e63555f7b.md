

```
// construct a SimpleArray of a given size
public SimpleArray(int size) {
   array = new int[size];
}

// add a value to the shared array
public synchronized void add(int value) {
   int position = writeIndex; // store the write index

   try {
      // in real applications, you shouldn't sleep while holding a lock
      Thread.sleep(generator.nextInt(500)); // for demo only
   }
   catch (InterruptedException ex) {
      Thread.currentThread().interrupt();
   }

   // put value in the appropriate element
   array[position] = value;
   System.out.printf("%s wrote %2d to element %d.%n",
      Thread.currentThread().getName(), value, position);

   // writeIndex is incremented to be written next
   System.out.printf("Next write index: %d%n", writeIndex);
}

// used for outputting the contents of the shared integer array
@Override
public synchronized String toString() {
   return Arrays.toString(array);
}

```

```
pool-1-thread-1 wrote 1 to element 0.
Next write index: 1
pool-1-thread-2 wrote 11 to element 1.
Next write index: 2
pool-1-thread-2 wrote 12 to element 2.
Next write index: 3
pool-1-thread-1 wrote 13 to element 3.
Next write index: 4
pool-1-thread-4 wrote 2 to element 4.
Next write index: 5
pool-1-thread-1 wrote 3 to element 5.
Next write index: 6

Contents of SimpleArray:
[1, 11, 12, 13, 2, 3]
```

图 23.8 | 用于管理由多个线程通过同步共享的整数数组的类。（第 2 部分，共 2 部分。）

第 18 行将方法 add 声明为 synchronized，使该方法中的所有操作表现为单一的原子操作。第 19 行执行第一个子操作——存储 writeIndex 的值。第 30 行执行第二个子操作，将值写入索引位置处的元素。第 34 行执行第三个子操作，递增 writeIndex。当方法在第 36 行执行完毕时，执行线程会隐式释放 SimpleArray 对象的锁，从而使另一个线程能够开始执行 add 方法。

在同步的 add 方法中，我们在控制台打印消息，以指示线程执行此方法时的进度，同时执行向数组插入值所需的实际操作。我们这样做是为了让消息按正确顺序打印，从而通过将这些输出与之前未同步示例的输出进行比较，查看该方法是否正确同步。我们在后续示例中继续从同步块输出消息，仅供演示之用；但是，通常不应在同步块中执行 I/O 操作，因为尽量缩短对象被“锁定”的时间非常重要。[注意：本示例中第 23 行调用 Thread 方法 sleep（仅供演示之用），以强调线程调度的不可预测性。在实际应用中，持有锁时绝不应调用 sleep。]

> **性能提示 23.2**
> 在保持所需同步的同时，使同步语句的持续时间尽可能短。这可以最小化阻塞线程的等待时间。持有锁时，避免执行 I/O、冗长计算以及不需要同步的操作。

## 23.5 无同步的生产者/消费者关系

在生产者/消费者关系中，应用程序的生产者部分生成数据并将其存储在共享对象中，而消费者部分则从共享对象读取数据。生产者/消费者关系将识别要完成的工作的任务与实际执行工作所涉及的任务分开。

### 生产者/消费者关系的示例

常见的生产者/消费者关系的一个示例是打印脱机输出。虽然在从应用程序（即生产者）打印时打印机可能不可用，但您仍然可以“完成”打印任务，因为数据会暂时放置在磁盘上，直到打印机可用为止。同样，当打印机（即消费者）可用时，它不必等到当前用户想要打印。脱机输出的打印作业在打印机一可用即可打印。生产者/消费者关系的另一个示例是将数据放入固定大小缓冲区以将数据复制到 DVD 的应用程序，当 DVD 驱动器将数据“烧录”到 DVD 时，缓冲区会被清空。

### 同步与状态依赖

在多线程生产者/消费者关系中，生产者线程生成数据并将其放入名为缓冲区的共享对象中。消费者线程从缓冲区读取数据。这种关系需要同步，以确保值被正确生成和消费。对多个线程共享的可变数据（例如缓冲区中的数据）的所有操作都必须加锁保护，以防止数据损坏，如第 23.4 节所述。生产者线程和消费者线程共享的缓冲区数据上的操作也具有状态依赖性——只有当缓冲区处于正确状态时，操作才应继续。如果缓冲区处于非满状态，生产者可以生产；如果缓冲区处于非空状态，消费者可以消费。所有访问缓冲区的操作都必须使用同步，以确保仅当缓冲区处于适当状态时才将数据写入缓冲区或从缓冲区读取数据。如果尝试将下一个数据放入缓冲区的生产者确定缓冲区已满，则生产者线程必须等待，直到有空间写入新值。如果消费者线程发现缓冲区为空，或发现之前的数据已被读取，则消费者也必须等待新数据可用。状态依赖性的其他示例是：如果汽车油箱为空，则无法驾驶汽车；如果油箱已满，则无法再向油箱加油。

### 缺乏同步导致的逻辑错误

考虑如果不同步多个操作共享可变数据的线程之间的访问，逻辑错误如何产生。我们的下一个示例（图 23.9–23.13）在没有适当同步的情况下实现了生产者/消费者关系。生产者线程将 1 到 10 的数字写入共享缓冲区——即两个线程之间共享的单个内存位置（本示例中图 23.12 第 5 行的一个名为 buffer 的 int 变量）。消费者线程从共享缓冲区读取此数据并显示数据。程序输出显示生产者写入（生成）到共享缓冲区的值以及消费者从共享缓冲区读取（消费）的值。

生产者线程写入共享缓冲区的每个值都必须由消费者线程恰好消费一次。但是，本示例中的线程未同步。因此，如果生产者在消费者读取之前的数据之前将新数据放入共享缓冲区，则数据可能会丢失或混乱。此外，如果消费者在生产者生成下一个值之前再次消费数据，则数据可能会被错误地重复。为了展示这些可能性，以下示例中的消费者线程会保留其读取的所有值的总和。生产者线程生成 1 到 10 的值。如果消费者读取每个生成的值且仅读取一次，则总和将为 55。但是，如果多次执行此程序，您会发现总和不总是 55（如图 23.13 的输出所示）。为了强调这一点，示例中的生产者线程和消费者线程在执行任务之间各自休眠最多三秒的随机间隔。因此，我们不知道生产者线程何时会尝试写入新值，也不知道消费者线程何时会尝试读取值。

### 接口 Buffer

该程序由接口 Buffer（图 23.9）和类 Producer（图 23.10）、Consumer（图 23.11）、UnsynchronizedBuffer（图 23.12）和 SharedBufferTest（图 23.13）组成。接口 Buffer（图 23.9）声明了方法 blockingPut（第 5 行）和 blockingGet（第 8 行），Buffer（例如 UnsynchronizedBuffer）必须实现这些方法，以便使生产者线程能够将值放入 Buffer，并使消费者线程能够分别从 Buffer 检索值。在后续示例中，方法 blockingPut 和 blockingGet 将调用抛出 InterruptedException 的方法——这通常表示方法暂时可能无法执行任务。我们在此使用 throws 子句声明每个方法，以便无需为后续示例修改此接口。

