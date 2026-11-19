
$O(1)$. The `enqueue` method, however, must perform a search to find the correct insertion locations, and is therefore $O(n)$.

Both of these approaches contain at least one method which is $O(n)$. As most applications will have roughly equal numbers of calls to `enqueue` and `dequeue`, and the number of calls will be at least $O(n)$ as well, we can expect either of these implementations to have an overall performance of $O(n^2)$. This second approach is better for most applications for a few reasons. The first is that calls to `peek` are $O(1)$. While there is a logical reason why calls to `enqueue` and `dequeue` should roughly balance, there could easily be more calls to `peek` than either of the other two. In addition, placing items into a sorted list does not require walking the full list. This procedure is like what happens in the inner loop of an insertion sort. You only have to walk through the list until you find the right place to put the new element. For many applications, new elements will have a naturally lower priority than many previous elements. This means that the code will do comparisons to fewer than half the elements, on average, for each `enqueue`, compared to comparisons of all elements for `dequeue` and `peek` in the other approach.

Here is a listing of a sample implementation of a priority queue using a sorted linked list.

```scala
package scalabook.adt

class SortedListPriorityQueue[A : Manifest](comp: (A, A) => Int) extends
  PriorityQueue[A] {
  private class Node(var data: A, var prev: Node, var next: Node)
  private val end = new Node(new Array[A](1)(0), null, null)
  end.next = end
  end.prev = end

  def enqueue(obj: A) {
    var rover = end.prev
    while(rover != end && comp(obj, rover.data) > 0) rover = rover.prev
    rover.next.prev = new Node(obj, rover, rover.next)
    rover.next = rover.next.prev
  }

  def dequeue(): A = {
    val ret = end.next.data
    end.next = end.next.next
    end.next.prev = end
    ret
  }

  def peek: A = end.next.data

  def isEmpty: Boolean = end.next == end

  def removeMatches(f: A => Boolean) {
    var rover = end.next
    while(rover != end) {
      if(f(rover.data)) {
        rover.prev.next = rover.next
        rover.next.prev = rover.prev
      }
      rover = rover.next
    }
  }
}
```

Note that a comparison function is passed in at creation so that any type can be used. This implementation uses a doubly-linked list with a sentinel to reduce special cases and keep the code compact. The highest priority items are kept at the head of the list, `end.next`, and this is where `dequeue` pulls from. The `enqueue` method runs from the tail of the list backwards until it gets to the sentinel or finds a node with higher priority data. Note that if each new item had a lower priority than the one before it, this version of `enqueue` would be O(1).

The test code for this class can look just like that for the regular queue with a few minor changes. In addition to changing the type, there is a comparison function required for the priority queue at creation. Here we can use the `compareTo` method that is part of `Int` and most other built-in types in the library that have a natural ordering. This makes higher values have a higher priority. If you were in a situation where lower values should have the higher priority then you could use `b.compareTo(a)` instead.

```scala
var queue:PriorityQueue[Int] = null

@Before def initQueue {
  queue = new SortedListPriorityQueue[Int]((a,b) => a.compareTo(b))
}

@Test def enqueue100Dequeue100 {
  val nums = Array.fill(100)(util.Random.nextInt)
  nums.foreach(queue.enqueue(_))
  nums.sorted.reverse.foreach(assertEquals(_,queue.dequeue))
}
```

Using the priority queue also requires that code checking the dequeue order needs to be altered. The last method shown here was one that used a queue of random values. The checks can be done against a reversed, sorted version of the array because the comparison made higher values have higher priority and they will come off first.

## 26.1.3 Problems with Arrays

For both the regular stack and the regular queue, it was possible to write an implementation using an array instead of a linked list utilizing a similar amount of code and having a very similar performance. This is not the case for the priority queue using either of these approaches, because they involve either insertion or deletion from random locations in the array, which requires doing O(n) copies to move elements around.1

In one sense, the array-based implementations still O(n) in the same methods. However, the type of operations they are O(n) in has changed. The linked list approaches are O(n) in comparisons and memory reads, but they are only O(1) in memory writes. Proper array-based implementations add O(n) write overhead on top of the comparisons and memory reads.

This overhead is completely unavoidable for the version that keeps the array sorted all the time as it is not possible to maintain a sorted array without doing insertions that shift elements around. The sort and remove approach can get around this if we relax the requirement that items with tied priority go in the order of arrival. This is not as bad as it might sound because many applications will have very few, if any, ties. With that relaxation, when the highest priority item is found, it can be removed and the last item in the array can be swapped into its place instead of copying all the items down.

## 26.2 Project Integration: Discrete Event Simulation

One area that makes significant use of priority queues is the field of discrete event simulation. This is a style of simulation in which all changes to the system are modeled as events that happen at specific times and the simulation jumps instantly from one event to the next. The way this is normally done is to have a priority queue that events are placed onto. Calls to dequeue pulls events off in order by the time they occur. Most events have the ability to schedule one or more other events. The simulation continues until either a certain amount of time has passed, or until the queue becomes empty.

A very standard example of a discrete event simulation is a line of people at a teller. The events in this system are people arriving and getting in line and tellers finishing with one person and taking another. Simulations of this type allow businesses to determine how many people need to be working during different hours. A minor variation on these can be used to set schedules for traffic lights.

### 26.2.1 Cell Splitting

A very simple example of a discrete event simulation is a simple model of cells dividing in a dish. Part of the simplicity of this simulation is that there is only one type of event, a cell dividing. The dish starts off with a single cell. After a certain period of time, that cell divides into two cells. Each of those later divides into two more. This process continues until we stop the simulation. We ignore cell death to keep things simpler.

The delay between when a cell is first "born" and when it splits is not a fixed value. Instead, it has a certain randomness. It is possible to spend a whole semester covering random numbers, how to pull random numbers from various statistical distributions, and how to find appropriate distributions for different data sets. As these details do not concern us, we will say that each cell splits somewhere between a minimum and a maximum number of time units after the split that created it with an equal probability of any value in that range. This uses a uniform distribution, which is what we get from `math.random`.

The events, in this case, are simply splitting times and can be represented with nothing more than a `Double`. We begin by placing one value on the queue, which is the time the first cells splits. We also need to start a counter that keeps track of how many cells there are. It begins at one and it gets incremented by one for each event as one cell splits into two. Basic code for this looks like the following.

```scala
def runSimulation:Double = {
  val pq = new SortedListPriorityQueue[Double]((a,b) => b.compareTo(a))
  pq.enqueue(minSplitTime+math.random*(maxSplitTime-minSplitTime))
  var pop = 1
  while(pop<maximumPopulation-1) {
    val time = pq.dequeue()
    pop += 1
    pq.enqueue(time+minSplitTime+math.random*(maxSplitTime-minSplitTime))
    pq.enqueue(time+minSplitTime+math.random*(maxSplitTime-minSplitTime))
  }
}
```
