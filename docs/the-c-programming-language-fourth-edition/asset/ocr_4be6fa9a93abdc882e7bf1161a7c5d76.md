```
thread t3 {f1};
// error : too few arguments
thread t4 {f1,1};
thread t5 {f1,1,2};
// error : too many arguments
thread t3 {f1,"I'm being silly"};
// error : wrong type of argument
```

After construction, a thread starts executing its task as soon as the run-time system can acquire resources for it to run. Think of that as “immediately.” There is no separate “start the thread” operation.

If you want to build a set of tasks and link them together (e.g., to communicate through message queues), you first build the tasks as function objects and then – when they are all ready to run – start threads. For example:

```
template<typename T>
class Sync_queue<T> { // a queue providing put() and get() without data races (§42.3.4)
// ...
};
struct Consumer {
Sync_queue<Message>& head;
```