+   > **std::stop_token:** Supports actively checking for a cancellation request. A cancellable thread needs to periodically call stop_requested() on a stop_token to find out if it needs to stop its work. A stop_token can be used with a condition_variable_any so a thread can wake up when it needs to stop.

+   > **std::stop_source:** Used to request a thread to cancel its execution. This is done by calling the request_stop() member function on a stop_source. If a stop_source is used to request a cancellation, that stop request is visible to all associated stop_sources and stop_tokens. The stop_requested() member function can be used to check whether a stop has already been requested.

If you have a jthread instance, you can get access to its stop_token and stop_source by using the get_stop_token() and get_stop_source() member functions. Additionally, the callable passed to a constructor of jthread can have a stop_token as its first parameter.

Let's look at an example. The following code defines a threadFunction() callable that accepts a stop_token as its first parameter. Because this is cooperative cancellation, the body of this thread function uses that stop_token to check whether it needs to cancel itself. This code uses std::this_thread::sleep_for() to introduce a small delay in each loop. The argument to sleep_for() is an std::chrono::duration; see Chapter 22, “Date and Time Utilities.”

```
void threadFunction(stop_token token, int id)
{
    while (!token.stop_requested()) {
        printl("Thread {} doing some work.", id);
        this_thread::sleep_for(500ms);
    }
    printl("Stop requested for thread {}", id);
}
```

The following main() function creates two jthread instances to execute threadFunction(), sleeps for two seconds, writes a message that it’s ending, and asks both threads to stop:

```
int main()
{
    jthread job1 { threadFunction, 1 };
    jthread job2 { threadFunction, 2 };

    this_thread::sleep_for(2s);
    printl("main() is ending.");

    job1.request_stop();
    job2.request_stop();
}
```

The following is a possible output of this program:

```
Thread 2 doing some work.
Thread 1 doing some work.
Thread 2 doing some work.
Thread 1 doing some work.
Thread 2 doing some work.
Thread 1 doing some work.
Thread 2 doing some work.
Thread 1 doing some work.
Thread 2 doing some work.
```