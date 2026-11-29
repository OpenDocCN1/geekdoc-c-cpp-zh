The **thread** constructors are variadic templates (\S28.6). This implies that to pass a reference to a **thread** constructor, we must use a reference wrapper (§33.5.1). For example:

```
```cpp
void my_task(vector<double>&& arg);

void test(vector<double>&& v)
{
    thread my_thread1 (my_task::v);        // Oops: pass a copy of v
    thread my_thread2 (my_task.ref(v));     // OK: pass v by reference
    thread my_thread3 ([&v]{ my_task(v);}); // OK: dodge the ref() problem
}
```


```

The problem is that the variadic template uses bind() or some equivalent mechanism, so that a reference is by default dereferenced and the result copied. So, if **v** was **(1,2,3)** and **my_task** increments elements, **thread1** would never have any effect on **v**. Note that all three **threads** have a data race on **v**; this is an example of calling conventions, not of good concurrent programming style.

A default-constructed **thread** is primarily useful as the target for a move. For example:

```
```cpp
vector<thread> worker(1000); // 1000 default threads
for (int i=0; i<worker.size(); ++i) {
    // ... compute argument for worker[i] and create worker thread tmp ...
    worker[i] = move(tmp);
}
```


```

Moving a task from one **thread** to another does not affect its execution. A **thread** move simply changes what the **threads** refer to.

# 42.2.3 Destruction

Obviously, the **thread** destructor destroys the **thread** object. To prevent a system thread from accidentally outliving its **thread**, the **thread** destructor calls **terminate()** to terminate the program if the **thread** is **joinable()** (that is, if **get_id()!=id()**). For example:

```
```cpp
void heartbeat()
{
    while(true) {
        output(std::clock::now());
        this_thread::sleep_for(second(1)); // §42.2.6
    }
}

void run()
{
    thread t (heartbeat);
}
// terminate because heartbeat() is still running at the end of t's scope
```


```

If you really need to have a system thread proceed beyond the lifetime of its **thread** see \S42.2.5.