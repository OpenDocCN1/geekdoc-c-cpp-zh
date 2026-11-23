The following example demonstrates how to use the generic lock() function. The process() function first creates two locks, one for each mutex, and gives an instance of std::defer_lock_t as a second argument to tell unique_lock not to acquire the lock during construction. The call to std::lock() then acquires both locks without the risk of deadlocks.

```
```cpp
mutex mtx1;
mutex mtx2;

void process()
{
    unique_lock lock1 { mtx1, defer_lock };
    unique_lock lock2 { mtx2, defer_lock };
    lock(lock1, lock2);
    // Locks acquired.

} // Locks automatically released.
```
```

# scoped_lock

std::scoped_lock, defined in <mutex>, is similar to lock_guard, except that it accepts a variable number of mutexes. This greatly simplifies acquiring multiple locks. For instance, the example with the process() function from the previous section can be written using a scoped_lock as follows:

```
```cpp
mutex m1;
mutex m2;

void process()
{
    scoped_lock locks { m1, m2 }; // Uses class template argument deduction, CTAD.
    // Locks acquired.

} // Locks automatically released.
```
```

> NOTE scoped_lock simplifies acquiring multiple locks, because you don't need to worry about acquiring them in the right order.

scoped_lock is a variadic class template capable of locking an arbitrary number of mutexes. Suppose that you have an std::array with mutexes and a need to acquire a lock on all those mutexes at once. To make this easy, you can write a helper variadic function template in combination with using std::index_sequence and make_index_sequence, both of which are introduced in Chapter 26. Here's an example:

```
```cpp
// Helper function to create the actual scoped_lock instance.
template <size_t N, size_t... Is>
auto make_scoped_lock(array<mutexes, N>& mutexes, index_sequence<Is...>)
{
    return scoped_lock { mutexes[Is]... };
}
```
```