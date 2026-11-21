```
Unique Pointers
std::unique_ptr<int> foo(std::unique_ptr<int> pPar)
{
    std::unique_ptr<int> pint(PintPar.release());
    assert(PintPar == nullptr);
    int n = *pint; // *pint.get();
    return pint;
}

void barU()
{
    std::unique_ptr<int> PintPar(new int(0));
    std::unique_ptr<int> PintRes;
    assert(PintRes == nullptr);
    PintRes = foo(std::move(PintPar));
    assert(PintPar == nullptr && PintRes != nullptr);
}
```

For smart pointers without sharing functionality, the unique_ptr should be used. Copying must transfer ownership, making the source nullptr.

The code example:

```
std::unique_ptr<int> foo(std::unique_ptr<int> pPar)
{
    std::unique_ptr<int> pint(PintPar.release());
    assert(PintPar == nullptr);
    int n = *pint; // *pint.get();
    return pint;
}

void barU()
{
    std::unique_ptr<int> PintPar(new int(0));
    std::unique_ptr<int> PintRes;
    assert(PintRes == nullptr);
    PintRes = foo(std::move(PintPar));
    assert(PintPar == nullptr && PintRes != nullptr);
}
```