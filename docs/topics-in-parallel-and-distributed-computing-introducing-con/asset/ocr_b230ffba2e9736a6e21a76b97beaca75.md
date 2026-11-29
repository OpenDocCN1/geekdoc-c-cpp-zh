# 3.7.5 USING A QUEUE TO MERGE MULTIPLE CHILD PROCESS RESULTS

The example in Figure 3.16 is a fairly straightforward extension of the one in Section 3.7.4. Here, two child processes are created, and each given half of the work. The results are then merged by the parent through two get calls.

It can be interesting to ask students which child’s result will be in answerA and which will be in answerB. The answer is that this is indeterminate. Which child process finishes first will have its result in answerA, and the other will have its result in answerB. This is not a problem for commutative merging operations, like the addition in this example, but of course could be a complication for noncommutative merging.

As in the previous exercise, the joins are not necessary and should not be used, so they are commented out.

The use of some rudimentary timing mechanisms in this example is a precursor to further considerations of speedup in some examples below.

# Sample key ideas

+   • This demonstrates the idea of splitting a task up evenly among multiple processes. Each one reports back to the parent processes via a queue.

```
from random import randint
import time
def addManyNumbers(nmNumbers, q):
    s = 0
    for i in range(nmNumbers):
        s = s + randint(1, 100)
    q.put(s)
def addManyPar():
    totalNumNumbers = 1000000
    q = Queue()
    p1 = Process(target=addManyNumbers, args=(totalNumNumbers/2, q))
    p2 = Process(target=addManyNumbers, args=(totalNumNumbers/2, q))
    startTime = time.time()
    p1.start()
    p2.start()
    # p1.join()
    # p2.join()
    answerA = q.get()
    answerB = q.get()
    endTime = time.time()
    timeElapsed = endTime - startTime
    print "Time:", timeElapsed
    print "Sum:", answerA + answerB
```

FIGURE 3.16 A parent process obtaining results from children.