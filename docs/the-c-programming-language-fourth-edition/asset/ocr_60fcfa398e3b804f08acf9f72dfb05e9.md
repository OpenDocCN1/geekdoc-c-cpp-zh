}

Now, if a **thread** calls write("Hello, ","World!"), it will deadlock with itself when it tries the recursive call for the tail.

Recursive and mutually recursive calls are common enough for the standard to provide a solution. A **recursive_mutex** is just like a plain **mutex**, except that a single **thread** can acquire it repeatedly. For example:

```
recursive_mutex cout_mutex; // changed to recursive_mutex to avoid
deadlock template<typename Arg, typename... Args>

void write(Arg a, Args tail...)
{
    cout_mutex.lock();

    cout << a;
    write(tail...);
    cout_mutex.unlock();
}
```

Now the recursive call of write() is correctly handled by cout_mutex.

# 42.3.1.2 mutex Errors

ptg10564057

Trying to manipulate a mutex can fail. If so, the mutex operation throws a **system_error**. Some of the possible errors reflect conditions in the underlying system:

# Mutex Error Conditions (§iso.30.4.1.2)

+   resource_deadlock_would_occur