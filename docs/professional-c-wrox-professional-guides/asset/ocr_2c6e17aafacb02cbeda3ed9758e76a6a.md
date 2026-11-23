```
int main()
{
    cout.sync_with_stdio(true); // Make sure cout is thread-safe
    vector<thread> threads;
    for (int i = 0; i < 5; ++i)
        threads.push_back(thread(func));
    for (thread &t : threads)
        t.join();
    return 0;
}
```

Code snippet from mutex&double_checked_locking.cpp

The ouput of this program is as follows:

Init
OK
OK
OK
OK
OK
OK

This output clearly shows that only one thread has initialized the MyClass instance.

# CONDITION VARIABLES

Condition variables allow a thread to block until a certain condition is set by another thread or until the system time reaches a specified time. They allow for explicit inter-thread communication. If you are familiar with multithreaded programming using the Win32 API, you can compare condition variables with event objects in Windows.

You need to include the <condition_variable> header file to use condition variables. There are two kinds of condition variables available in the standard:

+   std::condition_variable: A condition variable that can only wait on a unique_lock<mutex>, which, according to the standard, allows for maximum efficiency on certain platforms.

+   std::condition_variable_any: A condition variable that can wait on any kind of object, including custom lock types.

The condition_variable class supports the following methods:

```
notify_one();
```

Wake up one of the threads waiting on this condition variable. This is similar to an auto-reset event in Windows.

```
notify_all();
```

Wake up all threads waiting on this condition variable.