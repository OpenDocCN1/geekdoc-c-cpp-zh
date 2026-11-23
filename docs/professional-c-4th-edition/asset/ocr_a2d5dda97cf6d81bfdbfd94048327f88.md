```
void processingFunction()
{
 if (!gInitialized) {
   unique_lock lock(gMutex);
   if (!gInitialized) {
     initializeSharedResources();
     gInitialized = true;
   }
 }
 cout << "OK" << endl;
}
```

```
int main()
{
 vector<thread> threads;
 for (int i = 0; i < 5; ++i) {
   threads.push_back(thread{ processingFunction });
 }
 for (auto& t : threads) {
   t.join();
 }
}
```

The output clearly shows that only one thread initializes the shared resources:

```
Shared resources initialized.
OK
OK
OK
OK
OK
OK
```

> NOTE For this example, it's recommended to use call_once() as demonstrated earlier in this chapter, instead of double-checked locking!

# CONDITION VARIABLES

Condition variables allow a thread to block until a certain condition is set by another thread, or until the system time reaches a specified time. These variables allow for explicit inter-thread communication. If you are familiar with multithreaded programming using the Win32 API, you can compare condition variables with event objects in Windows.

Two kinds of condition variables are available, both of which are defined in the <condition_variable> header file.

+   std::condition_variable: A condition variable that can wait only on a unique_lock<mutex>, which, according to the C++ standard, allows for maximum efficiency on certain platforms.

+   std::condition_variable_any: A condition variable that can wait on any kind of object, including custom lock types.