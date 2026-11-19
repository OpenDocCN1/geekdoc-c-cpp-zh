+   • Scala parallel collections. (Note that this is not flexible enough to handle all problems so only use it for those that work.)

For each solution that you write, you should do timing tests to see how the different solutions compare for speed using the highest core count machine you have access to. For speed comparisons, you should consider writing a sequential version as well. For most of these to be of interest for parallel, the inputs will need to be fairly large.

+   (a) Find the minimum value in a sequence of Doubles.

+   (b) Given a Seq[Int], find the value for which the following function returns the largest value.

```
def goldbach(num: Int): Int = {
    var ret = 0
    var n = num
    while(n>1) {
        n = if(n%2==0) 3*n-1 else n/2
        ret += 1
    }
    ret
}
```

+   (c) Matrix addition using two matrices stored as Array[Array[Double]].

+   (d) Matrix multiplication using two matrices stored as Array[Array[Double]].

+   (e) Find all occurrences of a substring in a given String.

# 21.9.3 Projects

As you would expect, all of the projects for this chapter have you adding multithreading to your project. How you do this depends a lot on the project. There are two aspects of this that are worth noting in general. First, you can not generally multithread drawing to the screen. That is because the graphics is being done by a single device. Often, drawing to different images in parallel will not help either because drawing to images often involves the graphics pipeline on your graphics card so it is a bottleneck, even when you have separate threads doing separate work on separate images.

The other thing to note is not to overdo multithreading. Spawning many threads with little work for each to do will only slow your program down. Spawning too many can even consume enough resources to bring your machine to its knees. It is easy to spawn threads with things like Actor.actor, but you need to think about what you are doing when you use it. Overuse of threading can also lead to race conditions that are extremely difficult to debug. Appropriate usage of the thread-safe collections from java.util.concurrent can help dramatically with that problem.

+   1. Text adventures typically did not do anything unless the user entered a command. The code you have written at this point is probably the same. The call to readLine is blocking and nothing happens without that. This is not the case with a MUD. For one thing, there will be multiple players that could all be trying to do things at different rates. In addition, the other characters in a MUD have the ability to walk around even if the user is simply standing in one place doing nothing.

Now that you know how to multithread, you can change this behavior. You will have the logic for the game run in one thread and the task of collecting input happen in