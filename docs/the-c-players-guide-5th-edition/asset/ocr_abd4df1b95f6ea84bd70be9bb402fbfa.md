```
task.Start();
return task;
```

This version creates a Task<int> object, supplying a delegate (Level 36) for the task to run. The code above uses a lambda statement (Level 38) to define the task's work. The task doesn't begin executing this code until you call its Start() method.

It is easy to forget to call Start(), so the alternative below is usually better:

```
Task<int> AddOnEuropa(int a, int b)
{
    return Task.Run(() =>
    {
        Thread.Sleep(3000);
        return a + b;
    });
}
```

The static Task. Run method handles creating a task and starting it all at once. That makes our code simpler. Task. Run is the preferred way to begin new tasks for most situations.

We will revisit this method and make it even better later, but let's turn our attention to the calling side. How do you interact with a Task or Task<T> object returned by a method?

The first thing you can do with a Task (or Task<T>) object returned by a method is call its Wait method. This suspends the current thread and waits until the task finishes:

```
Task<int> additionTask = AddOnEuropa(2, 3);
additionTask.Wait();
```

For tasks of the generic Task<T> variety, you will probably want the computed result, accessible through the Result property:

```
Task<int> additionTask = AddOnEuropa(2, 3);
additionTask.Wait();
int result = additionTask.Result;
Console.WriteLine(result);
```

If the task is still running, Result will automatically wait for the task to finish, so calling both Wait() and Result is redundant.

Calling Wait or Result is philosophically the same thing as calling Thread.Join. While we are using tasks, we have not received any substantial asynchronous benefits yet.

One improvement we can make is to create a second task as a continuation of the first. A continuation is essentially the same as a callback, just done with tasks. This code takes the Console.WriteLine statement and puts it into a continuation:

```
Task<int> additionTask = AddOnEuropa(2, 3);
Task addAndDisplay = additionTask.ContinueWith(t => Console.WriteLine(t.Result));
```

ContinueWith takes a delegate parameter with the type Action<Task>, allowing the continuation to inspect the results of the task before it. ContinueWith returns a second task that won't begin until the previous task finishes. There is also a generic overload of ContinueWith for when you want that continuation task to return a value itself:

```
Task<double> moreMath = additionTask.ContinueWith<double>(t => t.Result * 2);
```