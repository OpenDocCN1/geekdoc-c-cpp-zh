The **Sleep** method is static, and it makes the current thread pause. The sleep time is in milliseconds (1000 milliseconds is one second). When you do this, the thread will give up the rest of its currently scheduled time and won’t get another chance until after the time specified.

# # THREAD SAFETY

Any time two threads share data, there is a danger of them simultaneously modifying the data in ways that hurt each other. If the shared data is immutable (read-only), this problem solves itself. Consider even just this simple example of two threads that both increment a **_number** field that they both have access to:

```
```csharp
SharedData sharedData = new SharedData();
Thread thread = new Thread(sharedData.Increment);
thread.Start();

sharedData.Increment();

thread.Join();

Console.WriteLine(sharedData.Number);

class SharedData
{
    private int _number;
    public int Number => _number;
    public void Increment() => _number++;
}
```
```

The main thread and the new thread do nothing but call the **Increment** method, which adds one to the variable. This program seems innocent enough, and you would expect when the program finishes, the output will be 2. But consider how this could go wrong. **_number++** is the same as **_number = _number + 1**; It retrieves the value out of **_number**, adds one to it, then stores the updated value back in **_number**. It is a three-step process, and due to the scheduling nature of threads, we cannot guarantee when each thread will run any given step in that process. This won’t usually cause problems, but the following scenario is possible:

+   1. Thread 1 reads the current value out of **_number** (a value of 0).
+   2. Thread 1 computes the new value (1).
+   3. Thread 2 reads the current value out of **_number** (still 0).
+   4. Thread 2 computes the new value (1).
+   5. Thread 2 updates **_number** (1).
+   6. Thread 1 updates **_number** (1 again!).

Even though two threads went through the logic of incrementing the variable, we got an unexpected outcome. Programmers call this type of problem variously a **threading issue**, a **concurrency issue**, or a **synchronization issue**. These are some of the most frustrating problems in programming. They may work 99.999% of the time, and the logic seems to be fine at a glance. But once in a blue moon, our timing is unlucky, and things break in subtle ways. These concurrency issues can be incredibly tough to spot and fix—a reason to avoid unnecessary multi-threaded programming.

While there are tools that address concurrency issues (which we’ll discuss in a moment), they open up the possibility of other problems that can be just as painful.