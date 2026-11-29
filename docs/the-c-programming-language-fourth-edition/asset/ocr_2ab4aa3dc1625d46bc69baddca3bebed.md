A default-constructed thread is primarily useful as the target for a move. For example: vector<thread> worker(1000); // 1000 default threads

```
for (int i=0; i!=worker.size(); ++i) {
  // ... compute argument for worker[i] and create worker thread tmp ...
  worker[i] = move(tmp);
}
```

Moving a task from one thread to another does not affect its execution. A thread move simply changes what the threads refer to.

# 42.2.3 Destruction

Obviously, the thread destructor destroys the thread object. To prevent a system thread from accidentally outliving its thread, the thread destructor calls terminate() to terminate the program if the ptg10564057 thread is joinable() (that is, if get_id()!=id{}). For example: void heartbeat()

```
{
  while(true) {
    output(steady_clock::now());
    this_thread::sleep_for(second{1}); // §42.2.6
  }
}
void run()
{
```