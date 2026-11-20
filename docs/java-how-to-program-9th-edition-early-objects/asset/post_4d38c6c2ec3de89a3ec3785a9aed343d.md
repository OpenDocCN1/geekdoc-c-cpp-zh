
```
pool-1-thread-1 wrote 1 to element 0.
Next write index: 1
pool-1-thread-1 wrote 2 to element 1.
Next write index: 2
pool-1-thread-1 wrote 3 to element 2.
Next write index: 3
pool-1-thread-1 wrote 11 to element 0.
Next write index: 4
pool-1-thread-2 wrote 12 to element 4.
Next write index: 5
pool-1-thread-1 wrote 13 to element 5.
Next write index: 6

Contents of SimpleArray:
[11, 2, 3, 0, 12, 13]
```

### Fig. 26.7 | Executes two Runnables to insert values in a shared array. (Part 2 of 2.)

In this example, if both tasks complete before awaitTermination times out, line 32 displays the SimpleArray object's contents. Otherwise, lines 34–35 print a message indicating that the tasks did not finish executing before awaitTermination timed out.

The output in Fig. 26.7 demonstrates the problems (highlighted in the output) that can be caused by failure to synchronize access to shared data. The value 1 was written to element 0, then overwritten later by the value 11. Also, when writeIndex was incremented to 3, nothing was written to that element, as indicated by the 0 in that element of the printed array.

Recall that we added calls to Thread method sleep between operations on the shared data to emphasize the unpredictability of thread scheduling and increase the likelihood of producing erroneous output. Even if these operations were allowed to proceed at their normal pace, you could still see errors in the program's output. However, modern processors can handle the simple operations in the SimpleArray method add so quickly that you might not see the errors caused by the two threads executing this method concurrently, even if you tested the program dozens of times. One of the challenges of multithreaded programming is spotting the errors—they may occur so infrequently that a broken program does not produce incorrect results during testing, creating the illusion that the program is correct.

## 26.4.2 Synchronized Data Sharing—Making Operations Atomic

The output errors of Fig. 26.7 can be attributed to the fact that the shared object, SimpleArray, is not thread safe—SimpleArray is susceptible to errors if it's accessed concurrently by multiple threads. The problem lies in method add, which stores the value of writeIndex, places a new value in that element, then increments writeIndex. Such a method would present no problem in a single-threaded program. However, if one thread obtains the value of writeIndex, there's no guarantee that another thread cannot come along and increment writeIndex before the first thread has had a chance to place a value in the array. If this happens, the first thread will be writing to the array based on a stale value of writeIndex—a value that's no longer valid. Another possibility is that one thread might obtain the value of writeIndex after another thread adds an element to the array but before writeIndex is incremented. In this case, too, the first thread would write to the array based on an invalid value for writeIndex.

SimpleArray is not thread safe because it allows any number of threads to read and modify shared data concurrently, which can cause errors. To make SimpleArray thread safe, we must ensure that no two threads can access it at the same time. We also must ensure that while one thread is in the process of storing writeIndex, adding a value to the array, and incrementing writeIndex, no other thread may read or change the value of writeIndex or modify the contents of the array at any point during these three operations. In other words, we want these three operations—storing writeIndex, writing to the array, incrementing writeIndex—to be an atomic operation, which cannot be divided into smaller suboperations. We can simulate atomicity by ensuring that only one thread carries out the three operations at a time. Any other threads that need to perform the operation must wait until the first thread has finished the add operation in its entirety.

Atomicity can be achieved using the synchronized keyword. By placing our three suboperations in a synchronized statement or synchronized method, we allow only one thread at a time to acquire the lock and perform the operations. When that thread has completed all of the operations in the synchronized block and releases the lock, another thread may acquire the lock and begin executing the operations. This ensures that a thread executing the operations will see the actual values of the shared data and that these values will not change unexpectedly in the middle of the operations as a result of another thread’s modifying them.

> **Software Engineering Observation 26.2**
> Place all accesses to mutable data that may be shared by multiple threads inside synchronized statements or synchronized methods that synchronize on the same lock. When performing multiple operations on shared data, hold the lock for the entirety of the operation to ensure that the operation is effectively atomic.

### Class SimpleArray with Synchronization

