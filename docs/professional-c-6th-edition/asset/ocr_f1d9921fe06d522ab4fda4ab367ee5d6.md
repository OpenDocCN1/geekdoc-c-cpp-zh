```
void processingFunction()
{
    // Make sure the shared resources are initialized.
    call_once(g_onceFlag, initializeSharedResources);

    // ... Do some work, including using the shared resources
    printf("Processing");
}
```

```
int main()
{
    // Launch 3 threads.
    vector<jthread> threads { 3 };
    for (auto& t : threads) {
        t = jthread { processingFunction };
    }
    // No need to manually call join(), as we are using jthread.
}
```

The output of this code is as follows:

```
Shared resources initialized.
Processing
Processing
Processing
```

Of course, in this example, you could call initializeSharedResources() once in the beginning of the main() function before the threads are launched; however, that wouldn't demonstrate the use of call_once().

# Examples Using Mutexes

The following sections give a couple of examples on how to use mutexes to synchronize multiple threads.

# Thread-Safe Writing to Streams

Earlier in this chapter, in the "Threads" section, there is an example with a class called Counter. That example mentions that C++ streams, such as cout, are data-race-free by default, but that the output from multiple threads can be interleaved. Here are two solutions to solve this interleaving issue:

+   - Use a synchronized stream.
+   - Use a mutex to make sure that only one thread at a time is reading/writing to the stream object.

# Synchronized Streams

<syncstream> defines std::basic_osyncstream with predefined type aliases osyncstream and wosyncstream for char and wchar_t streams, respectively. The o in these class names stands for output. These classes guarantee that all output done through them will appear in the final output stream the moment the synchronized stream is destroyed. It guarantees that the output cannot be interleaved by other output from other threads, as long as those threads are also using their own osyncstream objects. As far as thread-safety is concerned, the relationship between osyncstream and ostream is exactly analogous to the relationship between atomic_ref<int> and int.