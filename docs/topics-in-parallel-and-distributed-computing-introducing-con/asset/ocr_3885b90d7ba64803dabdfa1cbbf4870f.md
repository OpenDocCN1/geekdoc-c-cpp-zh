```
def addTwoNumbers(a, b, q):
    # sleep(5) # In case you want to slow things down to see what is happening.
    q.put(a+b)

def addTwoPar():
    x = input("Enter first number: ")
    y = input("Enter second number: ")
    q = Queue()
    p = Process(target=addTwoNumbers, args=(x, y, q))
    p1.start()
```

FIGURE 3.14 Starter code for the exercise on obtaining a result from a child process.

```
def addTwoNumbers(a, b, q):
    # sleep(5) # In case you want to slow things down to see what is happening.
    q.put(a+b)

def addTwoPar():
    x = input("Enter first number: ")
    y = input("Enter second number: ")
    q = Queue()
    p = Process(target=addTwoNumbers, args=(x, y, q))
    p1.start()

    p.join()
    result = q.get()
    print "The sum is ", result
```

FIGURE 3.15 Complete code for the exercise on obtaining a result from a child process.

or a relatively short homework problem, and so each instructor should consider personal goals and the time allotted for the exercise.

The parent’s use of q.get() is important, but should be familiar from previous exercises. The new idea here is that although join was just introduced, it should not be used thoughtlessly. join is not necessary in this example, because get will already cause the parent to block. The parent will not unblock until the child executes put, which is the child’s last action. Thus, in this example, get is already accomplishing essentially what join would accomplish, while also obtaining the child’s result.

Also note the commented-out sleep in the child process, which can be useful for seeing more clearly the sequencing created through the queue operations.

# Sample key ideas

+   This illustrates the bigger concept of making a child process to do some (possibly complex) task while the parent goes on to do other things. You could even have multiple child processes working on parts of the problem.

+   You do not need join here, because q.get() will wait until the child puts something in the queue anyway.