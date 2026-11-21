```
}
int main() {
  // Spawn a new thread to run the task
  std::thread t1(task);
  // Print from the main thread
  std::cout << "Main thread ID: " << std::this_thread::get_id() << " is executing.\n";
  // Wait for the thread to finish
  t1.join();
  return 0;
}
```

In this, the function task() is a simple task that prints the thread ID. We use std::thread to create a new thread, which runs this task concurrently with the main thread. The join() function is used to ensure that the main thread waits for t1 to finish before continuing. Without the main thread could