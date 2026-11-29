```
def additem2(ls , q):
    q.put((random.randint(1,100)))

def parallelShareDS2():
    ls = []
    q = Queue()
    p1 = Process(target = additem2, args = (ls,q))
    p2 = Process(target = additem2, args = (ls,q))
    p1.start()
    p2.start()
    # Now do whatever we need to with the results from the spawned processes
    ls.append(q.get())
    ls.append(q.get())
    print ls
```

**FIGURE 3.20**
Communication between processes must occur via special structures, such as a queue.

in a single-process program. First, Figure 3.18 reviews and reinforces the concept
that in Python object references are passed, and so mutations will be seen by the
caller—that is, the changes to ls that additem makes will be reflected in the print in
sequentialDS.

The code in Figure 3.19 then attempts to accomplish the same idea by passing
a list to two child processes. If this worked similarly to the sequential version, then
both child processes would append their results to the same list, and the parent would
then print a list with two items. However, this is not what occurs. The actual result is
that the parent prints an empty list. Thus, the child processes do not share ls, they
receive copies. These copies are mutated, but are then thrown away when the child
processes terminate. The parent process's ls is not affected.

Finally, Figure 3.20 demonstrates one correct way to accomplish this task. The
use of a queue as demonstrated here should be familiar. The necessity of the queue,
however, may be new to the students, hence the utility of this example.

# 3.8 SPEEDUP

These examples demonstrate how to conduct basic timing in Python. This is then
applied to examine the speedup of the use of multiple processors on a problem.

# 3.8.1 TIMING THE SUMMATION OF RANDOM NUMBERS

The example in Figure 3.21 introduces students to the notion of timing the exe-
cution of a part of a program, and the generation of random numbers in Python.
time.time() returns a float representing the number of seconds since the epoch,
which in Python is defined as midnight UTC on January 1, 1970. Thus, the elapsed