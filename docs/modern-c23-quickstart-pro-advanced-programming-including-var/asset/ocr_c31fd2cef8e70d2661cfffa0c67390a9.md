```
std::cout << "Main thread doing work: " << i << std::endl;
std::this_thread::sleep_for(std::chrono::milliseconds(500));
}

// Wait for the async task to complete

io_task.get();

return 0;

}
```

In the above example, when the async_read_file coroutine encounters it suspends its execution until the file contents are fully read. The rest of the program continues to run, and when the read operation completes, the coroutine resumes and returns the result. The perform_async_io() function uses co_await to asynchronously wait for the file read to complete. Meanwhile, the main thread is free to perform other work without blocking.