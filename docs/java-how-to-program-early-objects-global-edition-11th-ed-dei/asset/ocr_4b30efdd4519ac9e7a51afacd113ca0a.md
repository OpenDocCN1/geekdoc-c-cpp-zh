duced, the number of occupied buffer cells, the contents of the buffer cells and the current writeIndex and readIndex. Line 29 invokes method notifyAll to transition waiting threads to the runnable state, so that a waiting Consumer thread (if there is one) can now try again to read a value from the buffer.

# CircularBuffer Method blockingGet

CircularBuffer method blockingGet (lines 33–52) also performs the same tasks as it did in Fig. 23.16, with a few minor modifications. The loop at lines 37–40 (Fig. 23.18) determines whether the Consumer must wait (i.e., all buffer cells are empty). If the Consumer must wait, line 38 updates the output to indicate that the Consumer is waiting to perform its task. Then line 39 invokes method wait, causing the current thread to release the lock on the CircularBuffer and wait until data is available to read. When execution eventually continues at line 42 after a notifyAll call from the Producer, readValue is assigned the value at location readIndex in the circular buffer. Then line 45 updates readIndex for the next call to CircularBuffer method blockingGet. This line and line 25 implement the circularity of the buffer in which decrements occupiedCells, because there’s now one more position in the buffer in which the Producer thread can place a value. Line 48 invokes method displayState to update the output with the consumed value, the number of occupied buffer cells, the contents of the buffer cells and the current writeIndex and readIndex. Line 49 invokes method notifyAll to allow any Producer threads waiting to write into the CircularBuffer object to attempt to write again. Then line 51 returns the consumed value to the caller.

# CircularBuffer Method displayState

Method displayState (lines 55–88) outputs the application’s state. Lines 60–62 output the values of the buffer cells, using a “%2d” format specifier to print the contents of each buffer with a leading space if it’s a single digit. Lines 72–85 output the current writeIndex and readIndex with the letters W and R, respectively. Once again, displayState is a synchronized method because it accesses class CircularBuffer’s shared mutable data.

# Testing Class CircularBuffer

Class CircularBufferTest (Fig. 23.19) contains the main method that launches the application. Line 10 creates the ExecutorService, and line 13 creates a CircularBuffer object and assigns its reference to CircularBuffer variable sharedLocation. Line 16 invokes the CircularBuffer’s displayState method to show the initial state of the buffer. Lines 19–20 execute the Producer and Consumer tasks. Line 22 calls method shutdown to end the application when the threads complete the Producer and Consumer tasks, and line 23 waits for the tasks to complete.

```
// Fig. 23.19: CircularBufferTest.java
// Producer and Consumer threads correctly manipulating a circular buffer.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class CircularBufferTest {
```