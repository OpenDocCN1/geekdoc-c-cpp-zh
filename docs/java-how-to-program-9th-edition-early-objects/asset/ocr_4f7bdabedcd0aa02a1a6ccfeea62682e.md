The Producer must go first, the Consumer must wait if the Producer has not produced since the Consumer last consumed and the Producer must wait if the Consumer has not yet consumed the value that the Producer most recently produced. Execute this program several times to confirm that every integer produced is consumed exactly once. In the sample output, note the highlighted lines indicating when the Producer and Consumer must wait to perform their respective tasks.

```
// Fig. 26.21: SharedBufferTest2.java
// Two threads manipulating a synchronized buffer.
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class SharedBufferTest2
{
   public static void main( String[] args )
   {
      // create new thread pool with two threads
      ExecutorService application = Executors.newCachedThreadPool();

      // create SynchronizedBuffer to store ints
      Buffer sharedLocation = new SynchronizedBuffer();

      System.out.printf( "%-40s%s\t%s\n%-40s%s\n\n", "Operation",
         "Buffer", "Occupied", "----------", "------\t--------" );

      // execute the Producer and Consumer tasks
      application.execute( new Producer( sharedLocation ) );
      application.execute( new Consumer( sharedLocation ) );

      application.shutdown(); // terminate application
   } // end main
} // end class SharedBufferTest2
```

| Operation | Buffer | Occupied |
| :--- | :--- | :--- |
| Producer writes 1 | 1 | true |
| Producer tries to write. Buffer full. Producer waits. | 1 | true |
| Consumer reads 1 | 1 | false |
| Producer writes 2 | 2 | true |
| Producer tries to write. Buffer full. Producer waits. | 2 | true |
| Consumer reads 2 | 2 | false |
| Producer writes 3 | 3 | true |
| Consumer reads 3 | 3 | false |