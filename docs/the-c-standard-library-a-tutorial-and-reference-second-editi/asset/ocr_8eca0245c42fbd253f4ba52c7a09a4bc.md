When we introduce a public member function that might call other public member functions, this can become complicated:

```
```cpp
void createTableAndInsertData (...)
{
    std::lock_guard<std::mutex> lg(dbMutex);
    ...
    createTable(...); // ERROR: deadlock because dbMutex is locked again
}
```
```

Calling createTableAndInsertData() will result in a deadlock because after locking dbMutex, the call of createTable() will try to lock dbMutex again, which will block until the lock of dbMutex is available, which will never happen because createTableAndInsertData() will block until createTable() is done.

The C++ standard library permits the second attempt to throw a std::system_error (see Section (see Section 4.3.1, page 43) with the error code resource_deadlock_would_occur (see Section 3.2.2, page 45) if the platform detects such a deadlock. But this is not required and is often not the case.

By using a recursive_mutex, this behavior is no problem. This mutex allows multiple locks by the same thread and releases the lock when the last corresponding unlock() call is called:

```
```cpp
class DatabaseAccess
{
private:
    std::recursive_mutex dbMutex;
    ... // state of database access
public:
    void insertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
    }

    void insertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
    }

    void createTableAndInsertData (...)
    {
        std::lock_guard<std::recursive_mutex> lg(dbMutex);
        ...
        createTable(...); // OK: no deadlock
    }
    ...
};
```
```