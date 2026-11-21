# Handles as Unique Pointers

```
```cpp
// HANDLE hXXX = CreateXXX(...);
// CloseHandle(hXXX);

auto hDeleter =
    [](auto ph)
    {
        if (ph && (*ph != INVALID_HANDLE_VALUE))
            ::CloseHandle(*ph);
    };

using Handle = std::unique_ptr<HANDLE, decltype(hDeleter)>;
```
```

Resource handles are good candidates for unique pointers, but they should be supplied with a custom deletion mechanism.

The code example:

```
```cpp
// HANDLE hXXX = CreateXXX(...);
// CloseHandle(hXXX);

auto hDeleter =
    [](auto ph)
    {
        if (ph && (*ph != INVALID_HANDLE_VALUE))
            ::CloseHandle(*ph);
    };

using Handle = std::unique_ptr<HANDLE, decltype(hDeleter)>;
```
```