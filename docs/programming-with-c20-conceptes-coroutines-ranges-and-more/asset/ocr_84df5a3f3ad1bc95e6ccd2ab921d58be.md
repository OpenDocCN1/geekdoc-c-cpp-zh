# 1.9.1 What does such a construct do?

In the background, the compiler creates a function template for us. Each concept parameter becomes an individual template parameter, to which the associated concept is applied as a constraint. This makes this syntax a shorthand for writing function templates. The abbreviated function template syntax makes function templates less scary and looks more like regular programming. The auto in such a function’s signature is a sign that we are looking at a template.

The abbreviated function template syntax can be a little terser. The constraining concept is optional. We can indeed declare a function, with only auto parameters. This way, C++20 allows us to create a function template in a very comprehensive way.

# 1.9.2 Exemplary use case: Requiring a parameter type to be an invocable

The abbreviated syntax, together with Concepts, enables us to write less but more precise code. Assume a system in which certain operations need to acquire a lock before performing an operation. An example is a file system operation with multiple processes trying to write data onto the file system. As only one can write at a time because of control structures that have to be maintained, such a write operation is often locked by a mutex or a spinlock. Thanks to C++11’s lambdas, we can write a DoLocked function template that takes a lambda as an argument. In its body, DoLocked first acquires a global mutex globalIoMutex, using a std::lock_guard to release the mutex after leaving the scope. Then in the next line, the lambda itself is executed, safely locked without each user needing to know which mutex to use. Plus, the scope is limited and, thanks to std::lock_guard, the mutex is automatically released. Deadlocks should no longer happen.

```
template<typename T>
void DoLocked(T&& f)
{
    std::lock_guard lck(globalIoMutex);
    f();
}
```

![](bbox=[0.86, 0.71, 0.89, 0.87])