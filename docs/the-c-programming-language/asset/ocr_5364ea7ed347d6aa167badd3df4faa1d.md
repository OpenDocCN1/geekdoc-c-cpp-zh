```
mutex mtx;
timed_mutex mtx2;

void use1()
{
    unique_lock<defer_lock_t,mutex> lck1 (mtx);
    unique_lock<defer_lock_t,timed_mutex> lck2 (mtx2);

    lck.try_lock_for(milliseconds(2));    // error: mutex does not have member try_lock_for()

    lck2.try_lock_for(milliseconds(2));    // OK
    lck2.try_lock_until(steady_clock::now()+milliseconds(2));
    // ...
}
```

If you give a duration or a time_point as a second argument to a unique_lock, the constructor will execute the appropriate try operation. The owns_lock() operations allow us to check whether such an acquisition succeeded. For example:

```
timed_mutex mtx2;

void use2()
{
    unique_lock<timed_mutex> lck2 {mtx2,milliseconds(2)};
    if (lck2.owns_lock()) {
        // acquisition succeeded:
        // ..., do something ...
    }
    else {
        // timeout:
        // ..., do something else ...
    }
}
```

# ### 42.3.2 Multiple Locks

It is fairly common to want to acquire multiple resources to do some task. Unfortunately, acquiring two locks implies the opportunity of deadlock. For example:

```
mutex mtx1;    // protects one resource
mutex mtx2;    // protects another resource

void task(mutex& m1, mutex& m2)
{
    unique_lock<mutex> lck1 (m1);
    unique_lock<mutex> lck2 (m2);
    // ... use resources ...
}
```