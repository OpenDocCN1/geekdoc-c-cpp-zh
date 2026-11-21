# # Unique Pointers

```
```cpp
std::unique_ptr<int> foo(std::unique_ptr<int> pPar)
{
    std::unique_ptr<int> pint(PintPar.release());
    assert(PintPar == nullptr);
    int n = *pint; // *pint.get();
    return pint;
}

void barU()
{
    std::unique_ptr<int> pintPar(new int(0));
    std::unique_ptr<int> pintRes;
    assert(PintRes == nullptr);
    pintRes = foo(std::move(pintPar));
    assert(pIntPar == nullptr & pintRes != nullptr);
}
```
```

For smart pointers without sharing functionality, the `unique_ptr` should be used. Copying must transfer ownership, making the source nullptr.

The code example:

```
```cpp
std::unique_ptr<int> foo(std::unique_ptr<int> pPar)
{
    std::unique_ptr<int> pint(PintPar.release());
    assert(PintPar == nullptr);
    int n = *pint; // *pint.get();
    return pint;
}

void barU()
{
    std::unique_ptr<int> pintPar(new int(0));
    std::unique_ptr<int> pintRes;
    assert(PintRes == nullptr);
    pintRes = foo(std::move(pintPar));
    assert(pIntPar == nullptr & pintRes != nullptr);
}
```
```