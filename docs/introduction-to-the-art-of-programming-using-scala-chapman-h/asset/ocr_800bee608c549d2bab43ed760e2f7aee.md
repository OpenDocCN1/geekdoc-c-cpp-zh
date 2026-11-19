![](bbox=[0.363, 0.063, 0.633, 0.392])

FIGURE 24.5: This is what Eclipse shows when a JUnit test is run and all tests are passed. A green bar means that everything is good. If you get a red bar then one or more tests have failed and they will be listed for you.

```
import org.junit..
import org.junit.Assert..
import scalabook.adt..

class TestArrayQueue {
var queue:Queue[Int] = null

@Before def initQueue {
queue = new ArrayQueue[Int]
}

@Test def emptyOnCreate {
assertTrue(queue.isEmpty)
}

@Test def nonEmptyOnEnqueue {
queue.enqueue(5)
assertFalse(queue.isEmpty)
}

@Test def enqueueDequeue {
queue.enqueue(5)
assertEquals(5,queue.dequeue)
}

@Test def enqueueDequeueEnqueueDequeue {
queue.enqueue(5)
```