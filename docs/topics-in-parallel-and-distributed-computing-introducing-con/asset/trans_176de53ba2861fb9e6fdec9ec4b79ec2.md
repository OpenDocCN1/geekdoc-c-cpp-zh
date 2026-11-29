

```python
***
def greet2():
    for 5 times
        get name from queue
        say hello

def defineName2():
    queue
    make a child process, give it the queue
    start it
    for 5 times
        sleep for a bit
        put another name in the queue

...
```

FIGURE 3.11
图 3.11
用于通过队列进行通信的扩展练习的伪代码。

```python
from random import randint

def greet2(a):
    for i in range(5):
        print
        print "(child process) Waiting for name", i
        name = q.get()
        print "(child process) Well, hi", name

def sendName2():
    q = Queue()
    p1 = Process(target=greet2, args=(q,))
    p1.start()

    for i in range(5):
        time.sleep(1)
        print "(main process) Ok, I'll send the name"
        q.put("George"+str(i))
```

FIGURE 3.12
图 3.12
用于通过队列进行通信的扩展练习的 Python 脚本。

## 3.7.3 JOIN 方法

在并行编程中，join 操作指示执行进程阻塞，直到调用 join 的进程结束。例如，如果父进程在变量 p1 中创建子进程，然后调用 p1.join()，则父进程会在该 join 调用上阻塞，直到 p1 结束。本例中需要再次强调的一个重要点是：父进程阻塞，而不是调用 join 的进程（p1）——因此，本段开头用了谨慎的措辞：执行进程阻塞，直到调用 join 的进程结束。

"join" 一词有时会让学生感到困惑。图 3.13 中的示例提供了一个非常形象的类比：父进程等待（使用 join()）一个“慢吞吞”的子进程赶上来。子进程之所以慢，是因为 sleep(10) 调用。还要注意使用锁来管理共享的 stdout。
不过，应当指出，join 并非总是用于进程协调所必需。通常，通过阻塞在队列 get 上也可以获得类似结果，如第 3.7.4 节和 3.7.5 节所述。

```python
def slowpoke(lock):
    lock.acquire()
    print "I require ()"
    print "Slowpoke: Ok, I'm coming"
    lock.release()

def haveToWait():
    lock = Lock()
    p1 = Process(target=slowpoke, args=(lock,))
    p1.start()
    print "Waiter: Any day now..."
    p1.join()
    print "Waiter: Finally! Geez."
```

FIGURE 3.13 Using join() for coordination between processes.
图 3.13 使用 join() 在进程之间进行协调。

- Sample key ideas
- 示例关键点
- * p.join() makes the currently running process wait for p to finish. Be careful! It is not the other way around.
- * p.join() 会使当前运行的进程等待 p 结束。小心！情况并非相反。
- * join will slow things down (since it makes a process wait), but it can be used to enforce a particular order of activity.
- * join 会使事情变慢（因为它让进程等待），但可以用来强制特定的活动顺序。
- * Anonymous processes cannot be used with join, because you have to both start it and join with it, which means you will need a variable to be able to refer to the process.
- * 匿名进程不能与 join 一起使用，因为你既需要启动它，又需要与它 join，这意味着你需要一个变量来引用该进程。

## 3.7.4 从单个子进程获取结果

While earlier sections demonstrated a parent process sending data to a child via a queue, this exercise allows students to practice the other way around: a child that performs a computation which is then obtained by the parent. Consider two functions: addTwoNumbers, and addTwoPar. addTwoNumbers takes two numbers as arguments, adds them, and places the result in a queue (which was also passed as an argument), addTwoPar asks the user to enter two numbers, passes them and a queue to addTwoNumbers in a new process, waits for the result, and then prints it.

前面的章节演示了父进程通过队列向子进程发送数据，而本练习则让学生练习相反的方式：子进程执行计算，然后由父进程获取结果。考虑两个函数：addTwoNumbers 和 addTwoPar。addTwoNumbers 接受两个数字作为参数，将它们相加，并将结果放入队列（该队列也作为参数传递），addTwoPar 要求用户输入两个数字，将它们和一个队列传递给在新进程中的 addTwoNumbers，等待结果，然后打印它。

