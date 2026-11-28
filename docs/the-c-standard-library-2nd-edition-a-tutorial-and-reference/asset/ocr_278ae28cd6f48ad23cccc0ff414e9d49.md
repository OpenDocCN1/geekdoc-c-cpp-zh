| Named Type | Corresponding Type |
|---|---|
| atomic_bool | atomic<bool> |
| atomic_char | atomic<char> |
| atomic_schar | atomic<signed char> |
| atomic_uchar | atomic<unsigned char> |
| atomic_short | atomic<short> |
| atomic_ushort | atomic<unsigned short> |
| atomic_int | atomic<int> |
| atomic_uint | atomic<unsigned int> |
| atomic_long | atomic<long> |
| atomic_ulong | atomic<unsigned long> |
| atomic_llong | atomic<long long> |
| atomic_ullong | atomic<unsigned long long> |
| atomic_char16_t | atomic<char16_t> |
| atomic_char32_t | atomic<char32_t> |
| atomic_wchar_t | atomic<wchar_t> |
| atomic_intptr_t | atomic<intptr_t> |
| atomic_uintptr_t | atomic<uintptr_t> |
| atomic_size_t | atomic<size_t> |
| atomic_ptrdiff_t | atomic<ptrdiff_t> |
| atomic_intmax_t | atomic<intmax_t> |
| atomic_uintmax_t | atomic<uintmax_t> |

Table 18.12. Some Named Types of std::atomic<>

# An Example for the Low-Level Interface of Atomics

Consider the second example for using atomics, introduced in Section 18.7.1, page 1014, where we declared an atomic flag to control access to some data:

```
long data;
std::atomic<bool> readyFlag(false);
```

and a thread providing the data:

```
data = 42;        // provide some data
readyFlag.store(true); // and signal readiness
```

and a thread consuming the data:

```
while (!readyFlag.load()) {   // loop until ready
    ...
}
std::cout << data << std::endl; // and process provided data
```

Because we use the default memory order, which guarantees sequential consistency, this works as described in Section 18.7.1, page 1015. In fact, what we really call is: