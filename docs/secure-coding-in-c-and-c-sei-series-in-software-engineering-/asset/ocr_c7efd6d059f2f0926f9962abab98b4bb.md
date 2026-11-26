```
01 void thread_function(int id) {
02     shared_lock lock();
03     shared_data = id;
04     cout << "Thread " << id << " set shared value to "
05         << shared_data << endl;
06     // do other stuff
07     cout << "Thread " << id << " has shared value as "
08         << shared_data << endl;
09     shared_lock.unlock();
10 }
```