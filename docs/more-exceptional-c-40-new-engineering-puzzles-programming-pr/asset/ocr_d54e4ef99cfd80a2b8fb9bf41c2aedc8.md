All is well, because each function body is now atomic as far as err and count are concerned and no interlacing will occur. SetError() calls are automatically serialized so that their bodies do not overlap at all.

For more details about threads, critical sections, mutexes, semaphores, race conditions, the Dining Philosophers Problem, and lots of interesting related topics, see any good text on operating systems or multithreaded programming. From here on, I'll assume you know the basics.

# A Helper Lock Manager

Assume that Example A-2 and similar code shown here makes use of a helper lock manager class. The helper ensures that a lock is acquired promptly, and that it's subsequently released exactly once. Wrapping this knowledge in a manager class lets us make code like Example A-2 more exception-safe by avoiding embarrassments such as leaving acquired-and-never-to-be-released locks hanging around if a String operation happens to throw an exception.

The Lock helper looks something like this:

```
template<typename T>
class Lock
{
public:
    Lock( T& t )
    : t_(t)
    , locked_(true)
    {
        t_.Lock();
    }
~Lock()
{
    Unlock();
}
void Unlock()
{
    if( locked_ )
    {
        t_.Unlock();
        locked_ = false;
    }
}
private:
    T& t_;
    bool locked_;
};
```