The starting code provided to the students is shown in Figure 3.14. The completed exercise is shown in Figure 3.15. We choose to use starter code here because, as an in-class exercise with limited time available, it is important to get to the key points addressed by the example. Thus, the starter code enables students to bypass side issues. Of course, given more time, these “side issues” could provide a good review, or a relatively short homework problem, and so each instructor should consider personal goals and the time allotted for the exercise.

提供给学生的起始代码如图 3.14 所示。完成的练习如图 3.15 所示。我们在此选择使用起始代码，因为作为课堂练习且时间有限，重要的是要切中示例所要解决的关键点。因此，起始代码使学生能够绕过次要问题。当然，如果有更多时间，这些“次要问题”可以提供良好的复习，或是一个相对简短的作业问题，因此每位教师都应考虑个人目标和分配给练习的时间。

```python
def addTwoNumbers(a, b, q):
    # sleep(5) # In case you want to slow things down to see what is happening.
    q.put(a+b)

def addTwoPar():
    x = input("Enter first number: ")
    y = input("Enter second number: ")
    q = Queue()
    p = Process(target=addTwoNumbers, args=(x, y, q))
    p.start()
```

FIGURE 3.14 Starter code for the exercise on obtaining a result from a child process.
图 3.14 从子进程获取结果练习的起始代码。

```python
def addTwoNumbers(a, b, q):
    # sleep(5) # In case you want to slow things down to see what is happening.
    q.put(a+b)

def addTwoPar():
    x = input("Enter first number: ")
    y = input("Enter second number: ")
    q = Queue()
    p = Process(target=addTwoNumbers, args=(x, y, q))
    p.start()

    p.join()
    result = q.get()
    print "The sum is ", result
```

FIGURE 3.15 Complete code for the exercise on obtaining a result from a child process.
图 3.15 从子进程获取结果练习的完整代码。

The parent’s use of q.get() is important, but should be familiar from previous exercises. The new idea here is that although join was just introduced, it should not be used thoughtlessly. join is not necessary in this example, because get will already cause the parent to block. The parent will not unblock until the child executes put, which is the child’s last action. Thus, in this example, get is already accomplishing essentially what join would accomplish, while also obtaining the child’s result.

父进程使用 q.get() 很重要，但之前的练习中应该已经很熟悉了。这里的新想法是：虽然刚刚介绍了 join，但不应盲目使用。在本例中，join 并非必要，因为 get 已经会导致父进程阻塞。父进程不会在子进程执行 put（即子进程的最后一个操作）之前解除阻塞。因此，在本例中，get 已经基本上完成了 join 所能完成的事情，同时还获取了子进程的结果。

Also note the commented-out sleep in the child process, which can be useful for seeing more clearly the sequencing created through the queue operations.

还要注意子进程中被注释掉的 sleep，它有助于更清晰地看到通过队列操作创建的顺序。

### Sample key ideas
### 示例关键点

- This illustrates the bigger concept of making a child process to do some (possibly complex) task while the parent goes on to do other things. You could even have multiple child processes working on parts of the problem.
- 这说明了一个更大的概念：让子进程执行某个（可能复杂的）任务，而父进程则继续做其他事情。你甚至可以让多个子进程分别处理问题的不同部分。

- You do not need join here, because q.get() will wait until the child puts something in the queue anyway.
- 此处不需要 join，因为 q.get() 无论如何都会等待子进程向队列中放入内容。

## 3.7.5 使用队列合并多个子进程结果

The example in Figure 3.16 is a fairly straightforward extension of the one in Section 3.7.4. Here, two child processes are created, and each given half of the work. The results are then merged by the parent through two get calls.

图 3.16 中的示例是对第 3.7.4 节示例的相当直接的扩展。这里，创建了两个子进程，每个子进程承担一半的工作。然后父进程通过两次 get 调用合并结果。

It can be interesting to ask students which child’s result will be in answerA and which will be in answerB. The answer is that this is indeterminate. Which child process finishes first will have its result in answerA, and the other will have its result in answerB. This is not a problem for commutative merging operations, like the addition in this example, but of course could be a complication for noncommutative merging.

向学生询问哪个子进程的结果会在 answerA 中，哪个会在 answerB 中，这很有趣。答案是：这是不确定的。哪个子进程先完成，其结果就会在 answerA 中，另一个子进程的结果则在 answerB 中。对于交换合并操作（如本例中的加法）来说这不是问题，但对于非交换合并操作，当然可能会带来复杂性。

