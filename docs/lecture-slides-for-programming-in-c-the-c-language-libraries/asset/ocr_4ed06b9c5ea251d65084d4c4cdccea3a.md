```
#include <memory>
class T1 { /* ... */ };
class T2 { /* ... */ };
void func(std::shared_ptr<T1> p, std::shared_ptr<T2> q)
{ /* ... */ }
void doWork() {
   // potential memory leak
   func(std::shared_ptr<T1>(new T1),
        std::shared_ptr<T2>(new T2));
   // ...
}
```

# one problematic order:

+   1. allocate memory for T1
+   2. construct T1
+   3. allocate memory for T2
+   4. construct T2
+   5. construct shared_ptr<T1>
+   6. construct shared_ptr<T2>
+   7. call func

# another problematic order:

+   1. allocate memory for T1
+   2. allocate memory for T2
+   3. construct T1
+   4. construct T2
+   5. construct shared_ptr<T1>
+   6. construct shared_ptr<T2>
+   7. call func

if step 3 or 4 throws, memory leaked

if step 3 or 4 throws, memory leaked