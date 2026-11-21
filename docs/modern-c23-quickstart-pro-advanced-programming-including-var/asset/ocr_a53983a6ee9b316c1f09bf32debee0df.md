```
std::cout << "Thread " << id << " could not acquire the lock in time.\n";
}
}
int main() {
std::thread t1(task, 1);
std::thread t2(task, 2);
t1.join();
t2.join();
return 0;
}
```

In the above sample script, each thread attempts to acquire a timed lock. If the thread cannot acquire the lock within 100 milliseconds, it moves on without blocking indefinitely. This technique can prevent threads from waiting forever, thus reducing the chance of a deadlock occurring.