As in the previous exercise, the joins are not necessary and should not be used, so they are commented out.

与之前的练习一样，join 并非必要，不应使用，因此已将其注释掉。

The use of some rudimentary timing mechanisms in this example is a precursor to further considerations of speedup in some examples below.

本例中使用了一些简单的计时机制，这是下面一些示例中进一步考虑加速比的前奏。

### Sample key ideas
### 示例关键点

- This demonstrates the idea of splitting a task up evenly among multiple processes. Each one reports back to the parent processes via a queue.
- 这演示了将任务均匀分配给多个进程的想法。每个进程都通过队列向父进程汇报。

```python
from random import randint
import time

def addManyNumbers(numNumbers, q):
    s = 0
    for i in range(numNumbers):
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
图 3.16 父进程从子进程获取结果。

## 3.7.6 使用进程派生和队列对象的归并排序

This subsection demonstrates parallel mergesort, extending the simpler example in Figure 3.16. There, each child process produces a single integer response, and the parent process combines the responses of the children. Here, each child process produces a list and the parent process merges the lists produced into a larger list. Figure 3.17 shows sequential mergesort code, while Figure 3.28 shows a parallel implementation using Process spawning and communication via Queue objects.

本小节演示了并行归并排序，扩展了图 3.16 中较简单的示例。在那里，每个子进程生成一个整数响应，父进程合并子进程的响应。在这里，每个子进程生成一个列表，父进程将生成的列表合并成一个更大的列表。图 3.17 显示顺序归并排序代码，而图 3.28 显示使用进程派生和通过队列对象进行通信的并行实现。

Mergesort is a deceptively simple procedure to intuitively understand, while at the same time the code is so simple it can make students feel they must be missing something. Mergesort is simply “sort the left half; sort the right half; merge the results.” One physical exercise the authors found useful involves sorting a deck of cards. To begin, sorting the entire deck as a whole is slow, given that at this stage in the curriculum only O(N^2) sorts have been covered. However, if the instructor splits the deck in two parts and distributes one part to each of two students in the front row, the students quickly see the efficiency implied. If they do the same with their half decks, distributing the work to students behind them, then soon many independent workers are sorting very small decks. As these students finish, the merging operation takes place as the cards make their way back to the front. In-class discussion of this process determines that relative to the O(N^2) sorts, speedup is obtained both by doing less work and by parallelizing that work among multiple processes/students.

归并排序是一个直观理解起来看似简单，但代码又如此简单以至于让学生觉得自己一定漏掉了什么的过程。归并排序简单来说就是：“排序左半部分；排序右半部分；合并结果。”作者发现有用的一个物理练习涉及对一副牌进行排序。一开始，将整副牌作为一个整体进行排序是很慢的，因为在课程的这个阶段只讲解了 O(N^2) 排序。但是，如果教师将牌组分成两部分，分别分发给前排的两名学生，学生们很快就能看到其中暗含的效率。如果他们用各自的半副牌也这样做，将工作分发给后面的学生，那么很快就会有许多独立的工作者在对非常小的牌组进行排序。当这些学生完成时，合并操作会在牌张返回前排的过程中进行。课堂上对这一过程的讨论得出结论：相对于 O(N^2) 排序，加速既来自于减少工作量，也来自于将工作并行化到多个进程/学生中。

```python
# Sequential mergesort code
def mergesort(left, right):
    ret = []
    li = ri = 0
    while li < len(left) and ri < len(right):
        if left[li] <= right[ri]:
            ret.append(left[li])
            li += 1
        else:
            ret.append(right[ri])
            ri += 1
    if li == len(left):
        ret.extend(right[ri:])
    else:
        ret.extend(left[li:])
    return ret

def mergesort(lyst):
    if len(lyst) <= 1:
        return lyst
    ind = len(lyst)/2
    return merge(mergesort(lyst[:ind]), mergesort(lyst[ind:]))
```

FIGURE 3.17 Sequential mergesort code (referred to as seqMergesort in Figures 3.28 and 3.27).
图 3.17 顺序归并排序代码（在图 3.28 和 3.27 中称为 seqMergesort）。