Figure 26.8 displays class SimpleArray with the proper synchronization. Notice that it’s identical to the SimpleArray class of Fig. 26.5, except that add is now a synchronized method (line 20). So, only one thread at a time can execute this method. We reuse classes ArrayWriter (Fig. 26.6) and SharedArrayTest (Fig. 26.7) from the previous example.

```
1 // Fig. 26.8: SimpleArray.java
2 // Class that manages an integer array to be shared by multiple
3 // threads with synchronization.
4 import java.util.Arrays;
5 import java.util.Random;
6
7 public class SimpleArray
8 {
9    private final int[] array; // the shared integer array
10   private int writeIndex = 0; // index of next element to be written
11   private final static Random generator = new Random();
// construct a SimpleArray of a given size
public SimpleArray( int size )
{
   array = new int[ size ];
} // end constructor

// add a value to the shared array
public synchronized void add( int value )
{
   int position = writeIndex; // store the write index

   try
   {
      // put thread to sleep for 0-499 milliseconds
      Thread.sleep( generator.nextInt( 500 ) );
   } // end try
   catch ( InterruptedException ex )
   {
      ex.printStackTrace();
      // end catch
   }

   // put value in the appropriate element
   array[ position ] = value;
   System.out.printf( "%s wrote %2d to element %d.\n",
      Thread.currentThread().getName(), value, position );

   // writeIndex++; // increment index of element to be written next
   System.out.printf( "Next write index: %d\n", writeIndex );
} // end method add

// used for outputting the contents of the shared integer array
public String toString()
{
   return "Contents of SimpleArray:\n" + Arrays.toString( array );
} // end method toString
} // end class SimpleArray
```

```
pool-1-thread-1 wrote 1 to element 0.
Next write index: 1
pool-1-thread-2 wrote 11 to element 1.
Next write index: 2
pool-1-thread-2 wrote 12 to element 2.
Next write index: 3
pool-1-thread-2 wrote 13 to element 3.
Next write index: 4
pool-1-thread-4 wrote 2 to element 4.
Next write index: 5
pool-1-thread-1 wrote 5 to element 5.
Next write index: 6
pool-1-thread-1 wrote 3 to element 6.
Next write index: 6

Contents of SimpleArray:
1 11 12 13 2 5 3 2 3
```

### Fig. 26.8 Class that manages an integer array to be shared by multiple threads with synchronization. (Part 2 of 2)

Line 20 declares the method as synchronized, making all of the operations in this method behave as a single, atomic operation. Line 22 performs the first suboperation—storing the value of writeIndex. Line 35 defines the second suboperation, writing an element to the array at the index position. Line 39 increments writeIndex. When the method finishes executing at line 41, the executing thread implicitly releases the SimpleArray lock, making it possible for another thread to begin executing the add method.

> **Performance Tip 26.2**
> Keep the duration of synchronized statements as short as possible while maintaining the needed synchronization. This minimizes the wait time for blocked threads. Avoid performing I/O, lengthy calculations and operations that do not require synchronization while holding a lock.

Another note on thread safety: We’ve said that it’s necessary to synchronize access to all data that may be shared across multiple threads. Actually, this synchronization is necessary only for **mutable data**, or data that may change in its lifetime. If the shared data will not change in a multithreaded program, then it’s not possible for a thread to see old or incorrect values as a result of another thread’s manipulating that data.

When you share immutable data across threads, declare the corresponding data fields **final** to indicate that the values of the variables will not change after they’re initialized. This prevents accidental modification of the shared data later in a program, which could compromise thread safety. Labeling object references as **final** indicates that the reference will not change, but it does not guarantee that the object itself is immutable—this depends entirely on the object’s properties. However, it’s still good practice to mark references that will not change as **final**, as doing so forces the object’s constructor to be atomic—the object will be fully constructed with all its fields initialized before the program accesses it.

> **Good Programming Practice 26.1**
> Always declare data fields that you do not expect to change as **final**. Primitive variables that are declared as **final** can safely be shared across threads. An object reference that’s declared as **final** ensures that the object it refers to will be fully constructed and initialized before it’s used by the program, and prevents the reference from pointing to another object.

## 26.5 Producer/Consumer Relationship without Synchronization

In a producer/consumer relationship, the producer portion of an application generates data and stores it in a shared object, and the consumer portion of the application reads data
