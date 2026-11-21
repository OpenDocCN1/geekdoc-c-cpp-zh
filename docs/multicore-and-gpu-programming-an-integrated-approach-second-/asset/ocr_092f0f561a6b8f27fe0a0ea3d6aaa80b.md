It is also possible to “fire-and-forget” a thread, by “detaching” it from its parent. This allows the thread to continue execution even if the `thread` object that was used to start it is destroyed.

For example, in the following function, the threads keep running, even though the `thr_name` is a local variable that is destroyed at the end of the `for`-loop block:

```
template <typename T>
void setup(vector<T>&& input)
{
    for(auto i : input)
    {
        thread thr(process, i); // call function "process" for parameter<-
i
        thr.detach();
    }
}
```

This makes the call to `join()` unnecessary, and it allows a thread to survive beyond the lifetime of a function that sets it up. The above example hides in its simplicity the issue of data access: how can the created threads access safely the parent thread’s data, and how can the parent thread collect the results of the execution?

For one, the default behavior of the thread constructor is to receive parameters by value. This is a feature that allows a thread to decouple from the context where it was created, but it can be very inefficient. These questions are thoroughly answered in the sections that follow.

Another way to avoid the explicit “joins” is to follow the RAII principle and wrap a thread with an object that will implicitly call `join()` upon its destruction. A possible implementation that relies on a custom destructor is shown below:

```
1 class ThreadGuard
2 {
3 private:
4     thread &thr;
5 public:
6     explicit ThreadGuard(thread &t) : thr(t) {}
7     ~ThreadGuard()
8     {
9         if(thr.joinable())
10             thr.join();
11     }
12 }
13 ThreadGuard & operator=(const ThreadGuard &) = delete;
14 ThreadGuard(const ThreadGuard &) = delete;
15 };
```

The constructor of the class `ThreadGuard` can only be called explicitly by passing a reference to a thread that it stores internally (line 6). When a `ThreadGuard` instance is destroyed, it checks if the thread can still be joined (in case other operations were performed on it), before waiting for the thread to terminate (lines 9 and 10).