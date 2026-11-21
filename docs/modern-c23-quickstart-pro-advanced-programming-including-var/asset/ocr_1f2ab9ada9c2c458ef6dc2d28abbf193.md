```
// The lock can be explicitly unlocked or will unlock when going out
of scope

}

}

int main() {

std::thread t1(increment);

std::thread t2(increment);

t1.join();

t2.join();

std::cout << "Final counter value: " << counter << "\n";

return 0;

}
```

In the above sample script, std::unique_lock offers more control over
locking and unlocking the mutex, making it useful for situations where
you need to lock and unlock the mutex multiple times within the same