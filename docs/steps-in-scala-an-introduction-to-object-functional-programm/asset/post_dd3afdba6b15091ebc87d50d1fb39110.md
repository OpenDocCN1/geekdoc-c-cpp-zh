

this method that will take as argument the code of the original method. In the code shown in Figure 7.3 we did exactly this. A method may take as argument a _block expression_, that is, a sequence of commands and a final expression surrounded by curly brackets. Thus, the following is a valid Scala code snippet:

```
def A(x: Int) = 4 * x
var y = A{println("Hello!"); 4}
```

When a lock is acquired on an object, this has to be temporary in order to allow other threads to acquire a lock. In other words, the execution of two synchronized threads must be _mutually exclusive_. Each thread owns its own locks and so it is not possible to have nested locks, that is, a synchronized method that is called from another synchronized method cannot block execution.

Although locking prevents threads from interfering with each other, still we need to have a procedure to communicate between threads. In the example of Figure 7.3 we have used a standard pattern that uses methods `wait` and `notifyAll` (or just `notify`). The first method may take as argument either a long integer or a long integer and a simple integer, or it may take no arguments. In all cases this method causes the current thread to wait until another thread invokes either method `notify` or method `notifyAll` for this object, or if it is specified with arguments, to wait until a specified amount of time has elapsed. The amount of time is expressed in either milliseconds or milliseconds plus nanoseconds. Methods `notify` and `notifyAll` wake up either a single thread or all the threads that are waiting on an object's `monitor`, correspondingly. Roughly, a monitor is an object's synchronization support mechanism. Naturally, there are many more details about monitors, but a full treatment of all these details is beyond the scope of this book. The interested reader should consult a more specialized book (for example, see [47]). But let us return to the description of the standard pattern.

A thread that is waiting should always execute a method that has to look like the following one:

```
def waitCondition() : α =
lock.synchronized {
  while ( !condition ) lock.wait
  commands to be executed when condition is true
}
```

Since our code handles both reading and writing requests, we need to notify waiting threads that our methods have completed their task when they have done so. The definition of the skeleton method follows shows what should be done:

```
def changeCondition() : α =
    lock.synchronized {
        change values related to condition
        lock.notifyAll
    }
```

In code that involves many threads, one should use method notify only if one knows exactly what one is doing. In all other cases, it is advisable to use notifyAll. In the code shown in Figure 7.3 we use two boolean variables that control the lock of each method. In this particular example, reading is the operation that is most readily available and this is the reason we have given to the two boolean variables the corresponding values. Now that we have defined our synchronized cell class, let us first define a class that reads the number stored in cell and halves it:

```
class halveCell(c : cell) extends Runnable {
    override def run(): Unit = {
        var v = c.get //; println("H---> got "+v)
        for ( i <- 1 to 10) {
            c.set(v/2) //; println("H---> send "+(v/2))
            v = c.get //; println("H---> got "+v)
        }
        return
    }
}
```

By uncommenting the commented commands, the user can see the values received and dispatched by a thread that runs an instance of this class. The code that doubles the number stored in the cell follows:

```
class doubleCell(c : cell) extends Runnable {
    override def run(): Unit = {
        for ( i <- 1 to 10) {
            var v = c.get //; println("D---> got "+v)
            c.set(2*v) //; println("D---> send "+(2*v))
        }
        return
    }
}
```

The careful reader may have noticed that any object of class `halveCell` will perform eleven read operations and ten writing operations while any object of class `doubleCell` will perform ten reading and ten writing operations in this order. This is necessary in order to avoid a situation that is known as a _deadlock_. In simple terms, a deadlock is a situation where there are two threads and each one waits for the other to complete in order to get a lock. Since neither thread can get a lock, neither one will be able to run. The following code completes our example and shows how the classes just presented can be used:

```
object threadExample3 {
  def main(args: Array[String]) {
    var c = new cell(16)
    new Thread(new doubleCell(c)).start()
    new Thread(new halveCell(c)).start()
  }
}
```

Exercise 7.2 Verify that by changing the body of method `run` of class `halveCell` as follows

```
var v = c.get //; println("H--> got "+v)
c.set(v/2) //; println("H--> send "+(v/2))
```

the resulting program will fail to terminate.

Threads have been used extensively in applets that draw images or include animations. So the next step is to present such a usage example.

## 7.2 Animation with threads

The term _animation_ refers to the rapid display of a sequence of images to create an illusion of movement. For instance, a full-blown feature-length movie and a simple animated GIF file are examples of animation. Fortunately, with Scala we can do things that are better than a simple animated GIF but, on the other hand, it is not practical to try to produce a movie with Scala. In practical terms, Scala can be used to produce animations that are portable (for example, web-based applets or stand-alone programs). In this section we describe some thread-based animation techniques and apply them to create Scala applets only. Readers can use the same animation techniques to create stand-alone Scala programs.

Animation in Scala should always occur in a separate thread of execution. This way, users can interact with the animation program without perceptively degrading performance. In practice, all we have to do is to mix in a module that extends abstract class Applet. UI with trait Runnable in addition to trait Reactor (the latter should be mixed in only if the applet is interactive). Then we define a thread variable that is started by method start and stopped by method stop. Method init is used to set up the graphical context. In order to demonstrate the animation techniques, we will show how to design an applet that will show a black line on which a yellow ball moves continuously from one edge of the line to the other.

Figure 7.4 shows the skeleton of an applet that implements the required functionality. The first four variables correspond to the coordinates of the starting

```
class Pulse extends Applet {
  object ui extends UI with Runnable {
    var dotAx = 15 //start X coordinate
    var dotAty = 15 //start Y coordinate
    var dotBx = 400 //end X coordinate
    var dotBy = 15 //end Y coordinate
    var T = 1000
    var currX = 0
    var currentThread : Thread = null
    var currY = 0 //current X coordinate
    var currentY = 15 //fixed Y coordinate
    var canvas : Panel = null
    var dir = 1 //L/R (1) and RTL (-1) direction
    var interval = 5 //number of points to jump
    var lock = new AnyRef
  }
  override def init() = {
    canvas = new Panel {
      preferredSize = (dotAx + 30, dotBx + 30)
      opaque = false
    }
    override def paintComponent(g: java.awt.Graphics) {
      .................
    }
    contents = canvas
  }
  override def start() = {
    .................
  }
  override def stop() = {
    .................
  }
  override def run(): Unit = {
    .................
  }
}
```

Figure 7.4 Skeleton of a simple animation applet.

