The promise internally creates a shared state (see Section 18.3, page 973), which can be used here to store a value of the corresponding type or an exception, and can be used in a future object to retrieve this data as the outcome of the thread.

This promise is then passed to a task running as a separate thread:

```
std::thread t(doSomething, std::ref(p));
```

By using std::ref() (see Section 5.4.3, page 132), we ensure that the promise is passed by reference so that we can manipulate its copying is not possible for promises).

Now, inside the thread, we can store either a value or an exception by calling set_value() or set_exception(), respectively:

```
void doSomething (std::promise<std::string>& p)
{
    try {
        ...
        p.set_value(std::move(s)); // store result
    }
    catch (...) {
        p.set_exception(std::current_exception()); // store exception
    }
}
```

To store an exception, the convenience function std::current_exception(), which is defined in <exception>, is used (see Section 4.3.3, page 52). It yields the currently handled exception as type std::exception_ptr or nullptr if we currently do not handle an exception. The promise object stores this exception internally.

The moment we store a value or an exception in a shared state, it becomes ready. Thus, you can now retrieve its value wherever else. But for the retrieval, we need a corresponding future object sharing the same shared state. For this reason, inside main(), by calling get_future() for the promise object we create a future object, which has the usual semantics introduced in Section 18.1, page 946. We could also have created the future object before starting the thread:

```
std::future<std::string> f (p.get_future());
```

Now, with get(), we either get the stored result or the stored exception gets rethrown (internally, calling std::rethrow_exception() for the stored exception_ptr):

```
f.get(); // process the outcome of the thread
```

Note that get() blocks until the shared state is ready, which is exactly the case when set_value() or set_exception() was performed for the promise. It does not mean that the thread setting the promise has ended. The thread might still perform other statements, such as even store additional outcomes into other promises.

If you want the shared state to become ready when the thread really ends — to ensure the cleanup of thread local objects and other stuff before the result gets processed — you have to call set_value_at_thread_exit() or set_exception_at_thread_exit() instead:

```
void doSomething (std::promise<std::string>& p)
{
```