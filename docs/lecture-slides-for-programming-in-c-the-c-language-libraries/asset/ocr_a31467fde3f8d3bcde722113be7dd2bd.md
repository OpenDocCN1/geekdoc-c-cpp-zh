+   - thread storage duration: object initialized before first use in thread and, if constructed, destroyed on thread exit
+   - each thread has its own instance of object
+   - only objects declared thread_local have this storage duration
+   - thread_local implies static for variable of block scope
+   - thread_local can appear together with static or extern to adjust linkage
+   - example:

```
thread_local int counter = 0;
static thread_local int x = 0;
thread_local int y;

void func() {
    thread_local int counter = 0;
    // equivalent to:
    // static thread_local int counter = 0;
}
```