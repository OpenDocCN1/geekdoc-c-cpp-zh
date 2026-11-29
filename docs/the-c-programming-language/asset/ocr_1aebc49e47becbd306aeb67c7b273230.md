I can easily implement a version of `wait_for_all()`:

```
```cpp
template<typename T>
vector<T> wait_for_all(vector<future<T>>& vf)
{
    vector<T> res;
    for (auto& fu : vf)
        res.push_back(fu.get());
    return res;
}
```
```

That’s easy enough to use, but it has a flaw: if I wait for ten **futures**, I risk my **thread** getting blocked ten times. Ideally, my **thread** would be blocked and unblocked at most once. However, for many uses, this `wait_for_all()` implementation is good enough: if some of the tasks are long-running, the extra waits will not be significant. On the other hand, if all tasks are short, they will most likely have finished after the first wait.

An implementation of `wait_for_any()` is trickier. First we need a way of checking if a **future** is ready. Surprisingly, that is done by using **`wait_for()`**. For example:

```
```cpp
future_status s = fu.wait_for(seconds(0));
```
```

Using **`wait_for(seconds(0))`** to get the status of a **future** is not obvious, but **`wait_for()`** will tell us why it resumed, and it tests for ready before suspending. It is common, but unfortunately not guaranteed, that **`wait_for(seconds(0))`** returns immediately rather than trying to suspend for zero time.

Given `wait_for()`, we can write:

```
```cpp
template<typename T>
int wait_for_any(vector<future<T>>& vf, steady_clock::duration d)
    // return index of ready future
    // if no future is ready, wait for d before trying again
{
    while(true) {
        for (int i=0; i!=vf.size(); ++i) {
            if (!vf[i].valid()) continue;
            switch (vf[i].wait_for(seconds(0))) {
            case future_status::ready:
                return i;
            case future_status::timeout:
                break;
            case future_status::deferred:
                throw runtime_error("wait_for_all(): deferred future");
            }
        }
        this_thread::sleep_for(d);
    }
}
```
```

I decided to consider a **`deferred`** task (§42.4.6) an error for my uses.

Note the check for **`valid()`**. Trying **`wait_for()`** on an invalid **future** (e.g., a **future** on which you have already done a **`get()`**) will cause a hard-to-find error. At best, you can hope for a (probably surprising) exception being thrown.