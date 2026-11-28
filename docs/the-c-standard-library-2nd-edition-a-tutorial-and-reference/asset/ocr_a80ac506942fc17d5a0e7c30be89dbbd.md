For example, for atomic<int>, the following assignment operations are declared:

```
namespace std {
// specialization of std::atomic<> for int:
template<> struct atomic<int> {
public:
    // ordinary assignment operators are not provided:
    atomic& operator=(const atomic&) = delete;
    atomic& operator=(const atomic&) volatile = delete;
    // but assignment of an int is provided, which yields the passed argument:
    int operator= (int) volatile noexcept;
    int operator= (int) noexcept;
    ...
};
}
```

With is_lock_free(), you can check whether an atomic type internally uses locks to be atomic. If not, you have native hardware support for the atomic operations (which is a prerequisite for using atomics in signal handlers).

Both compare_exchange_strong() and compare_exchange_weak() are so-called compare-and-swap (CAS) operations. CPUs often provide this atomic operation to compare the contents of a memory location to a given value and, only if they are the same, modify the contents of that memory location to a given new value. This guarantees that the new value is calculated based on up-to-date information. The effect is something like the following pseudocode:

```
bool compare_exchange_strong (T& expected, T desired)
{
    if (this->load() == expected) {
        this->store(desired);
        return true;
    }
    else {
        expected = this->load();
        return false;
    }
}
```

Thus, if the value had been updated by another thread in the meantime, it returns false with the new value in expected.

The weak form may spuriously fail so that it returns false even when the expected value is present. But the weak form is sometimes more efficient than the strong version.