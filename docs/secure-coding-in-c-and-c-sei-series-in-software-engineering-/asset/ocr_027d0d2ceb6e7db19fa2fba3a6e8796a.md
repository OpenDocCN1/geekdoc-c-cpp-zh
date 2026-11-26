when accessed by multiple threads simultaneously.

+   - Relying on testing to find data races and deadlocks.
+   - Memory allocation and freeing issues. These issues may occur when memory is allocated in one thread and freed in another thread; incorrect synchronization can result in memory being freed while it is still being accessed.

The remainder of this section examines some of these problems in detail.

# Deadlock

Traditionally, race conditions are eliminated by making conflicting race windows mutually exclusive so that, once a critical section begins execution, no additional threads can execute until the previous thread exits the critical section. The savings account race condition, for example, can be eliminated by combining the account balance query and the withdrawal into a single atomic transaction.

The incorrect use of synchronization primitives, however, can result in *deadlock*. Deadlock occurs whenever two or more control flows block each other in such a way that none can continue to execute. In particular, deadlock results from a cycle of concurrent execution flows in which each flow in the cycle has acquired a synchronization object that results in the suspension of the subsequent flow in the cycle.

The following program illustrates the concept of deadlock. This code produces a fixed number of threads; each thread modifies a value and then reads it. The shared data value is guarded by one lock for each thread (`thread_size`), although normally one would suffice. Each thread must acquire both locks before accessing the value. If one thread acquires lock 0 first, and a second thread acquires lock 1, the program will deadlock.

Click here to view code image

```
01 #include <iostream>
02 #include <thread>
03 #include <mutex>
04
05 using namespace std;
06
07 int shared_data = 0;
08 mutex *locks = NULL;
09 int thread_size;
10
11 void thread_function(int id) {
12   if (id % 2)
13     for (int i = 0; i < thread_size; i++)
14       locks[i].lock();
15   else
16     for (int i = thread_size - 1; i >= 0; i--)
17       locks[i].lock();
18
19   shared data = id;
20   cout <<< "Thread " << id << " set data to " << id << endl;
21
22   if (id % 2)
23     for (int i = thread_size - 1; i >= 0; i--)
24       locks[i].unlock();
25   else
26     for (int i = 0; i < thread_size; i++)
27       locks[i].unlock();
28   }
29
30 int main(int argc, char* argv[]) {
31   thread_size = atoi(argv[1]);
32
33   thread* threads = new thread[thread_size];
34   locks = new mutex[thread_size];
35
36   for (int i = 0; i < thread_size; i++)
37     threads[i] = thread(thread_function, i);
38
39   for (int i = 0; i < thread_size; i++)
40     threads[i].join();
41   // Wait until threads are complete before main() continues
42   delete[] locks;
43   delete[] threads;
44
45   return 0;
46 }
```

Here is a sample output when the preceding code is run with five threads. In this case, the program deadlocked after only